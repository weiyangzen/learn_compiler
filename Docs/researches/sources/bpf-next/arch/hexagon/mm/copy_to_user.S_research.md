# Research: sources/bpf-next/arch/hexagon/mm/copy_to_user.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/mm/copy_to_user.S`
Purpose: fault-tolerant assembly copy to user. Key items: instantiates the shared template as `raw_copy_to_user` and wires exception-table fixups for store faults. Dependencies/integration: same consumers as `copy_from_user`, but opposite fault model. Risks/study: uncopied-byte accounting is based on destination progress, not source.
