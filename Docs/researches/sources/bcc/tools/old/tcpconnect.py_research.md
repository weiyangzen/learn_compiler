# Research: sources/bcc/tools/old/tcpconnect.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/tcpconnect.py`
Purpose: traces successful TCP connect attempts and prints endpoint tuples. Important symbols: `currsock` temp map, `trace_connect_entry()`, `trace_connect_return()`, v4/v6 return wrappers, and address formatting helper. Dependencies/integration: hooks `tcp_v4_connect`/`tcp_v6_connect` entry and return to marry socket pointer with final return status. Risks/study notes: only reports connects whose kernel call returned success; IPv6 output is truncated to last 32 bits; socket state is keyed by current PID/TID, so nested concurrent connects per thread would race.
