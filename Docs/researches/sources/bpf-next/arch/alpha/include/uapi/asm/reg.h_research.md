# Research: sources/bpf-next/arch/alpha/include/uapi/asm/reg.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/reg.h`
- Purpose: assigns numeric offsets for Alpha exception-frame/core-register indexing (`EF_*`, `EF_SIZE`, `HWEF_SIZE`, `EF_SSIZE`). `CORE_REG()` maps a register number into a core-file/register-save buffer.
- Dependencies/integration/risk/study notes: this is effectively a serialized register ABI for core dumps and ptrace-style tooling. The `33*8` sizing bakes in 64-bit slots; any mismatch with actual save-frame layout or tooling expectations would be hard to diagnose.
