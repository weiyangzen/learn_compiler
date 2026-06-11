# Research: sources/bpf-next/drivers/parport/Kconfig

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parport/Kconfig`
- Purpose: Kconfig menu for the parport subsystem and its low-level drivers.
- Important symbols/config:
  `PARPORT` is the top-level tristate.
  `PARPORT_PC` depends on `ARCH_MIGHT_HAVE_PC_PARPORT || PCI` and `HAS_IOPORT`.
  `PARPORT_PC_SUPERIO` is explicitly disabled on `PARISC`.
  `PARPORT_GSC` defaults to `GSC` and selects `PARPORT_NOT_PC`.
  `PARPORT_1284` gates advanced IEEE 1284 code, including `daisy.o` and `probe.o` in the Makefile.
- Dependencies:
  architecture booleans such as `GSC`, `SGI_IP32`, `AMIGA`, `ATARI`, `SBUS`, plus PCI/PCMCIA/8250 prerequisites.
- Integration role: compile-time selector tying generic parport code to architecture-specific backends, including the PA-RISC paths via `PARPORT_GSC` and SuperIO-driven `PARPORT_PC`.
- Risks:
  PA-RISC has two distinct hardware stories here: GSC-native parport and PC-style SuperIO; misconfiguration can build the wrong backend.
- Study notes:
  the help text explicitly documents the PA-RISC exception for `PARPORT_PC`;
  `PARPORT_NOT_PC` is a silent helper symbol used by non-PC drivers.
