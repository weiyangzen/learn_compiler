# Research: sources/bcc/examples/networking/distributed_bridge/simulation.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/distributed_bridge/simulation.py`
- Purpose: reusable helper for creating namespaces, veth pairs, optional BPF tc hooks, and subprocesses.
- Key symbols/config: `_ns_add_ifc()` is the core utility; it can create/move interfaces, set IPv4/MAC, optionally disable IPv6, attach ingress tc BPF, and launch namespace-local commands.
- Integration/risk/study notes: repeated in several networking example directories; operationally useful, but heavy use of `except:` and pyroute2 commit workarounds show this is pragmatic test harness code rather than hardened library code.
