# Research: sources/bpf-next/drivers/net/slip/slip.h

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/slip/slip.h`
Purpose: private SLIP driver definitions shared by `slip.c`, including protocol constants, build-time mode selection, and the per-channel `struct slip`.

- Important symbols: `SL_INCLUDE_CSLIP`, `SL_MODE_DEFAULT`, `SL_NRUNIT`, `SL_MTU`, byte-stuffing constants `END/ESC/ESC_END/ESC_ESC`, and `struct slip` fields for TTY/netdev linkage, TX/RX buffers, mode flags, optional timers, and optional CSLIP state.
- Configuration: `CONFIG_INET && CONFIG_SLIP_COMPRESSED` defines `SL_INCLUDE_CSLIP`; `CONFIG_SLIP_MODE_SLIP6` and `CONFIG_SLIP_SMART` enlarge `struct slip`.
- Dependencies: kernel TTY, netdevice, timer, and optional CSLIP definitions from included headers upstream of this file.
- Integration role: this is the ABI between the implementation file and the rest of the SLIP driver internals; mode bits directly drive device type and parser/encoder behavior.
- Risks: structure layout is highly config-sensitive; comments show legacy evolution and some semantics are implicit, e.g. `flags` mixes parser state and operational state.
- Study notes: `mode` values are additive bitfields, not an enum-only choice; `SL_MODE_DEFAULT` changes depending on compression support.
