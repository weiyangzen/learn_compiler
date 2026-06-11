# Research: sources/bpf-next/arch/arm64/kernel/kgdb.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/kgdb.c`
Purpose: arm64 KGDB register mapping, breakpoint insertion/removal, and exception handling. Important symbols are `dbg_reg_def[]`, `dbg_get_reg()/dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_handle_exception()`, exception hooks like `kgdb_brk_handler()`, and dynamic breakpoint patching via `kgdb_arch_set_breakpoint()`. Dependencies include `struct pt_regs`, kernel single-step support, debug monitors, die notifier registration, and instruction read/write helpers. Integration role: it adapts arm64 trap state and text patching to the GDB remote protocol. Risks include ABI mismatches for `pstate` width, compiled-breakpoint PC adjustment, and reliance on text patching succeeding in live kernel text. Study notes: the vector/SIMD registers are exposed as zero-filled placeholders here.
