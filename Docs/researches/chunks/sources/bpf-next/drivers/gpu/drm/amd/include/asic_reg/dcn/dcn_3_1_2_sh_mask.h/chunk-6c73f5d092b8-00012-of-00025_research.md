## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is an auto-generated register bitfield header for AMD DCN 3.1.2 display hardware. It defines `__SHIFT` and `_MASK` macros only, with no executable logic. The visible portion covers multiple display blocks: `ABM2/ABM3` adaptive backlight management, `DPG0-3` display pattern generators, `FMT0-3` formatters, `OPPBUF/OPP_PIPE/OPP_PIPE_CRC`, `DSCRM0-2`, `OPP_TOP`, `DC_PERFMON16`, `ODM0-3`, and the beginning of `OTG0`.

Important symbols are register-field macros grouped by hardware address block comments. Examples:
- `ABM3_DC_ABM1_*` exposes histogram/luma sampling, ACE thresholds/slopes, backlight PWM control, and lock/double-buffer status.
- `DPGx_*` defines test-pattern generation controls: enable, mode, bit depth, dimensions, colors, offsets.
- `FMTx_*` defines output formatting and dithering: clamp ranges, pixel encoding, subsampling, bit-depth reduction, random seeds, 4:2:0/4:2:2 memory/control.
- `OPPBUFx_*`, `OPP_PIPEx_*`, `OPP_PIPE_CRCx_*` describe output-pixel-processor buffering, pipe gating, and CRC capture/result fields.
- `DSCRMx_DSCRM_DSC_FORWARD_CONFIG` selects DSC forwarding sources and double-buffer state.
- `ODMx_OPTC_*` describes output data merger routing, segmentation, DSC byte-per-pixel, clocking, and memory selection.
- `OTG0_OTG_*` is the largest visible block, covering timing totals, blank/sync positions, stereo/interlace, interrupts, CRC windows/results, GSL sync, global update locks, and clock/reset control.

Dependencies are purely compile-time preprocessor dependencies in this file, but these macros clearly rely on companion register-address headers and MMIO helper code elsewhere to be useful. The naming pattern implies integration with code that reads/writes 32-bit hardware registers and composes values using these masks/shifts.

Integration role: this header is part of the hardware programming contract for DCN 3.1.2. Driver code uses it to pack register values, extract status bits, manage double-buffered updates, configure display timing/output formatting, and inspect CRC/perfmon/debug state. Because these constants mirror silicon register layout, they are ABI-like for kernel-to-hardware interaction.

Risks in this chunk:
- It is mechanically repetitive across instances (`DPG0-3`, `FMT0-3`, `ODM0-3`), so copy/paste or generation mistakes would be hard to spot manually.
- Many controls have lock/update-pending bits; callers must sequence writes correctly or program stale state.
- Several fields are full-width `0xFFFFFFFFL`, so misuse can overwrite unrelated packed semantics if a register is not actually monolithic in silicon revisions.
- Mixed-purpose registers combine config and status/ack bits, especially in `OTG0` and `PERFMON`; careless writebacks can clear events unintentionally.
- The chunk ends mid-definition at `OTG0_OTG_DRR_TIMING_INT_STATUS__OTG_DRR_TIMING_UPDATE_`, so this is an incomplete view of the file.

Study notes:
- Read each `addressBlock:` comment as a hardware submodule boundary.
- Treat paired `__SHIFT`/`_MASK` macros as the canonical packing/unpacking spec for that field.
- The repeated numbered blocks are good anchors for understanding per-pipe replication versus shared-top control (`OPP_TOP`, `PERFMON16`).
- `OTG0` is the densest area here and likely central for display timing, interrupt behavior, and update synchronization.
