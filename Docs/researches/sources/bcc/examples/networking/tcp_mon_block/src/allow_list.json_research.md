# Research: sources/bcc/examples/networking/tcp_mon_block/src/allow_list.json

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tcp_mon_block/src/allow_list.json`
- Purpose: sample configuration mapping monitored PIDs to allowed outbound IPs/URLs.
- Key symbols/config: each object has a string `pid` and `allow_list` array; URLs are later resolved to IPv4 addresses in Python.
- Integration/risk/study notes: user-space only; hostname resolution time and DNS answers become part of effective policy.
