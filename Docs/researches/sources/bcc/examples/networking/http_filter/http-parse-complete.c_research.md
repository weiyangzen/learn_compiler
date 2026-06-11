# Research: sources/bcc/examples/networking/http_filter/http-parse-complete.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/http_filter/http-parse-complete.c`
- Purpose: socket filter that keeps initial HTTP request packets and all subsequent packets belonging to the same TCP 4-tuple session.
- Key symbols/config: `sessions` hash keyed by `{src_ip,dst_ip,src_port,dst_port}` with `Leaf.timestamp`; parser computes IP/TCP header lengths safely, tests payload prefixes for HTTP verbs/status, and uses the map to keep continuation packets.
- Integration/risk/study notes: BPF-side session state exists solely to help user-space URL reassembly; timestamps are initialized to zero and later aged in Python, so cleanup correctness depends on user-space cooperation.
