# Research: sources/bpf-next/arch/s390/kernel/ptrace.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/ptrace.c`
Purpose: implements the s390 ptrace ABI, register/regset accessors, PER single-step configuration, guarded-storage/runtime-instrumentation regsets, and control-register updates for debug-related task state.

- `update_cr_regs()` is the central hardware-state applicator. It updates CR0/CR2 for transactional execution and guarded storage, merges single-step/uprobe stepping into PER control state, toggles PSW PER, and loads CR9-11 when needed.
- Low-level USER-area emulation is split between `__peek_user*`/`__poke_user*` and aligned wrappers `peek_user`/`poke_user`. These stitch together data from `pt_regs`, thread ACRs, ufpu/vxrs, and PER bookkeeping while preserving historical GDB quirks around ACR alignment.
- `arch_ptrace()` handles `PTRACE_PEEKUSR`, `PTRACE_POKEUSR`, area variants, TE enable/disable/random-abort controls, and otherwise defers to generic `ptrace_request()`.
- The regset view `user_s390_view` exposes PRSTATUS, FP regs, system call number, last-break, transaction diagnostic block, vector low/high halves, guarded-storage CBs, and runtime-instrumentation CBs.
- Setters such as `s390_gs_cb_set()` and `s390_runtime_instr_set()` allocate control blocks lazily, validate user input, and, for the current task, immediately load the hardware state.
- `is_ri_cb_valid()` is the main RI ABI validator; it checks alignment, reserved bits, bounds ordering, and mode constraints before accepting a user-provided control block.
- Risks: many interfaces preserve odd historical ABI behavior; access to current-task hardware-backed state requires save/restore ordering and preemption control, so bugs here can leak or corrupt live register state.
