# Research: sources/bpf-next/arch/s390/include/asm/runtime_instr.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/runtime_instr.h`
Kernel-side wrapper around the runtime-instrumentation control block defined in the UAPI header. `save_ri_cb()`/`restore_ri_cb()` delegate to `store_runtime_instr_cb()`/`load_runtime_instr_cb()`, use `runtime_instr_empty_cb` as a reset fallback, and expose `runtime_instr_release(struct task_struct *)`; null checks are the only guard, so lifetime and task-switch ordering matter.
