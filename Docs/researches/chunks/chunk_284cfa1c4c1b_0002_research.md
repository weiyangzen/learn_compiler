# Chunk Research: chunk_284cfa1c4c1b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 2375-4915

## Scope Summary

This chunk is a generated AMD DCN 3.2 register shift/mask header slice. It contains preprocessor constants only, not executable C code. The visible API surface is 2,143 `#define` entries across 375 register-comment blocks: 1,065 `__SHIFT` constants and 1,078 `_MASK` constants. These macros describe bit positions and bit masks for display controller interrupt routing, DMCUB memory/interrupt/mailbox control, display writeback, legacy VGA, MCIF writeback, and MMHUBBUB warmup fields.

The chunk starts in the middle of `OTG2_INTERRUPT_DEST` masks and ends in the middle of `MMHUBBUB_WARMUP_CONTROL_STATUS` masks, so both boundary register descriptions depend on adjacent chunks for complete field coverage.

## API Surface

The exported interface is a large set of register-field macros following the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Some field names themselves contain `MASK`, producing names such as `MCIF_WB_WATERMARK__MCIF_WB_CLI_WATERMARK_MASK_MASK`.

Major visible macro groups:

- `OTG3_INTERRUPT_DEST`, `OTG4_INTERRUPT_DEST`, and `OTG5_INTERRUPT_DEST` define interrupt destination fields for CPU SS, DRR timing, V update, snapshot, force-count, force-vsync, OTG triggers, GSL gap, vertical interrupts, V startup/ready/sync, update-no-lock, and DRR V-total-reach events.
- `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST` define output/connector/audio/AUX/DSC/HPO interrupt destination bits.
- Display power/SMU/DMU groups include `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `SMU_INTERRUPT_CONTROL`, `DMU_MISC_ALLOW_DS_FORCE`, `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_STATUS_2`, `DCPG_INTERRUPT_CONTROL_1`, `DCPG_INTERRUPT_CONTROL_3`, and `DC_IP_REQUEST_CNTL`.
- DMCUB register blocks define region offsets, high offsets, top addresses, code-window base/top/offset registers, interrupt enable/ack/status/type, external interrupt status/context/ack, fault addresses, security/memory controls, inbox/outbox base/size/read/write pointers, timers, scratch registers, GPINT data, low-power wake, memory power, processor ID, and control words.
- DWB top and DWB color-processing blocks define writeback clock/memory power, flow-control window/source sizing, update/CRC/output/overflow/reset controls, HDR multiplier, gamut remap coefficients, output gamma LUT access, and many OGAM RAM A/B region/start/end/offset fields.
- Legacy VGA blocks define page addresses, render/mode/sequencer controls, pitch/base/surface addresses, HDP/cache controls, per-pipe `D1VGA_CONTROL` through `D6VGA_CONTROL`, status/interrupt/control/test/QOS, indexed CRTC/SEQ/GRPH/DAC registers, generic feature/miscellaneous ports, and `VGA_SOURCE_SELECT`.
- MMHUBBUB VGA/MCIF blocks define `MCIF_CONTROL`, write-combine control, outstanding counters, `MCIF_WB_BUFMGR_*`, buffer pitch/status/status2 for buffers 1-4, buffer Y/C low/high addresses, VCE locking/slice fields, p-state/clock/self-refresh controls, security/VMID, luma/chroma sizes, per-buffer resolution, watermarks, and minimum time-to-urgent.
- The chunk ends with `MMHUBBUB_WARMUP_CONFIG` and the first part of `MMHUBBUB_WARMUP_CONTROL_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. All behavior is deferred to C code that includes this header and uses these constants with register access helpers. The effective control-flow role is declarative: callers use `_MASK`/`__SHIFT` pairs to read, write, route, acknowledge, and test individual hardware register fields without hardcoding numeric bit positions at the call site.

Several groups imply common register programming flows:

- Interrupt flows: destination, enable, acknowledge, status, type, and external context fields are used by interrupt setup and service paths.
- DMCUB flows: region address/top/offset fields configure firmware-visible memory windows; inbox/outbox pointer fields support command queues; scratch and GPINT fields support firmware-driver signaling.
- DWB/MCIF writeback flows: clock/memory enable, buffer manager status/control, buffer address/size/resolution, overflow, CRC, and watermark fields support writeback capture setup and monitoring.
- VGA flows: indexed legacy registers and per-pipe controls route or disable legacy VGA behavior across display pipes.

## State Represented

The macros encode hardware state layout, not software-owned data structures. Visible state categories include:

- Interrupt routing and interrupt lifecycle state for OTG, DIG, HPD, audio, AUX, DSC, HPO, DCPG, DMCUB, and DMCUB external interrupts.
- Power-gating and deep-sleep controls for DC domains, DMU, DMCUB memory, writeback clocking, self-refresh, and NB/SCLK p-state handling.
- DMCUB firmware memory map state: region base offsets, high-address fragments, top addresses, code windows, mailbox buffers, timers, scratch registers, fault addresses, and security flags.
- Writeback pipeline state: flow-control windows, source/output sizes, CRC controls/results, gamut remap coefficients, output gamma RAM programming, overflow counters, buffer manager state, buffer addresses, buffer resolution, security/VMID, and watermark/QOS fields.
- VGA compatibility state: VGA memory pages, surface addresses, pipe enable/source routing, cache/HDP behavior, DAC/indexed register interfaces, interrupt/status bits, and QOS control.
- MMHUBBUB warmup state begins here with QOS/AWID and enable/interrupt/increment-address fields, but its full register set continues beyond this chunk.

## Dependencies

Visible dependencies are implicit rather than expressed through `#include`s in this range:

- Consumers depend on exact numeric masks and shifts matching the DCN 3.2 ASIC register specification.
- These definitions are expected to pair with register address definitions from nearby generated headers, likely `dcn_3_2_0_offset.h` or related AMD DCN ASIC register headers.
- Higher-level AMD display code typically uses these constants through register helper macros that combine register offsets, field masks, and shifts for read-modify-write operations.
- The suffix and prefix conventions are externally significant. Code-generation, macro expansion, and table initializers may reference names mechanically; renaming or normalizing them would break consumers.

## Risks

- Generated-header drift is the primary risk. A single incorrect mask, shift, or register/field name can cause silent writes to the wrong hardware bits.
- Boundary incompleteness matters for chunk-level interpretation: line 2375 lacks the preceding `OTG2_INTERRUPT_DEST` shift definitions and early masks, while line 4915 stops before the rest of `MMHUBBUB_WARMUP_CONTROL_STATUS` and subsequent MMHUBBUB fields.
- Repeated patterns across pipes, buffers, and DMCUB code windows are easy to audit incorrectly by eye. Similar-looking fields differ by pipe/buffer/register index and must not be deduplicated manually.
- Fields whose names include `MASK` generate double-mask-looking macro names such as `*_MASK_MASK`; these are intentional generated names and should not be simplified.
- Many full-width masks, high-address fragments, and 13/20/21/27-bit ranges encode hardware-specific width limits. Treating them as generic 32-bit values in consumers can hide truncation bugs.
- Interrupt destination/status/ack macros are hardware side-effect sensitive. Incorrect consumer use can route interrupts to the wrong destination, lose acknowledgements, or leave interrupts stuck pending.

## Unresolved Cross-Chunk References

- The beginning of this chunk is inside `OTG2_INTERRUPT_DEST`; complete `OTG2` shift definitions and first masks are in the previous chunk.
- Earlier chunks likely define `OTG0_INTERRUPT_DEST` and `OTG1_INTERRUPT_DEST`, which are needed to confirm per-OTG consistency across all timing generators.
- Register address macros for all fields in this chunk are outside this range, so this chunk alone cannot map field definitions to MMIO offsets.
- The complete `MMHUBBUB_WARMUP_CONTROL_STATUS` block continues after line 4915; fields visible here include enable and SW interrupt enable, but status/ack/increment-address masks are unresolved in the next chunk.
- Later chunks are needed to determine whether additional MMHUBBUB warmup base/address/min-TTO/control fields complete the warmup programming model started here.
