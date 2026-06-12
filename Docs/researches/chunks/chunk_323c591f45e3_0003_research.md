# Chunk Research: chunk_323c591f45e3_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 4729-7159

## Chunk Role

This chunk is part of a generated AMD DCN 2.1 ASIC register field header. It exports C preprocessor constants only: every visible API is a `#define` naming a register field's bit shift (`__SHIFT`) or bit mask (`_MASK`). There are no functions, structs, enums, storage definitions, includes, or executable control flow in this range.

The consumer-facing API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: field mask for extracting or composing that field.

These macros are intended to be paired with address macros from the matching DCN 2.1 offset header and with AMD display register helper macros that perform read/modify/write or field extraction.

## Register Blocks and APIs

The chunk starts mid-way through `DMU_INTERRUPT_DEST` at line 4729. The missing first fields are in the previous chunk, but this range provides the remaining shift constants and all visible masks for DMCUB/DMCU mailbox, perfmon, ABM, GPINT2, undefined-address, RBBMIF timeout, internal, and SCP interrupt destination bits.

Interrupt routing field groups dominate lines 4772-5634:

- `DCPG_INTERRUPT_DEST` and `DCPG_INTERRUPT_DEST2` define display clock/power-gating domain power-up and power-down interrupt destination bits for domains 0-21.
- `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, and `DSC_INTERRUPT_DEST` map many display-core interrupt sources to destination bit positions.
- Repeated indexed blocks encode hardware instances in the macro name, for example `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, AUX1 through AUX6 fields under `AUX_INTERRUPT_DEST`, HPD1 through HPD6 fields under `HPD_INTERRUPT_DEST`, and DSC0 through DSC5 fields under `DSC_INTERRUPT_DEST`.

Writeback/converter/scaler fields begin at address block `dce_dc_wb0_dispdec_cnv_dispdec` on line 5635:

- `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, `CNV_WINDOW_START`, `CNV_WINDOW_SIZE`, `CNV_UPDATE`, `CNV_SOURCE_SIZE`, `CNV_TEST_*`, `WB_DEBUG_CTRL`, `WB_DBG_MODE`, `WB_HW_DEBUG`, `WB_SOFT_RESET`, `WB_WARM_UP_MODE_CTL*`, and `CNV_TEST_DEBUG_*` describe writeback enable, clock/memory power gating, capture/conversion mode, crop/source sizes, update lock/pending/taken state, CRC/debug, reset, and warm-up fields.
- `WBSCL_*` fields in address block `dce_dc_wb0_dispdec_wbscl_dispdec` cover writeback scaler coefficient RAM selection/data, mode, tap counts, destination size, horizontal/vertical ratios and initial values, rounding/clamp values, overflow and coefficient-conflict interrupt/status/ack fields, CRC/debug fields, backpressure count, and outside-pixel strategy fields.
- `DC_PERFMON3_*` fields in address block `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` expose perf counter selection, event selection, run/active/restart control, counted-value type, stop/counter-offset selection, per-counter state selection, perfmon state/report count, counter-off interrupt controls, counter interrupt status/ack bits, and low/high counter read values.

MCIF writeback fields for `MCIF_WB0` and `MCIF_WB1` occupy lines 6069-6833:

- Each instance defines buffer manager software control, current-line/status, buffer pitch, four buffer status/status2 groups, arbitration control, SCLK/watermark controls, debug index/data, Y/C buffer addresses and offsets, VCE lock/interrupt controls, P-state latency and control, watermark, clock gating, warm-up, self-refresh, QoS, luma/chroma size, high address bits, and per-buffer resolution fields.
- `MCIF_WB0` additionally includes `MCIF_WB0_MCIF_WB_SECURITY_LEVEL`; in the visible `MCIF_WB1` block there is no corresponding security-level comment before `MCIF_WB1_MCIF_WB_BUF_LUMA_SIZE`.
- Buffer status fields are repeated for buffers 1-4 and encode active, software/VCE lock, overflow, disable, mode, buffer tag, next buffer, field, current line, line/frame error, new-content, color-depth, TMZ, Y/C overrun, and eye flag bits.

MMHUBBUB and VGAIF fields appear at lines 6834-6939:

- `WBIF0_MISC_CTRL`, `WBIF0_SMU_WM_CONTROL`, and `WBIF0_PHASE*_OUTSTANDING_COUNTER` define writeback interface clock/deep-sleep, SMU watermark request/ack/status, and outstanding counter fields.
- `VGA_SRC_SPLIT_CNTL`, `MMHUBBUB_MEM_PWR_STATUS`, `MMHUBBUB_MEM_PWR_CNTL`, `MMHUBBUB_CLOCK_CNTL`, `MMHUBBUB_SOFT_RESET`, `DMU_IF_ERR_STATUS`, and `MMHUBBUB_CLIENT_UNIT_ID` define VGA split selection, memory power state/control for VGA and MCIF DWB0 memories, clock-gate disables, soft resets, DMU interface error status/clear, and client unit IDs.
- `MCIF_CONTROL`, `MCIF_WRITE_COMBINE_CONTROL`, and `MCIF_PHASE*_OUTSTANDING_COUNTER` expose VGAIF MCIF enable, write-combine timeout, and outstanding counters.

`DC_PERFMON4_*` fields at lines 6940-7075 mirror the `DC_PERFMON3_*` shape for the MMHUBBUB perfmon block.

Azalia HDA stream fields begin at line 7078:

- Streams 0-6 each define `AZF0STREAMn_AZALIA_STREAM_INDEX` (`AZALIA_STREAM_REG_INDEX`, `AZALIA_STREAM_REG_WRITE_EN`) and `AZF0STREAMn_AZALIA_STREAM_DATA` (`AZALIA_STREAM_REG_DATA`).
- The chunk ends part-way through stream 7 after `AZF0STREAM7_AZALIA_STREAM_INDEX__AZALIA_STREAM_REG_INDEX_MASK` on line 7159; the stream 7 write-enable mask and data register fields continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The only flow implied by the data is register-access sequencing performed by downstream driver code:

- A register helper selects the address from `dcn_2_1_0_offset.h`.
- A caller uses these `_MASK` and `__SHIFT` constants to compose, update, or decode individual bitfields.
- Status/ack pairs such as overflow, conflict, buffer-manager, perf counter, watermark, DMU error, and interrupt destination fields rely on hardware register semantics outside this header.

## State Model

The chunk describes hardware state rather than C state. Important state categories visible here include:

- Interrupt destination/routing bits for DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG, DIG, DIO/DCIO, HPD, Azalia, AUX, and DSC blocks.
- Writeback enablement, update-lock state, frame capture controls, window/source dimensions, scaler coefficients, scaler overflow/conflict status, test CRC values, and debug selectors.
- MCIF writeback buffer manager state for two instances and four buffers per instance, including active/locked/overflow/error/current-line/next-buffer fields.
- Memory power, clock gating, soft reset, P-state/watermark, QoS, security/TMZ, and outstanding-request counters for writeback and hubbub/VGAIF paths.
- Perfmon counter configuration, counter state, interrupt status/ack, and readback fields for perfmon blocks 3 and 4.
- HDA Azalia stream indirect index/data register state for streams 0-7, with stream 7 incomplete in this chunk.

Because these are macros, this file itself owns no mutable state and performs no synchronization.

## Dependencies

Direct compile-time dependencies are implicit:

- Consumers include this header directly in DCN 2.1 display code, including `display/dmub/src/dmub_dcn21.c`, `display/dc/irq/dcn21/irq_service_dcn21.c`, GPIO DCN 2.1 files, and `display/dc/resource/dcn21/dcn21_resource.c`.
- The field macros are meaningful only with matching register address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`.
- The macro naming and values are generated from ASIC register specifications and are duplicated or varied across adjacent DCN/DCE generations. Similar names appear in DCN 1.0, 2.0, 3.x, and 4.x headers, but bit positions can differ by generation, especially interrupt destination fields.
- Downstream helper macros in AMD display code commonly assume the `_MASK`/`__SHIFT` naming pattern; renaming or deleting these constants breaks compile-time register field assembly.

## Risks and Review Notes

- Boundary risk: the chunk begins inside `DMU_INTERRUPT_DEST` and ends inside `AZF0STREAM7_AZALIA_STREAM_INDEX`. Any merged report must combine adjacent chunks before treating those register groups as complete.
- Generated-header risk: manual edits to a value can silently redirect interrupt routing, status interpretation, clock/power gating, buffer addressing, or perfmon behavior. There is no local type checking beyond C macro expansion.
- Generation-drift risk: same macro names across ASIC generations can have different shift/mask values. Including a mismatched `*_sh_mask.h` with a different offset header would compile but program the wrong bits.
- Status/ack semantics are not encoded. Macros such as `*_ACK`, `*_STATUS`, `*_CLEAR`, and interrupt enables need hardware-specific read/write ordering not visible here.
- Several fields use full-width masks (`0xFFFFFFFFL`) or high-bit masks (`0x80000000L`, `0xE0000000L`); call sites must use unsigned-width-safe operations to avoid sign-extension or truncation on unusual build assumptions.
- Repeated instance blocks invite copy/paste mistakes in consumers: `MCIF_WB0` versus `MCIF_WB1`, buffer 1-4 fields, OTG0-5, AUX1-6, HPD1-6, DSC0-5, and Azalia stream 0-7 are structurally similar but not interchangeable.

## Unresolved Cross-Chunk References

- Previous chunk owns the start of `DMU_INTERRUPT_DEST`, including the comment header and first shift constants for timer, GPINT, and inbox fields before line 4729.
- Next chunk owns the rest of `AZF0STREAM7_AZALIA_STREAM_INDEX` and `AZF0STREAM7_AZALIA_STREAM_DATA`, plus subsequent Azalia miscellaneous registers.
- Whole-file context is needed to confirm header guards, include ordering, generation provenance comments, and whether any aliases or helper macros are defined outside this range.
- Runtime meaning of each bitfield depends on DCN 2.1 register-address definitions and downstream register access helpers, not present in this chunk.
