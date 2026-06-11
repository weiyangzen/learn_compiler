# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/run.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/run.c`
- Purpose: main SPU execution loop for `spu_run`, including stop/wakeup processing, isolated-mode setup, SPU syscall callback emulation, event/fault handling, and return-status translation.
- Important symbols: `spufs_stop_callback()`; `spu_stopped()`; `spu_setup_isolated()`; `spu_run_init()` / `spu_run_fini()`; `spu_process_callback()`; `spufs_run_spu()`.
- Dependencies/config: depends on scheduler activation/deactivation, `isolated_loader` from `inode.c`, syscall callback dispatch via `spu_sys_callback()`, and class fault handlers from `fault.c`.
- Integration role: implements the behavior behind `spu_run` syscall once a context exists.
- Risks: intricate restart semantics (`ERESTART*` handling for SPU-originated syscalls); isolated-mode loader path temporarily switches the SPU to kernel mode and purges DMA queue; multiple wait/reacquire cycles across signals and stop events make lock/order correctness critical.
- Study notes: read as a state machine. The 0x2104 stop code is the key “syscall callback” special case.
