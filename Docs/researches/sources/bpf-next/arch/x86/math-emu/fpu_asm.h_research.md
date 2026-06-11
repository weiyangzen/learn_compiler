# Research: sources/bpf-next/arch/x86/math-emu/fpu_asm.h

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_asm.h`
- Purpose: Shared assembly-side calling-convention and structure-offset macros for emulator `.S` files.
- Important symbols: `PARAM1..PARAM7`, `SIGL/SIGH/EXP` accessors, and `EXCEPTION` alias.
- Dependencies/integration: Included by multiple math-emulator assembly files.
- Risks/study notes: This header is effectively ABI glue between C structs and handwritten asm; offset drift would break many helpers at once.
