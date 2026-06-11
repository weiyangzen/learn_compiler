# Research: sources/binutils-gdb/sim/erc32/func.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/func.c`
- Purpose: holds much of the standalone simulator’s shared runtime state and utility layer: global `sregs`/`ebase`, command interpreter, batch execution, register accessors, stats, disassembly/memory display, event queue, breakpoint support, reset helpers, signal hooks, and BFD-based image loading.
- Important symbols/config: `exec_cmd`, `set_regi`/`get_regi`, `reset_all`, `sys_reset`, `sys_halt`, `event`, `advance_time`, `wait_for_irq`, `bfd_load`; global knobs like `sis_verbose`, `sparclite`, `wrp`, `rom8`, `uben`, `uart_dev*`; `ERRINJ` gates error-injection support.
- Dependencies/integration: depends on `dis-asm`, `bfd`, `libiberty`, `sim-config.h`, `sis_memory_{read,write}`, and the core execution/device APIs; both the CLI and GDB interface reuse this state and these helpers.
- Risks: command parsing is ad hoc (`strtok`, `system`, unchecked breakpoint growth); `advance_time` dereferences `ebase.eq.nxt` before the null check in its loop condition, which is a visible safety hazard; loader code does not visibly close BFD handles; many routines mutate global singleton state directly.
- Study notes: `bfd_load` writes bytes through `sis_memory_write ((section_address + i) ^ EBT, ...)`, so target endianness is normalized at load time; event scheduling is a sorted linked list backed by a fixed free list (`MAX_EVENTS`).
