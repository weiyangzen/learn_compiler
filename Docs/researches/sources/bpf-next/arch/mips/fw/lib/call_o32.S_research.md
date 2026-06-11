# Research: sources/bpf-next/arch/mips/fw/lib/call_o32.S

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/lib/call_o32.S`
Purpose: bridges 64/N32 kernel calling conventions to O32 firmware routines, optionally on a switched stack. Key symbols: `call_o32`, `O32_ARGC`, `O32_FRAMESZ`, register save/restore sequence. Dependencies/integration: used by firmware shims such as SNI PROM wrappers; copies up to 32 O32 arguments, preserves static regs/gp/fp, and returns result in `v0`. Risks/study: comments explicitly require both code and pointer arguments to live in KSEGx/KUSEG-style address spaces.
