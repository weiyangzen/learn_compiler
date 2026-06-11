# Research: sources/bpf-next/include/math-emu/soft-fp.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/math-emu/soft-fp.h`
Purpose: top-level configuration and policy header for software floating-point emulation. Important symbols: rounding mode constants, exception defaults, `FP_DECL_EX`, `FP_SET_EXCEPTION`, `_FP_ROUND*`, class codes, and includes of `op-1.h`, `op-2.h`, `op-4.h`, `op-8.h`, `op-common.h`. Dependencies: machine-specific policy comes from `asm/sfp-machine.h`; fallback byte order comes from `<endian.h>`; large-integer helpers come from `<stdlib/longlong.h>`. Risks/study notes: several exception macros default to `0` or even empty replacement (`FP_EX_UNDERFLOW`), so target headers must define a coherent policy or exception reporting silently degrades.
