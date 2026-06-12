# Chunk Research: chunk_af186878e4bc_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 2373-4915

## Scope

This chunk is a generated-style AMD DCN 3.2.1 register shift/mask header slice. It contains preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values. There are no C functions, structs, enums, inline helpers, or runtime statements in this range.

The chunk starts in the middle of `OTG2_INTERRUPT_DEST` mask definitions and ends in the middle of `MMHUBBUB_WARMUP_CONTROL_STATUS` definitions.

## APIs and Register Surfaces

The API exposed by this chunk is the macro namespace consumed by AMDGPU DC/DCN register access helpers. Each register field generally appears as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups visible in this chunk:

- OTG interrupt routing: tail of `OTG2_INTERRUPT_DEST`, then complete `OTG3_INTERRUPT_DEST`, `OTG4_INTERRUPT_DEST`, and `OTG5_INTERRUPT_DEST` fields for CPU SS, DRR timing, V update, snapshot, forced count/sync, triggers, vertical interrupts, vstartup/vready/vsync, no-lock update, and DRR v-total reach destinations.
- Display output interrupt routing: `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST`.
- DMU miscellaneous and power gating blocks: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `SMU_INTERRUPT_CONTROL`, `DMU_MISC_ALLOW_DS_FORCE`, `DOMAIN{0,1,2,3,16,17,18,19}_PG_CONFIG`, `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_STATUS_2`, `DCPG_INTERRUPT_CONTROL_1`, `DCPG_INTERRUPT_CONTROL_3`, and `DC_IP_REQUEST_CNTL`.
- DMCUB memory, interrupt, mailbox, timer, scratch, control, and fault registers: region offsets/top addresses for regions 0, 1, 2, 4, 5, 6, 7 and region 3 CW0-CW7 windows; `DMCUB_INTERRUPT_ENABLE`, `ACK`, `STATUS`, `TYPE`, external interrupt status/context/ack, fetch/write/undefined-address fault addresses, security and memory controls, inbox/outbox base/size/read/write pointers, timer triggers/window/current, scratch0-scratch23, GPINT datain/dataout registers, processor ID, and low-power/memory power controls.
- DWB top and color pipeline registers: DWB clock/memory power, frame capture mode and flow controls, source/window sizes, update and CRC controls, output control, backpressure, host read, overflow status/counter, soft reset, HDR multiplier, gamut remap mode/format/matrices, OGAM control/LUT, RAM A and RAM B start/end/offset/region programming.
- VGA and legacy MMHUBBUB VGA registers: VGA page addresses, render/sequencer/mode/surface/memory/HDP/cache controls, D1-D6 VGA controls, status/interrupt clear/status/control, main/test/QOS/source select, CRTC/SEQ/GRPH/DAC indexed I/O style registers, and related `GEN*`/`ATTR*` aliases.
- MCIF and MCIF writeback blocks: `MCIF_CONTROL`, write-combine and outstanding counters, `MCIF_WB_BUFMGR_*`, buffer pitch, per-buffer status/status2 for buffers 1-4, Y/C low and high addresses, resolution, VCE lock/slice controls, pstate/SCLK/self-refresh/QOS/security controls, buffer luma/chroma size, arbitration, test debug, watermark, VMID, and minimum TTO fields.
- MMHUBBUB warmup start: `MMHUBBUB_WARMUP_CONFIG` and the first fields of `MMHUBBUB_WARMUP_CONTROL_STATUS`.

## Control Flow

There is no executable control flow. The only ordering is textual grouping by hardware address block comments and register comments. Runtime behavior is introduced by downstream C code that includes this header and passes these macros to register read/modify/write helpers.

Important implicit flow for consumers:

- A consumer selects a register field macro pair.
- It shifts a value by the `__SHIFT` macro and masks it with the `_MASK` macro, usually through AMD register helper macros.
- Hardware side effects depend on the target register, not on this header. Interrupt ACK bits, status bits, lock bits, power-gating controls, and buffer manager fields are all potentially side-effectful when written by register access code elsewhere.

## State Model

This chunk describes hardware state layout, not software-owned state.

- Interrupt destination and enable/status/ack fields model routing and lifecycle state for display, DMCUB, HPD, AUX, audio, DSC, DIO/DCIO, and power-gating interrupts.
- DMU and DCPG fields model display power-gating requests, status, interrupt masks, and force/deep-sleep controls.
- DMCUB fields model firmware memory windows, mailbox rings, scratch registers, interrupt classification, fault addresses, security controls, and processor/control state.
- DWB and OGAM fields model writeback capture state, color conversion/gamut/OGAM LUT programming, CRC/overflow state, output format, and frame capture geometry.
- VGA fields model legacy VGA aperture, indexed register access, render/mode/cache/interrupt/status controls, and per-pipe VGA enables.
- MCIF writeback fields model buffer manager ownership/locks, active buffer status, overflow/new-content flags, memory addresses, sizes, resolutions, arbitration, watermark, pstate, security, and VMID controls.
- MMHUBBUB warmup fields begin modeling warmup QOS/AWID and warmup control/status bits.

## Dependencies

Direct dependencies are preprocessor-level only:

- This header depends on inclusion by AMDGPU/DCN code that knows the register addresses from companion `*_offset.h` headers and register access helper macros.
- The naming convention must remain synchronized with generated register lists and with code using macros such as `REG_FIELD`, `REG_SET`, `REG_UPDATE`, or table initializers that concatenate register and field names.
- Field meanings depend on AMD DCN 3.2.1 hardware documentation and matching generated headers for offsets/defaults. This chunk alone supplies only bit positions and masks.

Visible address block comments indicate the hardware blocks covered here:

- `dce_dc_dmu_dmu_misc_dispdec`
- `dce_dc_dmu_dc_pg_dispdec`
- `dce_dc_dmu_dmcub_dispdec`
- `dce_dc_wb0_dispdec_dwb_top_dispdec`
- `dce_dc_wb0_dispdec_dwbcp_dispdec`
- `dce_dc_mmhubbub_vga_dispdec`
- `dce_dc_mmhubbub_vgaif_dispdec`
- `dce_dc_mmhubbub_mcif_wb0_dispdec`
- `dce_dc_mmhubbub_mmhubbub_dispdec`

## Risks and Edge Cases

- The chunk begins after the `OTG2_INTERRUPT_DEST` `__SHIFT` definitions, so local analysis of OTG2 is incomplete unless the previous chunk is merged.
- The chunk ends before all `MMHUBBUB_WARMUP_CONTROL_STATUS` fields and following warmup/MMHUBBUB registers are visible, so warmup control reporting is incomplete in this chunk.
- Generated macro names are long and highly regular; manual edits can silently break token-concatenation users even when the numeric mask remains plausible.
- Some names include repeated `MASK` tokens, such as fields named `*_MASK` producing macros like `MCIF_WB_WATERMARK__MCIF_WB_CLI_WATERMARK_MASK_MASK`; these are expected from field naming but are easy to misread as generator mistakes.
- Several registers expose write-one/ack/status-looking fields (`*_ACK`, `*_STATUS`, interrupt controls, overflow/status clear, VCE locks). Incorrect downstream use of masks can acknowledge or alter hardware state unexpectedly.
- Address fields are split into low/high registers and may represent wider physical addresses. Consumers must combine them with the corresponding offset/address register semantics from other chunks and offset headers.
- Repeated per-instance groups for OTG3-5, DWB OGAM RAM A/B regions, VGA D1-D6 controls, MCIF WB buffers 1-4, and DMCUB CW0-CW7 windows invite copy/paste or index mapping errors in tables.

## Unresolved Cross-Chunk References

- `OTG2_INTERRUPT_DEST` is partial here. Its earlier `__SHIFT` definitions and the register comment start before line 2373.
- `OTG0_INTERRUPT_DEST`, `OTG1_INTERRUPT_DEST`, and the start of `OTG2_INTERRUPT_DEST` are outside this chunk but are likely needed to understand full OTG interrupt destination coverage.
- `MMHUBBUB_WARMUP_CONTROL_STATUS` continues after line 4915 with its remaining masks, and subsequent warmup/MMHUBBUB register definitions are outside this chunk.
- Register addresses, reset values, and any instance tables are not in this `*_sh_mask.h` slice. They must be resolved from companion generated headers and AMDGPU DCN source that includes this file.
- Runtime semantics for DMCUB inbox/outbox, interrupt ACK/status behavior, DWB buffer manager ownership, VGA legacy access, and MCIF writeback watermarks are implemented in other source files and cannot be determined from this macro-only chunk alone.
