Welcome to the questions_questions wiki!
These are scripts for pulling information in the Kitsune database: 
How do we reduce number of unanswered questions

How many unanswered questions are there every week? 
# questions are they answered by date
what product: 
Firefox: 
`SELECT count(questions_question.id) FROM questions_question
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
AND num_answers < 1
ORDER BY questions_question.id `

Android: 
`SELECT count(questions_question.id) FROM questions_question
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 2
AND num_answers < 1
ORDER BY questions_question.id `

4 Firefox os
8 thunderbird

How do unaswered questions break down? What issues are less like to be answered: 
Firefox divide: 
`(SELECT count(questions_question.id) FROM questions_question
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
AND num_answers < 1
ORDER BY questions_question.id)`
by: 
`(SELECT count(questions_question.id) FROM questions_question
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
ORDER BY questions_question.id)`


BY DATE: 
`SELECT questions_question.id, taggit_taggeditem.object_id, taggit_taggeditem.tag_id, taggit_taggeditem.tag_id, `taggit_tag`.name, taggit_tag.`slug`, questions_question.num_votes_past_week 
FROM taggit_taggeditem
INNER JOIN questions_question ON taggit_taggeditem.object_id = questions_question.id 
JOIN `taggit_tag` ON taggit_taggeditem.tag_id =`taggit_tag`.id
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
ORDER BY questions_question.id`

2 fennec
4 Firefox os
8 thunderbird


How do unanswered questions break down by issue and what issues are less likely to be answered? 

# questions
Total: 
`SELECT count(DISTINCT questions_question.id) FROM questions_question
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
ORDER BY questions_question.id`

#by tag and date
`SELECT taggit_tag.name, count(DISTINCT questions_question.id) as totalquestions
FROM taggit_taggeditem 
INNER JOIN questions_question ON taggit_taggeditem.object_id = questions_question.id 
JOIN `taggit_tag` ON taggit_taggeditem.tag_id =`taggit_tag`.id
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
group by tag_id`

#by tag and date and answered? 
`SELECT 
	taggit_tag.name, 
	count(DISTINCT case when num_answers < 1 and questions_question.created > "2015-01-13 0" AND questions_question.is_locked = 0 AND `questions_question`.`marked_as_spam_by_id` IS NULL AND product_id = 1 then questions_question.id end) as totalunanswered, 
	count(DISTINCT questions_question.id) as totalquestions
FROM taggit_taggeditem 
INNER JOIN questions_question ON taggit_taggeditem.object_id = questions_question.id 
JOIN `taggit_tag` ON taggit_taggeditem.tag_id =`taggit_tag`.id
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
group by tag_id
ORDER BY totalquestions`

How does time of day affect answer rates? 
Unanswered grouped by created date: 
`SELECT questions_question.id, questions_question.created FROM questions_question
WHERE questions_question.created > "2015-01-13 0"
AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1
AND `num_answers` < 1
group by created`

For each top issue who are the biggest contributors? 

For each question, is there an increase in votes from week to week higher than x%


List tags
`SELECT * FROM taggit_tag`

Number of tags with unanswered per tag-
`SELECT taggit_tag.name, count(DISTINCT unanswered.`id`) as wt
FROM 
(SELECT questions_question.`id` FROM `taggit_taggeditem`
JOIN taggit_tag on taggit_tag.id =`taggit_taggeditem`.tag_id
JOIN questions_question ON questions_question.id = taggit_taggeditem.object_id
WHERE `taggit_tag`.name = "unanswered"
AND questions_question.created > "2015-01-13 0"
AND questions_question.created < "2015-01-26 0"

AND questions_question.is_locked = 0
AND `questions_question`.`marked_as_spam_by_id` IS NULL
AND product_id = 1) as unanswered

Join `taggit_taggeditem` on unanswered.id =taggit_taggeditem.object_id
Join `taggit_tag` on taggit_tag.id =`taggit_taggeditem`.tag_id
WHERE `taggit_tag`.name IN(SELECT taggit_tag.name FROM `taggit_tag`)
group by name`

Count the number of questions that were answered by staff (semi accurate): 
`SELECT count(questions_answer.id) FROM`questions_answer`
JOIN `questions_question` ON questions_question.id = questions_answer.question_id
JOIN auth_user ON questions_answer.updated_by_id = auth_user.id
WHERE questions_question.created <= "2015-07-07 0"
AND questions_question.is_locked = 0
AND auth_user.userna,e IN("rmcguigan", "marksc", "kbrosnan", "Tylerdowner", "Rolandtanglao")`

What percentage of questions are answered by staff vs contributors in a particular time range(needs help)

`SELECT count(questions_question.id) FROM `questions_question`, `questions_answer`, `auth_user`
JOIN `questions_question` ON questions_question.id = questions_answer.question_id
JOIN auth_user ON questions_answer.updated_by_id = auth_user.id
WHERE questions_question.created > "2015-06-30 0"
AND questions_question.is_locked = 0
AND questions_question.marked_as_spam_by_id IS NULL
AND auth_user.is_staff = 1`
