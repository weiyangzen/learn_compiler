# Research: sources/bpf-next/kernel/debug/gdbstub.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/debug/gdbstub.c`
Purpose: implementation of the KGDB GDB remote protocol stub: packet I/O, register/memory access, thread enumeration, breakpoint packets, continue/single-step, and detach/reboot handling.

Important symbols/configuration:
- Buffers: `remcom_in_buffer`, `remcom_out_buffer`, `gdb_regs`.
- Packet helpers: `get_packet()`, `put_packet()`, `gdbstub_msg_write()`.
- Conversion helpers: `kgdb_mem2hex()`, `kgdb_hex2mem()`, `kgdb_hex2long()`, `kgdb_ebin2mem()`.
- Main dispatcher: `gdb_serial_stub()`.

Dependencies/integration:
- Uses `dbg_io_ops` from the core, architecture register adapters (`dbg_get_reg`, `dbg_set_reg`, `kgdb_arch_handle_exception`), KDB polling hooks when enabled, and task lookup/thread shadowing across CPUs.
- Handles both software and hardware breakpoint packets via core helpers plus `arch_kgdb_ops`.

Risks:
- Packet parsing is low-level and stateful; malformed input or thread-switch requests can hit subtle paths.
- Thread IDs expose “shadow” idle/CPU contexts using negative remapped IDs, which is easy to misread.
- Memory/register writes directly target kernel state and rely on nofault copy helpers plus arch cache flush assumptions.

Study notes:
- Start with packet handlers for `g`, `m`, `q`, `H`, `Z/z`, `c/s`.
- `gdbstub_state()` is the bridge for KDB-to-GDB transitions.
