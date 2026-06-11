# Research: sources/bpf-next/arch/s390/kernel/unwind_bc.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/unwind_bc.c`
- Backchain-based unwinder for s390 kernel stacks; supplies the arch unwind primitives used by stack walking.
- `__unwind_start()` initializes unwind state from pt_regs, current frame, or saved kernel SP, validates stack membership via `get_stack_info()`, and optionally skips to a requested first frame.
- `unwind_next_frame()` handles three cases: current pt_regs frame, ordinary backchain frame, or pt_regs found at a stack bottom. It updates `state->sp`, `state->ip`, `state->regs`, `state->reliable`, and error/stop conditions.
- `unwind_get_return_address()` only returns kernel text addresses; final user-mode pt_regs or corruption ends the walk.
- Integration role: backend for `stacktrace.c` and any consumer using s390 unwind APIs.
- Risks/study notes: reliability depends on ABI-compliant backchains and correct stack classification; code is marked `__no_kmsan_checks` because walking uninitialized frames is expected.
