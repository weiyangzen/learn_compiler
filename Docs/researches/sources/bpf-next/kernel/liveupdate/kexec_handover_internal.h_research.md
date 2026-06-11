# Research: sources/bpf-next/kernel/liveupdate/kexec_handover_internal.h

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/kexec_handover_internal.h`
- Purpose/integration: private cross-file declarations for KHO debugfs and debug helpers.
- Key symbols/deps: `struct kho_debugfs`, globals `kho_scratch`/`kho_scratch_cnt`, and config-gated inline stubs for debugfs and scratch-overlap support.
- Risks/study notes: important for understanding how non-debug builds collapse extra behavior to no-ops without ifdefs at call sites.
