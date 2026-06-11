# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr_core.h

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_core.h`
- Purpose: exported low-level interface and protocol constants for DSP messaging, IO register selection, codec SPI register identifiers, and interrupt entry points.
- Important symbols:
  - Firmware-stage API declarations: `pcxhr_reset_*`, `pcxhr_load_*_binary`.
  - RMH definitions: `struct pcxhr_rmh`, `CMD_*` enum, `PCXHR_SIZE_MAX_*`.
  - Field masks: `MASK_DSP_WORD`, `MASK_FIRST_FIELD`, `FIELD_SIZE`, `DSP_EXT_CMD_SET`.
  - IO-number register selectors and status-register constants used across clock, mixer, and proc logic.
  - Codec-address constants for CS8416/CS8420/CS4271 and chip-select signatures.
- Dependencies/integration:
  - Shared by generic driver, firmware loader, mixer logic, and HR22 support where generic DSP protocol still applies.
- Risks:
  - This header encodes protocol ABI with the DSP firmware; changing values here would silently break command framing.
  - `DSP_EXT_CMD_SET(x)` gates alternative command layouts by DSP version threshold; mixed-version testing matters.
- Study notes:
  - The command enum plus `pcxhr_dsp_cmds[]` in `pcxhr_core.c` form the effective firmware command table.
  - IO register constants are not normal CPU register offsets; they are logical selectors sent through `CMD_ACCESS_IO_*`.
