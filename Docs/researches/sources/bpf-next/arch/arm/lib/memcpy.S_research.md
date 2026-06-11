# Research: sources/bpf-next/arch/arm/lib/memcpy.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/memcpy.S`
Defines `memcpy`/`__memcpy`/`mmiocpy` by instantiating `copy_template.S` with plain kernel load/store accessors. Integration role is the base forward copy primitive used widely across the arch and generic kernel.
