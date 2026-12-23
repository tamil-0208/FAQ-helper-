# AI use log

| Date | Tool | What we asked | What we checked | What we changed |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-16 | Google Antigravity | Explain agent_demo.py line by line (tool, check, approval) and plan adding Sunday | Verified free_hours() tool, remaining == 0 check, yes/no gate, and 3 claims against the code | Left agent_demo.py unchanged; saved notes in day11.md |
| 2026-12-21 | Google Antigravity | Draft requirements R1–R6 and three user stories from docs/intent.md | Checked each requirement has a clear yes/no pass test, matches intent.md scope, and table columns align | Created docs/requirements.md |
| 2026-12-21 | Google Antigravity | Propose simple Flask architecture, flow, files, routes, and decisions | Verified no database/React complexity, fallback and unknown-question paths exist, and build route is recorded | Created docs/design.md |
| 2026-12-23 | Google Antigravity | Build Unit U1 (service.py input validation, app.py /health and form, updated index.html) | Tested empty input, 301-char input, valid input, and GET /health via Flask test_client | Created service.py; updated app.py and templates/index.html |
| 2026-12-23 | Google Antigravity | Build Unit U2 (faq.py keyword search, service.py integration, tests/test_faq.py) | Ran pytest on 5 FAQ search tests and checked hall ticket and cricket queries via Flask test_client | Created faq.py and tests/test_faq.py; updated service.py and requirements.txt |
| 2026-12-23 | Google Antigravity | Build Unit U3 (ai.py grounded call, injection fence stripping, timeout/error fallback, service/app wiring) | Ran pytest, verified no-key FAQ fallback, angle-bracket stripping, and mocked AI reply/failure paths | Created ai.py; updated service.py and app.py |

Rule: AI proposes, people decide. We can explain every file we submit.
