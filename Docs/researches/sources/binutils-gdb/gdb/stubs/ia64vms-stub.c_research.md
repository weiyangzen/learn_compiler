# Research: sources/binutils-gdb/gdb/stubs/ia64vms-stub.c

Source group: `group-000358-5d030df206c3`
Grouped report: `Docs/researches/groups/group-000358-5d030df206c3_research.md`

## `sources/binutils-gdb/gdb/stubs/ia64vms-stub.c`
Purpose: OpenVMS/IA-64 in-process GDB stub loaded before program start; handles VMS conditions, opens a TCP listener, exposes a subset of the remote protocol, and optionally integrates with pthread debug facilities.

Important symbols/configuration:
- `serv_port = 1234`: default listen port.
- `struct dbgext_control_block`, `dbgext_func`, `has_threads`: VMS/pthread debugger extension plumbing.
- `debug_flags[]`, `trace_init()`: runtime trace toggles via logical name `GDBSTUB$TRACE`.
- `struct ia64_all_regs`, `excp_regs`, `sel_regs`: reduced IA-64 register model used by the stub.
- `sock_init`, `one_command`, `handle_packet`, `send_pkt`: transport/protocol core.
- `excp_handler`, `do_debug`, `stub_start`: condition interception and startup path.
- `xfer_vector`: exported entry point object for VMS image startup.

Dependencies:
- Strongly tied to OpenVMS system services (`sys$qiow`, `sys$setexv`, `SYS$SETPRT_64`, `SYS$GET_UNWIND_ENTRY_INFO`, etc.).
- Depends on pthread debug symbols loaded dynamically from `PTHREAD$RTL` / `PTHREAD$DBGSHR`.
- Uses IA-64 machine builtins like `__getReg`, `__fc`, `__prober`, `__probew`.

Integration role:
- Installs itself as the primary exception vector with `sys$setexv`.
- Accepts GDB over TCP instead of UART.
- Supports thread enumeration/query packets and `qXfer:uib:read` unwind info transfer for IA-64 unwinding.

Risks:
- Explicitly partial: register modification and inferior calls are not fully implemented; `write_all_registers` only writes `ipsr`.
- Register support is selective; `g` only serializes general registers from `struct ia64_all_regs`, not the full architectural register space GDB may conceptually model.
- Thread support is complex and mixes two APIs (`dbgext` and `pthread_debug`); stale caches like `sel_regs_pthread` can hide coherence issues.
- Memory writes temporarily relax page protections and flush caches manually; correctness depends on VMS protection semantics.
- Transport parser is custom and packet handling is incomplete by design; unsupported packets silently degrade.

Study notes:
- This is much newer and materially different from the older stubs: network transport, OS loader integration, thread-awareness, and XML-ish/xfer extensions.
- Read `handle_q_packet` and `handle_packet` together; they define the practical remote feature surface more accurately than the file header comment.
