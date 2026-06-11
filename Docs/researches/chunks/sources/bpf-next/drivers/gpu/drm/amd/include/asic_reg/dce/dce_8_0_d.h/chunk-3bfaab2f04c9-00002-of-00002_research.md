## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h`

This chunk is a register-definition header for the DCE 8.0 AMD display engine. It contains only preprocessor constants: `mm*` names for MMIO register offsets and `ix*` names for indexed/debug subregister selectors. The visible portion is dominated by replicated per-instance register maps for display/output pipelines.

Important symbols and layout:
- Digital audio/infoframe/output blocks: `mmAFMT_*`, `mmHDMI_*`, `mmDIG*_AFMT_*`, `mmDIG*_TMDS_*`, `mmDIG*_LVDS_*`, `mmDIG*_DIG_BE_*`. These cover HDMI/AFMT audio packets, AVI/MPEG/generic infoframes, TMDS control, lane enable, and backend enable/control.
- Hotplug and DDC/I2C: `mmDC_HPD*_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`, `mmDISP_INTERRUPT_STATUS*`. These define the register surface for connector detection, EDID/DDC transport, and display interrupt status.
- DisplayPort transport/AUX: `mmDP*_DP_*`, `mmDP_AUX*_AUX_*`, `ixDP_AUX*_DEBUG_*`. These include link config, MSA, training, CRC, secondary packet/audio timing, fast training, MSE, AUX PHY/state, and AUX debug selectors.
- Microcontroller/compression/output helpers: `mmDMCU_*`, `mmFBC_*`, `mmDVO_*`, `mmDOUT_*`.
- Pipe processing blocks: `mmFMT*`, `mmLB*`, `mmSCL*`, `mmBLND*`, `mmDPG_*`, `mmMVP_*`, `mmSI_*`, `mmSISCL_*`. These map formatter, line buffer, scaler, blender, pipe arbitration, MVP, and surface/image-scaler controls.
- Legacy/VGA/Azalia/audio: `mmGEN*`, `mmDAC_*`, `mmVGA_*`, `mmAZALIA_*`, `ixAZALIA_*`. These expose VGA indexed registers plus HD-audio/Azalia controller, codec, stream, endpoint, and sink/descriptor control registers.
- DMA/tooling: `mmXDMA_*` provides XDMA control/debug offsets.

Dependencies and integration role:
- This header is a data source for driver code that does register reads/writes; it does not implement behavior itself.
- The naming shows strong dependency on companion code that selects the right engine/pipe/link instance and on separate bitfield/mask definitions for individual register fields.
- Aliased names encode both generic and per-instance access paths. Example pattern: `mmDP_LINK_CNTL` and `mmDP0_DP_LINK_CNTL` share the same base offset, while `mmDP1_DP_LINK_CNTL` and later instances advance to other address regions.

Risks and gotchas:
- Many names are synonyms for the same numeric offset. Using the generic alias where a per-instance alias is expected can hide which hardware block is being programmed.
- Instance spacing is block-specific, not globally uniform. Code must not derive addresses by naive arithmetic unless the block explicitly follows a stable stride.
- `mm*` and `ix*` are different access models: direct MMIO versus indexed/debug selector values. Mixing them would program the wrong interface.
- This is a raw address map with no field semantics, locking rules, or sequencing constraints. Safe use depends on external documentation or companion mask headers.
- Some legacy/VGA/Azalia definitions reuse small numeric offsets because they belong to different register windows/interfaces, so address equality alone does not imply the same hardware register.

Study notes:
- Read this file by subsystem, not linearly: AFMT/HDMI/TMDS, HPD/DDC, DP/AUX, pipe blocks, then Azalia/VGA.
- Use naming prefixes to infer hardware scope: `DIGx`, `DPx`, `LBx`, `SCLx`, `BLNDx`, `DMIF_PGx`, `AZF0STREAMx`, `AZF0ENDPOINTx`.
- When tracing driver code, first identify the accessor type and hardware instance, then map it back to the corresponding macro family here.
