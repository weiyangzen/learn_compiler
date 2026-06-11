# Research: sources/bpf-next/arch/arm/probes/kprobes/checkers-thumb.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/checkers-thumb.c`
- Purpose: Thumb-specific stack-usage checkers.
- Important symbols: `t32_check_stack()`, `t32_stack_checker[]`, `t16_check_stack()`, `t16_stack_checker[]`.
- Dependencies: `decode-thumb.h`, common `stack_check_actions[]`, and the generic decoder engine.
- Integration role: supplies checker arrays for Thumb decode dispatch. T32 gets a decode-table-based classifier; T16 only needs explicit PUSH accounting.
- Risks: T32 stack decoding depends on recognizing only a narrow subset of SP-relative stores; comments explicitly note that some loads are filtered out first to simplify matching.
- Study notes: T16 is much simpler because the encoded register set is limited; most interesting stack analysis lives in T32.
