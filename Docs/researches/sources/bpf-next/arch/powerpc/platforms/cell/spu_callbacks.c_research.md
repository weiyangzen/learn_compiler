# Research: sources/bpf-next/arch/powerpc/platforms/cell/spu_callbacks.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spu_callbacks.c`
- Purpose: dispatch SPU-issued syscalls through a restricted PowerPC syscall table.
- Important symbols: `spu_syscall_table[]` built from `<asm/syscall_table_spu.h>` and `spu_sys_callback(struct spu_syscall_block *s)`.
- Dependencies/config: uses `syscall_fn`, PowerPC syscall numbering, and arch syscall table generation macros. The table is intentionally not a full native syscall table.
- Integration role: called from runtime stop handling in `spufs/run.c` when the SPU executes the special callback stop code.
- Risks: no null-entry guard after table lookup; correctness depends on the generated `syscall_table_spu.h` excluding unsupported/unsafe calls. The comments document policy more than the code enforces it.
- Study notes: this is a narrow ABI boundary. Pair it with `spu_process_callback()` in `run.c` and the `spu_syscall_block` format in arch headers.
