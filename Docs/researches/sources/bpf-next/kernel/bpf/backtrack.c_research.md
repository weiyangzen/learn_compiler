# Research: sources/bpf-next/kernel/bpf/backtrack.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/backtrack.c`
- Purpose: verifier backtracking engine for scalar precision propagation across instruction history and parent verifier states.
- Important symbols: `bpf_push_jmp_history()`, `backtrack_insn()`, `bpf_mark_chain_precision()`, `bpf_mark_all_scalars_precise()`, plus `backtrack_state` bitmask helpers.
- Core idea: when a scalar must be exact, the verifier walks recorded jump/call/stack history backward to mark the contributing registers, spilled stack slots, and stack-arg slots as `precise` in checkpointed parent states.
- Dependencies: verifier environment/state structures, instruction decoding macros, jump history entries, subprog/callback metadata, bitmap helpers, verifier logging.
- Integration role: precision tracking supports safe pruning of verifier states without losing correctness around scalar ranges used in pointer arithmetic, comparisons, helper args, and subprog/callback transitions.
- Risks: many conservative fallbacks to “mark all scalars precise” on unsupported or inconsistent backtracking; correctness is sensitive to jump-history fidelity, frame transitions, and stack access annotations in `hist->flags`.
- Study notes: read the long comment above `bpf_mark_chain_precision()` carefully; it explains why current-state precise flags are intentionally skipped and why only checkpointed ancestors matter.
