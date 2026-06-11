# Research: sources/bpf-next/arch/sparc/kernel/viohs.c

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/viohs.c`
- Purpose: handshake/state-machine layer for LDOM virtual I/O over LDC, negotiating version, attributes, descriptor rings, and RDX readiness.
- Important symbols/config: `vio_link_state_change()`, `vio_control_pkt_engine()`, `process_{ver,attr,dreg,dunreg,rdx}*()`, `vio_validate_sid()`, `vio_send_sid()`, `vio_ldc_{alloc,free,send}()`, `vio_port_up()`, `vio_driver_init()`.
- Dependencies/integration: depends on `struct vio_driver_state`, `ldc_*` transport calls, VIO message formats, per-device ops (`send_attr`, `handle_attr`, `handshake_complete`), and timer-based reconnect.
- Risks/study notes: handshake failure aggressively tears down local state; `vio_conn_reset()` is a stub; SID validation includes a Solaris interoperability workaround that changes behavior by device class. Read this as a protocol engine, not just utility code.
