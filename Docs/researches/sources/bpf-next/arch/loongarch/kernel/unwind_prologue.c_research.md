# Research: sources/bpf-next/arch/loongarch/kernel/unwind_prologue.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/unwind_prologue.c`
- Alternative unwinder that reconstructs frames by scanning function prologues instead of using ORC metadata.
- `unwind_by_prologue()` looks for stack allocation instructions and `$ra` saves between function start and current PC, then derives prior `pc`/`sp`; leaf/no-frame cases are handled specially for the first frame.
- `fix_exception()` and `fix_ftrace()` detect exception vector hint sites and ftrace entry peculiarities, letting `unwind_state_fixup()` reset state when a trap frame boundary is reached.
- `next_frame()` also understands IRQ stack transitions using `struct pt_regs` at `info->next_sp`.
- Risks/study notes: correctness depends on recognizable compiler-generated prologues and symbol size/offset data from `kallsyms_lookup_size_offset()`; non-text starting PCs force fallback to the guess unwinder.
