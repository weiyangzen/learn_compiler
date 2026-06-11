## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

**Purpose:** Partial view of a generated-style AMDGPU DRM ASIC register field header for DPCS 3.1.4. It defines C preprocessor `__SHIFT` and `_MASK` constants for bitfields in `DPCSSYS_CR2_RAWLANE*` registers, mostly 16-bit lane control/status registers.

**Important symbols/configuration:** The visible chunk covers `RAWLANE0`, `RAWLANE1`, `RAWLANE2`, and the start of `RAWLANE3`. Major register groups include PCS/PMA TX/RX override paths, FSM control/status, IRQ status/clear/mask registers, TX/RX control registers, lane tuning, MPLL state, ATE overrides, RX equalization, RX adaptation, and calibration flags. Examples include `*_PCS_XF_TX_OVRD_IN__PSTATE_MASK`, `*_IRQ_CTL_IRQ_MASK__RX_REQ_IRQ_MSK_MASK`, `*_FSM_STATUS_MON__STATE_MASK`, and `*_PMA_XF_TX_OVRD_OUT__TX_REQ_OVRD_EN_MASK`.

**Dependencies:** This chunk has no includes, functions, structs, or runtime logic. Its only dependency surface is the C preprocessor and downstream code that combines these masks/shifts with register addresses from other headers or register access helpers.

**Integration role:** These macros form the hardware register bitfield contract used by AMD display/PHY programming code to construct read-modify-write values. The repeated lane prefixes allow common logic to address per-lane DPCS controls while preserving lane-specific register symbol names.

**Risks:** The constants encode hardware ABI details; incorrect masks, shifts, or lane selection can corrupt reserved bits or program the wrong PHY lane. Many fields pair a value bitfield with an enable bit, so setting only one side can leave overrides inactive or force unintended behavior. Reserved masks are visible throughout and should be preserved during writes. The chunk starts and ends mid-file, so some surrounding definitions are unavailable.

**Study notes:** Read macro names right-to-left: register prefix, field name, then `__SHIFT` or `_MASK`. Most visible registers are 16-bit (`0xFFFFL`-bounded), with lane-local repeated layouts across `RAWLANE1` and `RAWLANE2`. For tooling or audits, verify every mask width matches its shift range and compare replicated lane blocks for unintended drift.
