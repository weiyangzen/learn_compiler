# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/Makefile

Source group: `group-002454-c8582159cdf7`
Grouped report: `Docs/researches/groups/group-002454-c8582159cdf7_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/Makefile`
Purpose: build wiring for the Freescale FMAN subsystem.

Important symbols/configuration:
- Adds a local include path with `subdir-ccflags-y += -I$(srctree)/drivers/net/ethernet/freescale/fman`.
- Splits the subsystem into three composite objects under `CONFIG_FSL_FMAN`:
  - `fsl_dpaa_fman.o` from `fman_muram.o fman.o fman_sp.o fman_keygen.o`
  - `fsl_dpaa_fman_port.o` from `fman_port.o`
  - `fsl_dpaa_mac.o` from `mac.o fman_dtsec.o fman_memac.o fman_tgec.o`

Integration role:
- Encodes the subsystem’s internal component boundaries: MURAM/core/service/keygen, port handling, and MAC variants.
- Connects directly to the `FSL_FMAN` Kconfig symbol.

Risks:
- The forced include path can hide header-collision issues or make local-header dependencies less obvious.
- Object grouping hints at link-time module boundaries; moving code between these groups may affect symbol visibility and init ordering.

Study notes:
- This file is a concise subsystem map for FMAN source organization.
- Use it as an index for follow-up code reading, especially to separate core FMAN logic from MAC-specific implementations.
