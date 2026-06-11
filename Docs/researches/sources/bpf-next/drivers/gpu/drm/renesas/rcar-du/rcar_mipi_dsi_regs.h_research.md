# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi_regs.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi_regs.h`
- Purpose: exhaustive register/bitfield definitions for the R-Car DSI transmitter: command, RX, video, PPI, clock, PLL, and PHY test interfaces.
- Important symbols: `TXCM*` and `RXP*` for command path, `TXVM*` for video-mode packetization/timings, `PPI*`/`PPICL*` for lane/clock control, `CLOCKSET*`/`VCLKSET`/`PHYSETUP` for PLL and video clocking, and `PHTW/PHTR/PHTC` for PHY test writes.
- Dependencies/configuration: uses `BIT_U32`, `GENMASK_U32`, and `FIELD_PREP`; semantics match code in `rcar_mipi_dsi.c`.
- Integration role: hardware ABI for both bridge/video startup and command-mode transport.
- Risks: many fields are tightly coupled to hardware sequencing; incorrect mask/value composition can look syntactically fine but wedge the PHY or link state machines.
- Study notes: the register blocks map closely onto the implementation phases in the `.c` file, which makes cross-reading effective.
