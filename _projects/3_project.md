---
layout: page
title: Behind the Job
description: Employment-Scam Awareness for Young Adults
img: assets/img/behind_the_job_parts.png
importance: 3
category: Social Engineering
related_publications: false
---
<p><em>Manasvi Reddy Kothakota | Directed Project, M.S. in Computer and Information Technology, Purdue University</em></p>

<h3>The Problem</h3>

<p>Young adults searching for internships, part-time jobs, and remote work are a common target for job scams. The FTC recorded more than 105,000 job scams in 2024. Most awareness material is generic and passive, so it rarely prepares someone for a message that looks real, personal, and urgent.</p>

<h3>What the App Does</h3>

<figure class="bj-fig">
  <img src="/assets/img/behind_the_job_parts.png" alt="The three parts of the app">
  <figcaption>The three parts of the app</figcaption>
</figure>

<p><strong>Behind the Job</strong> is a free web app that teaches people to spot and respond to employment scams through twelve realistic cases. It is built on Routine Activity Theory, so the same crime is shown from three perspectives:</p>

<p><strong>Victim.</strong> You receive a message, decide what to do, classify it, and tap the details you notice.</p>
<p><strong>Scammer tactics.</strong> You see how the scam is built and why it was aimed at that person.</p>
<p><strong>Guardian.</strong> You help a friend decide whether an offer is real.</p>

<p>The cases cover six channels, including email, text, LinkedIn, job portals, and WhatsApp. Each one gives immediate feedback and a single takeaway, and a Pause button on the most urgent cases invites you to slow down before answering. The app stores nothing about the learner.</p>

<h3 style="clear: both;">The AI Behind the Project</h3>

<figure class="bj-fig">
  <img src="/assets/img/behind_the_job_playbook.png" alt="The Playbook shown after a case">
  <figcaption>The Playbook shown after a case</figcaption>
</figure>

<p>AI is how the design was checked. Because the cases are written text and fixed screens, language-model agents could stand in for different kinds of job seekers and review the design before any real learner sees it.</p>

<p><strong>AI rubric reviewer.</strong> A language model scored the scenario text against a 45-item rubric, including 14 design criteria drawn from the theory. Its findings led to concrete rewrites, such as moving payment-recovery advice into the main feedback.</p>

<p><strong>Four simulated readers.</strong> Each reader is an AI agent given a profile: a novice, an impulsive responder, a disengaged skimmer, and a time-pressed job seeker. A script opened the app in a browser and showed each agent only the screen text and numbered buttons. Every run used a fresh agent with no memory, and time on screen was simulated.</p>

<p><strong>Rules fixed in advance.</strong> Fourteen flag rules, written before the first run, turned each run into a list of possible design problems. A separate AI labeler then judged each flag blind to decide whether it was real.</p>

<p><strong>What it showed.</strong> Across three rounds (55 runs), the check found specific problems and showed which fixes worked. For example, one change to the answer choices cut a repeated mistake from 9 of 15 runs to 2.</p>

<p style="clear: both;"><strong>Try it:</strong> <a href="https://behindthejob.me">https://behindthejob.me</a></p>

