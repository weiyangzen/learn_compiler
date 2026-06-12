# Chunk Research: chunk_3fa684cc7fb9_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`  
Line range: 2510-4800

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header segment. It contains only C preprocessor constants for hardware register bit fields: 2,192 visible `#define` lines, with 1,088 `__SHIFT` constants and 1,104 `_MASK` constants. The range starts in the middle of the `DMCU_INTERRUPT_STATUS` register group and ends just after the first three shift constants of `DISP_INTERRUPT_STATUS_CONTINUE18`, so both boundaries split logical register definitions.

The macro naming convention is `REGISTER__FIELD__SHIFT` for bit positions and `REGISTER__FIELD_MASK` for already-positioned masks. Consumers use these names through AMDGPU/DC register helper macros to pack field values, clear fields, decode MMIO reads, and build ASIC-specific register field tables.

## APIs And Visible Macro Surface

The visible API is the generated macro namespace, not callable functions. Major macro families in this chunk are:

- DMCU interrupt status, enable, route, count, and XIRQ selection registers: `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, `DMCU_INTERRUPT_STATUS_2`, `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK*`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL*`, and `DMCU_INT_CNT*`.
- DMCU master/slave communication and scratch registers: `DC_DMCU_SCRATCH`, `MASTER_COMM_DATA_REG1/2/3`, `MASTER_COMM_CMD_REG`, `MASTER_COMM_CNTL_REG`, `SLAVE_COMM_DATA_REG1/2/3`, `SLAVE_COMM_CMD_REG`, and `SLAVE_COMM_CNTL_REG`.
- DMCU performance-monitor interrupt registers: `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`, plus matching `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `5` and `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `5`.
- DisplayPort receiver interrupt registers: `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1`, covering AUX, HPD, link-loss, CRC, symbol-lock, and decode-error style sources for DPRX0 through DPRX5.
- DMU security and RBBM interface registers under `dce_dc_dmu_fgsec_dispdec` and `dce_dc_dmu_rbbmif_dispdec`: `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG`.
- DC performance monitor registers under `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON2_PERFCOUNTER_CNTL`, `DC_PERFMON2_PERFCOUNTER_CNTL2`, `DC_PERFMON2_PERFCOUNTER_STATE`, `DC_PERFMON2_PERFMON_CNTL`, `DC_PERFMON2_PERFMON_CNTL2`, `DC_PERFMON2_PERFMON_CVALUE_INT_MISC`, `DC_PERFMON2_PERFMON_CVALUE_LOW`, `DC_PERFMON2_PERFMON_HI`, and `DC_PERFMON2_PERFMON_LOW`.
- IHC/GPU timer and display interrupt fanout registers under `dce_dc_dmu_ihc_dispdec`: `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_VSTARTUP`, `DC_GPU_TIMER_READ`, `DC_GPU_TIMER_READ_CNTL`, `DISP_INTERRUPT_STATUS`, and `DISP_INTERRUPT_STATUS_CONTINUE` through the beginning of `DISP_INTERRUPT_STATUS_CONTINUE18`.

The direct ASIC-specific include sites found for this header are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`. Those files include the matching `dcn_3_1_6_offset.h` beside this shift/mask header, then use generated helper conventions such as field-mask and field-shift extraction.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is external and compile-time:

1. DCN 3.1.6 display code includes `dcn_3_1_6_offset.h` for register addresses and this `dcn_3_1_6_sh_mask.h` file for field layout.
2. Register helper macros token-paste register and field names into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` definitions in this file.
3. Driver code performs reads, writes, and read-modify-write operations using the derived masks and shifts.

Interrupt-related macro groups imply several hardware control paths outside this file: status bits report pending conditions, clear/ack fields clear latched hardware status, enable-mask fields route interrupt sources to the host or DMCU microcontroller, and XIRQ selector fields choose microcontroller interrupt lines. The actual sequencing, locking, polling, interrupt acknowledgement, and error handling are implemented by AMDGPU display/DC/DMUB code outside this generated header.

## State And Data Model

The state represented here is hardware register state, not C variables. Important state categories visible in this chunk include:

- DMCU interrupt state for ABM, MCP/SCP, external software interrupts, microcontroller internal/time-out interrupts, DCPG domain power-up/down interrupts, VBLANK interrupts, OTG range timing updates, and generic DMCU interrupts.
- Host and microcontroller interrupt routing state through `DMCU_INTERRUPT_TO_HOST_EN_MASK` and `DMCU_INTERRUPT_TO_UC_EN_MASK*`.
- DMCU interrupt-count latches in `DMCU_INT_CNT`, `DMCU_INT_CNT_CONTINUE`, `DMCU_INT_CNT_CONT2`, and `DMCU_INT_CNT_CONT3`.
- DMCU firmware/clock/communication state, including scratch storage, firmware checksum sample byte position, UC clock-gating control, and master/slave command/data/flag registers.
- Performance-monitor interrupt state for DWB, AZ, DCFE, HUBP, DPP, OPP, OPTC, DCCG, HUBBUB, DCHUBBUB, DSC, DIO, HPO, DCCG audio, DMU, MMHUBBUB, and DWB subcomponents.
- RBBMIF timeout and security state: timeout delay, request hold, timed-out client bitmaps, timeout address/op/read-write/ack/mask fields, timeout-disable bitmaps for clients 0-38, and invalid-access status fields.
- DC performance-monitor configuration/state: event selection, counted value selection, increment/run modes, counter state per counter 0-7, report counts, counter-off interrupt enable/status/ack/type fields, read selectors, and low/high counter values.
- Display interrupt fanout state for OTG vertical interrupts, DPP/DWB/DSC/DIO/DCCG/HPO/HUBBUB/HUBP/DCPG/perfmon sources, and chained continue bits linking one display interrupt status register to the next.

Most status/clear pairs share the same bit position and mask. For example, occurred/status and clear/ack fields often alias intentionally because hardware commonly uses the same bit position for read status and write-one-to-clear behavior.

## Dependencies

This chunk structurally depends on the rest of `dcn_3_1_6_sh_mask.h` for the file-level include guard and for adjacent register groups that are split by the requested range. It also depends on companion generated address headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`, because this file provides field layouts but not MMIO offsets.

Runtime consumers depend on AMDGPU display register helpers that understand the generated naming convention and combine offsets, base indices, shifts, and masks. The observed direct consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`, which builds DCN 3.1 DMUB register, mask, and shift tables for the DCN 3.1.6 ASIC variant.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes this header during DCN 3.1.6 resource setup.

Related dependencies outside this chunk include IRQ source description headers such as `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, where logical interrupt source IDs refer to display interrupt register/field names such as `DISP_INTERRUPT_STATUS_CONTINUE17` and HUBP flip/perfmon fields. Those headers provide source identity and trigger semantics; this chunk provides only bit layout.

## Risks And Edge Cases

- The requested range splits `DMCU_INTERRUPT_STATUS` at the beginning and `DISP_INTERRUPT_STATUS_CONTINUE18` at the end. Any per-register analysis must merge adjacent chunks before claiming complete coverage for those registers.
- The macros are untyped preprocessor constants. Including the wrong ASIC-generation header or pairing a field macro with the wrong register offset can compile cleanly while programming the wrong hardware bits.
- Shift/mask consistency is critical. Each `__SHIFT` must correspond to the low set bit of the matching `_MASK`, and mask width must match the hardware field width. A generator error or manual edit could silently corrupt read-modify-write behavior.
- Several field names intentionally contain suffixes such as `_MASK_MASK` because the hardware field itself is named `..._MASK`. These are awkward but valid generated names; cleanup attempts can break token-pasted helper macros.
- Interrupt status, clear, and ack fields often share the same bit. Treating a write-one-to-clear bit as a normal writable state bit can accidentally drop interrupts.
- Chained `DISP_INTERRUPT_STATUS_CONTINUE*` fields use bit 31 as the next-register indicator. Consumers that scan display interrupts must preserve the chain semantics across the full register sequence, including continuation registers outside this chunk.
- `RBBMIF_TIMEOUT_DIS` spans clients 0-31 and `RBBMIF_TIMEOUT_DIS_2` spans clients 32-38. Code that assumes a single 32-bit bitmap will miss high-numbered clients.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on consumers treating these as 32-bit register values despite the C literal suffix being `L`.
- Display interrupt groups reference per-instance hardware blocks up to HUBP7, DPP5, DWB3, DSC3, HPO3, and DCPG domains 0-7. Consumers must still check actual ASIC resource counts before enabling or servicing fields.

## Unresolved Cross-Chunk References

- Lines before 2510 contain the start of `DMCU_INTERRUPT_STATUS`, including the first shift definitions for ABM1, MCP/SCP, external software, UC internal, UC register read timeout, and DCPG/VBLANK fields. This report sees only the continuation of that register plus its masks.
- Lines after 4800 contain the remainder of `DISP_INTERRUPT_STATUS_CONTINUE18`, including additional DCIO DPCS error masks, DCPG power-down masks, and the chain to `DISP_INTERRUPT_STATUS_CONTINUE19`.
- The file-level include guard and earlier address blocks are outside this chunk.
- Register offsets and base indices for the visible register names are outside this file in companion offset headers.
- The code that interprets DMCU, DMUB, RBBMIF, performance-monitor, GPU timer, and display interrupt fields is outside this chunk in AMDGPU display/DC/DMUB source files and IRQ metadata headers.
- Hardware behavior details such as whether a bit is level, pulse, sticky, write-one-to-clear, or masked-by-enable are only inferable from field names here; authoritative semantics require adjacent generated documentation, IRQ source headers, or the consuming driver code.
