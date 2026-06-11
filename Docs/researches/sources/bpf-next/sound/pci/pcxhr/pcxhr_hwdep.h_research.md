# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr_hwdep.h

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_hwdep.h`
- Purpose: small header exporting firmware-stage indices and setup/reset entry points.
- Important symbols:
  - `PCXHR_FIRMWARE_*_INDEX` constants define the ordered firmware pipeline: internal xilinx, communication xilinx, DSP EEPROM, DSP boot, DSP main.
  - `pcxhr_setup_firmware()`, `pcxhr_reset_board()`.
- Dependencies/integration:
  - Included by top-level driver and mixer/probe code to coordinate firmware state and resets.
- Risks:
  - Index constants are baked into `pcxhr_setup_firmware()` loops and `mgr->dsp_loaded` bit assignments.
- Study notes:
  - This file is the clearest compact description of the multi-stage boot process.
