# Research: sources/bpf-next/drivers/tty/hvc/hvsi.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvsi.c`
- Purpose: older dedicated HVSI tty/console driver implementing the full Host Virtual Serial Interface state machine itself.
- Important symbols/configuration: fixed `MAX_NR_HVSI_CONSOLES` 4, protocol states `HVSI_CLOSED` through `HVSI_FSP_DIED`, `struct hvsi_struct`, delayed writer work, handshake work, packet parser helpers, console flag `HVSI_CONSOLE`.
- Dependencies: pSeries hypervisor console calls, OF discovery of `hvterm-protocol`, tty/console core, IRQs, sysrq support, HVSI packet ABI from `asm/hvsi.h`.
- Integration role: scans device tree at `console_initcall`, optionally registers a boot console immediately, later allocates a tty driver and IRQs at `device_initcall`, and keeps protocol handshaking/modem control inside this file.
- Risks and study notes: protocol handling is timeout-based and packet-driven, with explicit re-handshake on FSP restarts; throttle handling uses a side buffer because packet payloads can exceed tty throttling thresholds; output flushing depends on delayed work and can drop buffered data on timeout/close.
