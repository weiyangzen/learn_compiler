# Research: sources/bpf-next/drivers/fpga/lattice-sysconfig.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/lattice-sysconfig.c`
- Purpose: Generic Lattice sysCONFIG programming engine independent of bus type.
- Important symbols: command/status helpers (`sysconfig_cmd_*`, `sysconfig_read_status`, `sysconfig_poll_busy`), refresh/ISC flow (`sysconfig_refresh`, `sysconfig_isc_init`, `sysconfig_isc_finish`), manager ops `sysconfig_ops_*`, exported `sysconfig_probe()`.
- Dependencies: FPGA manager framework, GPIO descriptors, bus-specific callbacks supplied via `struct sysconfig_priv`, and constants from `lattice-sysconfig.h`.
- Integration role: Implements the shared bitstream load state machine for sysCONFIG-capable Lattice parts; transport drivers only provide command and burst-write primitives.
- Risks: Cleanup on failure always erases and refreshes, which is correct for recovery but destructive to current configuration. GPIO-based and command-only refresh modes diverge and must match board wiring.
- Study notes: The abstraction split is clean: this file owns protocol phases and DONE/BUSY semantics, while bus bindings own byte transport and chip-select behavior.
