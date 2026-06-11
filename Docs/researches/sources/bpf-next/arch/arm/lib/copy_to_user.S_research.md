# Research: sources/bpf-next/arch/arm/lib/copy_to_user.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/copy_to_user.S`
Builds `arm_copy_to_user`/`__copy_to_user_std` from `copy_template.S` with kernel loads and user stores. Config-sensitive pieces mirror `copy_from_user.S` (`CONFIG_CPU_USE_DOMAINS`, `CONFIG_THUMB2_KERNEL`, `CONFIG_CPU_SPECTRE`), and fault fixups compute remaining bytes not copied. Integration role is the standard low-level user write path.
