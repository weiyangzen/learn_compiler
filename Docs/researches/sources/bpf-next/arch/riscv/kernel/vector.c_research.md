# Research: sources/bpf-next/arch/riscv/kernel/vector.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vector.c`
Main vector-extension task-state management. It probes and fixes `riscv_v_vsize`, allocates/frees per-task vector save areas, detects vector instructions, handles first-use traps, manages per-task vector-state policy, and exposes a sysctl for default user access.

Important functions include `riscv_v_setup_vsize()`, `riscv_v_setup_ctx_cache()`, `insn_is_vector()`, `riscv_v_thread_alloc/free()`, `riscv_v_first_use_handler()`, and the `riscv_v_vstate_ctrl_*` getters/setters. First-use handling allocates `current->thread.vstate.datap`, enables vector state in regs, and marks it for restore. Policy bits encode current, next, and inherit semantics in `thread.vstate_ctrl`.

Integration role is deep: traps, ptrace, signal handling, task lifecycle, syscalls/prctl, and hwprobe all depend on it. Risk is SMP homogeneity and lazy-allocation correctness; the file explicitly rejects mixed `vlenb` systems.
