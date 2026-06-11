# Research: sources/bcc/tests/python/simulation.py

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/simulation.py`
- Purpose: namespace/network-topology helper for Python networking tests.
- Important symbols/config: `Simulation` manages `IPDB`, `NetNS`, `NSPopen`, veth creation, tc ingress BPF filters, IPv6 disabling, route setup, and cleanup via `release()`.
- Dependencies: `pyroute2`, `subprocess`, Linux namespaces/networking.
- Integration role: reusable infra for complex end-to-end packet-path tests such as bridge/router simulations.
- Risks/study notes: stateful and side-effect-heavy; cleanup robustness matters because leaked namespaces/interfaces can poison later tests.
