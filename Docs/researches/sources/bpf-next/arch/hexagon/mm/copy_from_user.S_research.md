# Research: sources/bpf-next/arch/hexagon/mm/copy_from_user.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/mm/copy_from_user.S`
Purpose: fault-tolerant assembly copy from user. Key items: instantiates `copy_user_template.S` as `raw_copy_from_user` and adds exception-table fixups for load faults, returning uncopied byte counts. Dependencies/integration: exported via `asm/uaccess.h`, used by generic uaccess wrappers and `__clear_user_hexagon`. Risks/study: only load-side faults are recoverable here; fixup label math must stay aligned with the shared template.
