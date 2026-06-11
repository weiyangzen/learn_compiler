# Research: sources/bcc/examples/networking/http_filter/http-parse-simple.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/http_filter/http-parse-simple.py`
- Purpose: user-space printer for first request/status lines from packets returned by the simple HTTP filter.
- Key symbols/config: manual argv parsing, raw socket attach, user-space extraction of IP/TCP header lengths, and byte-by-byte print until `\r\n`.
- Integration/risk/study notes: no session reassembly; this only works when the request line fits in one packet and arrives unfragmented.
