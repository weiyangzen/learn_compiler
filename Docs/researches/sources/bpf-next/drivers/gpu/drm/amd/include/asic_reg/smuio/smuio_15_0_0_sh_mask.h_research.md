# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_0_sh_mask.h

Source group: `group-001552-a9fe1b1e3f7e`
Grouped report: `Docs/researches/groups/group-001552-a9fe1b1e3f7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_0_sh_mask.h`
This is the bitfield companion to the 15.0.0 offset header. It defines `SHIFT` and `MASK` macros for the visible SMUIO 15.0.0 blocks: `misc`, `reset`, `tsc`, and `swtimer`. Like the other ASIC headers, it is declarative and likely generated.

Important symbols/configuration:
- `SMUIO_MCM_CONFIG` encodes package topology and console bits; visible fields differ from 14.0.2, including `PKG_SUBTYPE` at bit 18 and a narrower `SOCKET_ID_MASK`
- `IO_SMUIO_PINSTRAP` exposes audio-related strap bits via `AUD_PORT_CONN` and `AUD`
- `SMUIO_GFX_MISC_CNTL` adds visible GFX-off/cold state bits: `SMU_GFX_cold_vs_gfxoff` and `PWR_GFXOFF_STATUS`
- `PWR_DISP_TIMER_ELAPSED_CONTROL` and `PWR_DISP_TIMER2_ELAPSED_CONTROL` introduce elapsed-time count plus compare-enable fields, which were not present in the 14.0.2 mask file shown here
- TSC and core timer control/debug fields are otherwise structurally similar to the earlier generation

Dependencies are the usual pairings: register offsets from `smuio_15_0_0_offset.h` plus MMIO helpers in driver code. The macro naming is consistent enough to support generic bitfield helpers.

Integration role: this file defines how driver code interprets SMUIO 15.0.0 state. The visible fields support platform/package identification, pinstrap decoding, GFX power/reset state inspection, TSC calibration/shadow reads, virtual reset requests, and timer interrupt/elapsed-time programming.

Risks: the most important risk is cross-version field drift. Even identically named registers may have changed bit positions versus 14.x or 15.0.8-era code. The header does not provide typing or validation, so misuse is silent at compile time.

Study notes: this file is a good comparison point against `smuio_14_0_2_sh_mask.h`. The largest visible deltas are the new `IO_SMUIO_PINSTRAP`/`SMUIO_GFX_MISC_CNTL` coverage and the timer elapsed-control fields, plus small but meaningful `SMUIO_MCM_CONFIG` layout changes.
