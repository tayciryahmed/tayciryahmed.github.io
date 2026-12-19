---
title: "Mastering the Tech Interview: A Practical Guide, from Junior to Staff"
date: 2024-05-27 10:30:36
updated: 2026-12-19
description: How to prepare the resume, coding, system design, ML and behavioral parts of a tech interview, and what changes at senior and staff level.
---

I've been on both sides of technical interviews: as a candidate at companies including Amazon, Apple, Google, Microsoft and LinkedIn, and as an interviewer. My onsite-to-offer rate has been over 80%. People often ask me how to prepare, so this guide collects what I tell them. I updated it in 2026 with a section on senior and staff interviews.

# Resume

Recruiters spend under a minute on a resume, and many companies parse it automatically first. Keep it easy for both.

- **Use one column.** Two-column templates look good but often get parsed out of order, so your experience can reach the recruiter scrambled. A plain single-column layout is safer. LaTeX templates on [Overleaf](https://www.overleaf.com) make this easy to maintain.
- **Keep it to one page** unless you have around ten years of relevant experience.
- **Put contact details at the top:** location, email, LinkedIn and GitHub.
- **Write impact, not tasks.** A useful pattern is "Accomplished [X], as measured by [Y], by doing [Z]". For example: "Improved device battery life by 8% by integrating a fuel gauge sensor and adding a battery-saving state."
- **List skills you can be interviewed on.** Anything on the page is fair game.
- **Link projects and papers** so reviewers can check the work.

[Resume tips from Google recruiters](https://www.youtube.com/watch?v=BYUy1yvjHxE) is a good short video on the same points.

# Coding interviews

Coding preparation is simple but takes time: learn the common data structures and algorithms, then practise problems for each topic.

- [NeetCode](https://neetcode.io/practice) groups problems by pattern. If time is short, start with the Blind 75 list.
- Give each problem up to an hour on your own. If you're stuck, read the solution until you understand why it works, then solve it again a few days later.
- Practise talking while you code. Interviewers grade how you reason, test and handle hints, not only the final code.
- For more depth, *Elements of Programming Interviews* is a good book.

# System design interviews

- *Designing Data-Intensive Applications* by Martin Kleppmann is a strong foundation.
- [Grokking the System Design Interview](https://www.educative.io/courses/grokking-the-system-design-interview) gives a structure for common questions.
- Practise the shape of the conversation: clarify requirements, estimate scale, sketch the design, then go deep where the interviewer pushes. State trade-offs out loud and pick one.

# Machine learning interviews

ML roles usually add an ML system design round, and many now include LLM-based systems.

- Chip Huyen's [guide to designing ML systems](https://huyenchip.com/machine-learning-systems-design/design-a-machine-learning-system.html) and her book *AI Engineering* cover framing, data, evaluation and serving.
- The [ML tips and tricks cheat sheet](https://stanford.edu/~shervine/teaching/cs-229/cheatsheet-machine-learning-tips-and-tricks) by Afshine and Shervine Amidi is a fast refresher on fundamentals.
- For LLM products, be ready to discuss how you would evaluate quality, control cost and latency, and decide between prompting, retrieval and fine-tuning.

# Behavioral interviews

Be yourself. Interviewers want to know how you work with others, so honest stories beat polished ones.

- Prepare stories in a Situation, Task, Action, Result format, and say what *you* did, not only what the team did.
- Go through common behavioral questions and map each one to a story from your own career. A handful of strong stories can cover most questions.
- Include at least one story about a mistake or a decision you would make differently.

# Senior and staff interviews

At senior and staff level, the same rounds have a higher bar, and the focus moves from what you built to how you chose what to build and who you brought along.

- **Scope.** Pick stories where the problem crossed team boundaries, the requirements were unclear at the start, or the outcome affected customers or the business directly.
- **Trade-offs.** In design rounds, expect to defend why you chose an approach over the alternatives, and to talk about operations, cost, migration and failure modes, not only the happy path.
- **Influence.** Be ready for questions on disagreeing with a senior colleague, aligning teams with different priorities, and growing other engineers.
- **Project deep dive.** Many loops include a round on one of your past projects. Pick one you know end to end, and prepare the decisions, the numbers and what you would change.
- **Level.** Ask the recruiter which level you are interviewing for and how the company defines it. Will Larson's [staff archetypes](https://staffeng.com/guides/staff-archetypes/) help you describe the kind of staff engineer you are.

# Mock interviews

Mock interviews are the best way to find gaps before they matter. [Pramp](https://www.pramp.com) pairs you with peers for practice, and colleagues or mentors in your network are often happy to help.

# Logistics

- Ask for enough time to prepare. Two to three weeks before an onsite is usually acceptable.
- Confirm the format and expectations of each round with the recruiter.
- Use any accommodations the company offers.

# It goes both ways

An interview is also your chance to judge the team. Ask about how decisions are made, how success is measured and what the first six months look like. At the offer stage, most companies will set up a call with the team or manager if you still have questions.

If you'd like a resume review or a mock interview, reach out on [LinkedIn](https://www.linkedin.com/in/taycir/).
