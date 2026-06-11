# Research: sources/bcc/src/python/bcc/tcp.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/tcp.py`
- Purpose: minimal TCP protocol pretty-printer helpers.
- Important symbols/configuration: `_tcpstate` maps Linux TCP state numbers to names; `TCPHDR_*` constants mirror TCP flag bits; `flags2str()` and `state2str()` convert numeric values to readable strings.
- Dependencies: none beyond Python runtime.
- Integration role: convenience utility for BCC tracing scripts that decode TCP state transitions or packet flags in user output.
- Risks: static tables require maintenance if kernel-visible enums evolve; `flags2str()` omits unknown bits silently.
- Study notes: all outputs are plain Python strings, unlike much of BCC’s bytes-oriented API.
