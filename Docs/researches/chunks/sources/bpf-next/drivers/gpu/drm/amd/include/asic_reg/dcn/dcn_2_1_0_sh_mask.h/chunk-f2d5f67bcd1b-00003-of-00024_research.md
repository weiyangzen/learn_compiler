## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

- **Purpose:** This chunk is a generated-style DCN 2.1 register bitfield header for AMD display hardware. It defines `__SHIFT` and `__MASK` macros used to pack/unpack MMIO register fields for interrupt routing, writeback, scaler, MMHUBBUB/MCIF, perfmon, and HDA/Azalia stream blocks. There is no executable logic here; the file is data for register programming.

- **Important symbols/configuration:** The dominant pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`, typically one pair per hardware field. Large visible groups include:
  - Interrupt destination maps such as `DMU_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and per-`OTGx_INTERRUPT_DEST`.
  - Writeback/conversion block controls under `dce_dc_wb0_dispdec_cnv_dispdec`, including `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, `CNV_WINDOW_*`, `CNV_UPDATE`, CRC/test/debug registers, and warm-up/reset controls.
  - Writeback scaler controls under `dce_dc_wb0_dispdec_wbscl_dispdec`, including coefficient RAM programming (`WBSCL_COEF_RAM_*`), tap counts, scaling ratios/init values, clamp/outside-pixel strategy, overflow/conflict status, and CRC/debug registers.
  - DC perfmon programming for `DC_PERFMON3_*` and `DC_PERFMON4_*`, exposing event selection, run/stop gating, interrupt status/ack, and counter readback fields.
  - MCIF writeback buffer manager registers for `MCIF_WB0_*` and `MCIF_WB1_*`, covering enable/lock/interrupts, per-buffer status, address programming, pitch/size/resolution, VMID/security, watermarks, QoS, and pstate/self-refresh controls.
  - MMHUBBUB/WBIF/VGAIF support registers such as `WBIF0_MISC_CTRL`, `MMHUBBUB_MEM_PWR_*`, `MMHUBBUB_CLOCK_CNTL`, `MMHUBBUB_SOFT_RESET`, and `MCIF_*OUTSTANDING_COUNTER`.
  - HDA stream indirect access macros `AZF0STREAM{0..6}_AZALIA_STREAM_{INDEX,DATA}`, with stream 7 truncated in this chunk.

- **Dependencies:** These macros are only meaningful when paired with the matching register-offset definitions and the DRM AMD display code that performs read/modify/write on MMIO registers. The `addressBlock:` comments show the hardware/IP partitioning the driver is expected to follow. Consumers will typically use these masks with bitfield helper macros rather than hardcoding literals.

- **Integration role:** This header is part of the hardware interface layer for the DCN display engine. It bridges higher-level driver code to exact ASIC register layouts, especially for:
  - interrupt enable/status routing across many display sub-blocks,
  - display writeback capture/scaling programming,
  - memory client/buffer manager setup for captured frames,
  - on-chip performance monitoring and debug/CRC instrumentation,
  - audio stream register indirection for Azalia/HDA blocks.

- **Risks:** The file is mechanically repetitive and therefore fragile to copy/paste or generation mistakes; one wrong mask/shift silently misprograms hardware. Repeated WB0/WB1 and multi-instance interrupt definitions increase the chance of using the wrong instance macro. Because this is an ABI-like hardware contract, any mismatch with the actual ASIC spec or paired offset header would produce hard-to-debug runtime faults. The chunk ends mid-definition (`AZF0STREAM7_AZALIA_`), so this view is incomplete.

- **Study notes:** Read this by `addressBlock`, not linearly. Treat each block as a register bank, and recognize that the naming convention encodes `register -> field -> bit position/mask`. The interrupt sections map event sources to destination bits; the WB/CNV/WBSCL sections describe the display writeback pipeline; the MCIF/MMHUBBUB sections describe memory-facing buffering and power/QoS; the PERFMON blocks define generic counter infrastructure reused across IP blocks.
