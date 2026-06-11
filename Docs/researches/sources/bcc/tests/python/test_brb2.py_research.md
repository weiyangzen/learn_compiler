# Research: sources/bcc/tests/python/test_brb2.py

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_brb2.py`
- Purpose: topology/integration test for `test_brb2.c` using real Linux bridge devices.
- Important symbols/config: dynamically allocates interface names, creates bridges/veth pairs, attaches tc-BPF filters, populates `pem_dest`, and runs connectivity/performance tools.
- Dependencies: `pyroute2`, `subprocess`, `Simulation`, external binaries, `mayFail`.
- Integration role: validates a mixed kernel-bridge/BPF-forwarder deployment model.
- Risks/study notes: marked may-fail in CI; resource cleanup is complex and partial leaks are plausible on interruptions.
