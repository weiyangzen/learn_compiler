# Research: sources/bpf-next/arch/sparc/lib/M7copy_from_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/M7copy_from_user.S`
Wrapper that instantiates `M7memcpy.S` as `M7copy_from_user`, setting `LOAD(... %asi ...)`, `EX_LD`, `EX_LD_FP`, `EX_RETVAL(0)`, and an `%asi`-checking `PREAMBLE`. Compared with generic wrappers, this one also supports FP/VIS exception labels (`y##_fp`), which matters because `M7memcpy.S` has VIS-based unaligned paths. Integration is with `M7memcpy.S`; risk is that FP and ASI restoration are split across template/external helper code.
