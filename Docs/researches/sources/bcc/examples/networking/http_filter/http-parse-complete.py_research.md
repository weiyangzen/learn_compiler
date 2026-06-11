# Research: sources/bcc/examples/networking/http_filter/http-parse-complete.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/http_filter/http-parse-complete.py`
- Purpose: user-space reassembler/printer for URLs from the “complete” HTTP filter.
- Key symbols/config: parses interface args, attaches the socket filter, maintains `local_dictionary` for partially seen request lines, and periodically ages the `sessions` BPF map via `cleanup()`.
- Integration/risk/study notes: tightly paired with the session-tracking BPF map; parsing is IPv4/TCP/Ethernet specific and manual, with broad `except:` blocks around map deletion.
