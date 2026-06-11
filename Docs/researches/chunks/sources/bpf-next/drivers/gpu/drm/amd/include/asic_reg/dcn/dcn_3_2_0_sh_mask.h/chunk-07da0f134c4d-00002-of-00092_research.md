## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style ASIC register field header for AMD DCN 3.2.0 display hardware. It defines C preprocessor constants for register bit shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; the file is consumed by driver code that reads, writes, or composes MMIO register values.

Important visible areas:

- Interrupt destination registers for display timing/output blocks:
  - `OTG3_INTERRUPT_DEST`, `OTG4_INTERRUPT_DEST`, `OTG5_INTERRUPT_DEST`
  - `DIG_INTERRUPT_DEST`
  - `I2C_DDC_HPD_INTERRUPT_DEST`
  - `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`
  - `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`
- Display clock, power, and DMU/DMCUB control:
  - `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`
  - `DMCUB_SMU_INTERRUPT_CNTL`, `SMU_INTERRUPT_CONTROL`
  - `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`
  - `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_CONTROL_*`
- DMCUB memory/firmware interface fields:
  - Region offset/top-address registers such as `DMCUB_REGION*_OFFSET`, `DMCUB_REGION*_TOP_ADDRESS`
  - Code-window region 3 fields such as `DMCUB_REGION3_CW*_BASE_ADDRESS`
  - Interrupt enable/ack/status/type registers
  - Inbox/outbox base, size, read pointer, write pointer fields
  - Scratch registers `DMCUB_SCRATCH0` through `DMCUB_SCRATCH23`
  - Security/fault fields such as `DMCUB_SEC_CNTL`, `DMCUB_INST_FETCH_FAULT_ADDR`, `DMCUB_DATA_WRITE_FAULT_ADDR`
- Display Writeback blocks:
  - DWB top/control fields: `DWB_ENABLE_CLK_CTRL`, `FC_MODE_CTRL`, `FC_WINDOW_*`, `DWB_CRC_*`, `DWB_OVERFLOW_*`
  - DWB color-processing fields: gamut remap coefficients, OGAM LUT control/data, RAMA/RAMB transfer-function regions
- VGA compatibility/display fields:
  - `VGA_RENDER_CONTROL`, `VGA_MODE_CONTROL`, `VGA_HDP_CONTROL`
  - `D1VGA_CONTROL` through `D6VGA_CONTROL`
  - legacy VGA indexed register masks such as `CRTC8_IDX`, `SEQ8_IDX`, `DAC_DATA`, `GENMO_*`
- MMHUBBUB / MCIF writeback fields:
  - `MCIF_CONTROL`, outstanding counters
  - `MCIF_WB_BUFMGR_*`
  - writeback buffer status/address/size/resolution fields
  - QoS, watermark, VMID, security, and p-state related fields

Dependencies are implicit: these macros depend on matching register address definitions elsewhere and on driver helper macros/functions that apply masks and shifts. The chunk itself only supplies bit-layout metadata.

Integration role: this header is ABI-adjacent hardware-description source. Driver code uses these constants to program display interrupts, power gating, DMCUB firmware communication, writeback capture, VGA compatibility paths, and memory-client behavior for this ASIC generation.

Risks:

- Any incorrect mask or shift can cause writes to the wrong hardware bit, affecting interrupts, power state, firmware boot/IPC, display writeback, or legacy VGA behavior.
- Many repeated structures differ only by index, so copy/paste or generation errors are hard to spot manually.
- Some names preserve hardware spelling, including `INTERRPUT`; consumers must use the exact macro spelling.
- The chunk starts mid-file and ends mid-definition, so surrounding include guards, register address pairings, and later fields are not visible.

Study notes:

- Treat this as generated register metadata, not hand-authored logic.
- Read macros in pairs: the `__SHIFT` gives the bit position, while `_MASK` gives the field mask in the raw register value.
- Repeated indexed blocks reveal hardware topology: OTG instances, DMCUB regions/windows, DWB OGAM banks, VGA pipes, and MCIF writeback buffers.
- For debugging register writes, verify both the address definition from the companion register header and the mask/shift from this file.
