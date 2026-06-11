# Research: sources/bpf-next/arch/arm/probes/kprobes/checkers-common.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/checkers-common.c`
- Purpose: shared implementations for stack-space accounting actions used by ARM and Thumb checker tables.
- Important symbols: `checker_stack_use_none()`, `checker_stack_use_unknown()`, immediate-based stack calculators, `checker_stack_use_stmdx()`, `stack_check_actions[]`.
- Dependencies: `CONFIG_THUMB2_KERNEL` changes which immediate-format helper exists and adds Thumb `STRD` scaling logic.
- Integration role: action table for checker-side decoders; callers select action enums like `STACK_USE_FIXED_XXX` and get `asi->stack_space` populated.
- Risks: stack offsets are derived statically from encodings and deliberately return unknown for forms that cannot be safely bounded; Thumb and ARM immediate layouts differ, so wrong enum use would silently mis-size stack usage.
- Study notes: this file exists mainly to support probe rejection and optprobe preparation, not runtime execution.
