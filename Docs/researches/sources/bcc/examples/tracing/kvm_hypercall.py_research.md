# Research: sources/bcc/examples/tracing/kvm_hypercall.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/kvm_hypercall.py`
- Purpose: correlates KVM exit/entry tracepoints with `kvm_hypercall` when exit reason is `VMCALL` (`18`).
- Key symbols/config: single-byte `start` hash tracks whether a relevant `kvm_exit` was seen; subsequent `kvm_entry` and `kvm_hypercall` print context if flag remains set.
- Integration/risk/study notes: simple state machine across tracepoints; correlation is coarse because the map key is a constant rather than per-vCPU.
