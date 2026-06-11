# Research: sources/bpf-next/kernel/liveupdate/kexec_handover_debug.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/kexec_handover_debug.c`
- Purpose/integration: optional debug-only physical overlap check between candidate preserved regions and reserved scratch areas.
- Key symbols/deps: `kho_scratch_overlap()` scans `kho_scratch[]`; enabled only with `CONFIG_KEXEC_HANDOVER_DEBUG`.
- Risks/study notes: simple helper, but preservation APIs in `kexec_handover.c` use it as a guardrail against scribbling on scratch memory.
