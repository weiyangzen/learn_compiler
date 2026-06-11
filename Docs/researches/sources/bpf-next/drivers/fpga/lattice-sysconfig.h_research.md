# Research: sources/bpf-next/drivers/fpga/lattice-sysconfig.h

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/lattice-sysconfig.h`
- Purpose: Shared protocol constants and callback struct for the Lattice sysCONFIG core.
- Important symbols: command byte sequences (`SYSCONFIG_ISC_ENABLE`, `SYSCONFIG_LSC_REFRESH`, etc.), status masks, poll timeouts, and `struct sysconfig_priv`.
- Dependencies: Assumes inclusion from code that already has GPIO and device types available.
- Integration role: Defines the narrow contract between generic sysCONFIG logic and bus-specific implementations.
- Risks: Command arrays and status bit meanings are pure hardware protocol; any mismatch breaks every sysCONFIG transport consumer.
- Study notes: `struct sysconfig_priv` shows the intended porting surface: one command path plus a three-stage burst-write lifecycle.
