# Research: sources/binutils-gdb/gdb/go32-nat.c

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/go32-nat.c`
- Purpose: native target support for DJGPP/go32 on 32-bit x86 DOS environments, where GDB and the inferior share one process and execution is swapped via custom loader/debug runtime support.
- Important symbols: target class `go32_nat_target`; lifecycle methods `create_inferior`, `resume`, `wait`, `mourn_inferior`, register transfer methods `fetch_registers`/`store_registers`, memory transfer `xfer_partial`, terminal redirection methods, and DOS-specific info commands installed in `INIT_GDB_FILE (go32_nat)`. Supporting state includes `regno_mapping`, signal maps, debug-register glue, `child_cmd`, `child_cwd`, and page/descriptor inspection helpers (`go32_sysinfo`, `go32_sldt`, `go32_sgdt`, `go32_sidt`, `go32_pde`, `go32_pte`, `go32_pte_for_address`).
- Dependencies: depends on large parts of native GDB (`inf_child_target`, regcache, breakpoint/watchpoint logic, inferior/thread management) and DJGPP/DPMI APIs (`v2loadimage`, `edi_init`, `run_child`, `__dpmi_*`, `_farpeek*`, descriptor/page-table access, redirection helpers).
- Integration role: plugs a full native backend into GDB for DOS/DJGPP, including process creation, execution control, memory/register access, watchpoints, terminal handling, and user-visible diagnostics.
- Risks: highly platform-specific and stateful. Shared-process debugging means cwd, stdio redirection, exception handlers, and FPU state must be swapped correctly. There are compatibility branches for old DJGPP versions, inline assembly paths, fake PID semantics (`SOME_PID 42`), and manual single-step emulation around `INT` instructions, all of which are fragile.
- Study notes: the file’s long header comment is essential context; without it many design choices look unusual. The core model is “load inferior into debugger process and context-switch manually,” not normal multi-process ptrace-style debugging.
