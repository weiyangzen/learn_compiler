# Research: sources/bpf-next/arch/powerpc/lib/copyuser_power7.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/copyuser_power7.S`
POWER7-specific usercopy with both scalar and VMX implementations, and fault fallbacks back into `__copy_tofrom_user_base`. The scalar path copies in 128-byte chunks; the VMX path adds stream prefetch, relative-alignment detection, and permute-based handling for unaligned addresses. Integration is performance-oriented rather than semantic, but exception labels and VMX state save/restore are correctness-critical.
