# Research: sources/bpf-next/arch/arm/probes/kprobes/checkers.h

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/checkers.h`
- Purpose: shared checker declarations and stack-use action enum definitions.
- Important symbols/config: checker function declarations, `STACK_USE_*` enum values, `stack_check_actions[]`, conditional exposure of ARM vs Thumb checker arrays.
- Dependencies: `CONFIG_THUMB2_KERNEL` changes the enum layout and visible checker symbols.
- Integration role: common include tying together decode-time checker logic across ARM/Thumb files.
- Risks: enum ordering must stay aligned with `stack_check_actions[]`; conditional compilation means code using a missing checker symbol would break by configuration, not at runtime.
- Study notes: because the enum layout differs by Thumb/non-Thumb build, any serialized or cross-object numeric assumption would be unsafe.
