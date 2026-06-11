# Research: sources/bcc/tests/python/test_brb.py

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_brb.py`
- Purpose: end-to-end topology test for `test_brb.c`.
- Important symbols/config: builds namespaces via `Simulation`, loads `pem/br1/br2`, populates jump and forwarding tables, then validates `arping`, `ping`, `iperf`, and `netperf`.
- Dependencies: `pyroute2`, `bcc.BPF`, external binaries, root/network namespace support.
- Integration role: proves the control plane in Python and the forwarding plane in BPF interoperate correctly.
- Risks/study notes: very environment-sensitive and long-running; failures can stem from network tooling, namespace cleanup, kernel tc behavior, or BPF logic.
