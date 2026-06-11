# Research: sources/bcc/examples/networking/neighbor_sharing/simulation.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/neighbor_sharing/simulation.py`
- Purpose: same namespace/veth/BPF simulation helper pattern used elsewhere.
- Key symbols/config: identical lifecycle and `_ns_add_ifc()` behavior to the distributed-bridge version.
- Integration/risk/study notes: duplicated support code; study once, then compare only directory-specific consumers.
