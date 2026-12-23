# Surveillance-Free Smart Classroom Engagement

**Name:** Tanish Chandrashekhar Madanageri  
**USN:** 1EP24CS159 (Problem 60)  
**Live prototype:** _add your GitHub Pages link here_

## 1. Problem understanding
Teachers need to take attendance quickly and know when a class is struggling. Students should not feel watched or ranked.

- **Stakeholders:** students, teachers, college administration, parents.
- **Constraints:** privacy, little extra teacher work, phones of varying quality, students without a phone (teacher marks them manually; not yet in the prototype).

## 2. User research (to be completed)
Interview at least 5 people, for example 3 students and 2 teachers. Ask:
1. How is attendance taken now, and what goes wrong?
2. What do you do when you don't follow a lecture?
3. What classroom tracking would make you uncomfortable?
4. (Teachers) How do you know the class is lost?

| Participant | Role | What they said or did | Finding |
|---|---|---|---|
| P1 | | | |
| P2 | | | |
| P3 | | | |
| P4 | | | |
| P5 | | | |

## 3. Personas and journey map
These are assumptions until checked against the interviews.

- **Asha, 19, student:** afraid of looking slow, so she stays silent.
- **Mr. Ravi, 41, lecturer:** teaches 60 students and has no time for extra tools.

| Stage | Student | Pain point | Design response |
|---|---|---|---|
| Arrive | Enters board code | Roll call wastes time | Code check-in |
| Listen | Gets confused | Embarrassed to ask | Anonymous pulse |
| Ask | Types a question | Fear of judgement | No names shown |
| Leave | Checks what was kept | Distrust | "What's kept" screen |

## 4. Ideation and information architecture
| Option | Decision |
|---|---|
| Camera attention detection | Rejected: surveillance and unreliable |
| Location-based attendance | Rejected: collects location |
| Points and leaderboard | Rejected: ranks students |
| Board code and anonymous pulse | Chosen: minimal data |

Structure: Student (check in, pulse, question), Teacher (count, pulse, questions), What's kept.

## 5. Wireframes and prototype
Low-fidelity layout (redraw on paper or Figma if your evaluator wants images):

    STUDENT               TEACHER
    [Code     ]           [23 present | code]
    [Mark present]        [Pulse bars]
    [Got it/Slower/Lost]  [Questions  ]
    [Ask question ]       [Mark answered]

The clickable prototype is `index.html`. It uses sample data on one device; it has no server.

## 6. Usability testing (to be completed)
Tasks: (1) mark yourself present, (2) say you are lost, then undo, (3) ask a question, (4) as teacher, find how many are lost and clear a question, (5) say what data is stored.

| User | Tasks completed (of 5) | Problems seen | Change made |
|---|---|---|---|
| U1 | | | |
| U2 | | | |
| U3 | | | |
| U4 | | | |
| U5 | | | |

## 7. Accessibility check (WCAG 2.2 AA)
Built in: labelled inputs, native buttons at least 48px tall, visible focus, status messages announced, percentages shown as text as well as bars.

Still to do: run Lighthouse or WAVE, test with keyboard only and a screen reader (focus may be lost after the screen redraws), check 200% zoom, and record the fixes.

## 8. Design rationale and trade-offs
- **Anonymity over follow-up:** the teacher cannot help a particular lost student.
- **Pulse hidden under 5 responses:** protects identities, but small classes get less feedback. Percentages can still hint at changes.
- **Board code over tracking:** a friend could share the code, so proxy attendance remains possible. Rotating codes and a teacher headcount would reduce it.

## 9. Reflection (write after testing)
- What failed:
- What I would redo:
- What I learned:
