# Research: sources/bpf-next/arch/sparc/include/uapi/asm/pstate.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/pstate.h`
Purpose: V9 register bitfield definitions for `PSTATE`, `TSTATE`, `FPRS`, version register, and compatibility feature register. Important symbols: `PSTATE_*`, `TSTATE_*`, `FPRS_*`, `VERS_*`, `CFR_*`; dependency is `linux/const.h`. Integration/risk/study: heavily used by trap/entry/crypto/ADI code; `IG` and `MCDE` intentionally overlap numerically on different CPU families.
