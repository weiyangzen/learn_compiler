# Research: sources/bpf-next/arch/s390/include/asm/ctlreg.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/ctlreg.h`
Purpose/role: exhaustive control-register bit definitions plus helpers to load/store/modify control registers locally and system-wide. Key pieces are `struct ctlreg`, `local_ctl_load/store()`, `system_ctlreg_modify()`, and typed unions like `ctlreg0`, `ctlreg2`, `ctlreg5`, `ctlreg15`.

Dependencies/integration: used across memory management, interrupt control, CPU features, and ASCE switching. Risks/study notes: the range load/store macros perform compile-time size/type checking, and the named unions are convenient but still map onto architecture-defined bit positions that must stay exact.
