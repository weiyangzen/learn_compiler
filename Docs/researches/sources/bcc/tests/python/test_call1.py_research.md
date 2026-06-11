# Research: sources/bcc/tests/python/test_call1.py

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_call1.py`
- Purpose: userspace harness for `test_call1.c`.
- Important symbols/config: loads each parser as `BPF.SCHED_CLS`, attaches `parse_ether` as tc filter on `eth0`, fills the `jump` program array, and checks `stats` after sending a UDP packet.
- Dependencies: `bcc.BPF`, `pyroute2.IPRoute`, sockets, `mayFail`.
- Integration role: validates program-array population and tail-call dispatch from Python.
- Risks/study notes: assumes an `eth0` interface and reachable ARP/IP activity; the test may fail in constrained CI due to packet loss or interface naming.
