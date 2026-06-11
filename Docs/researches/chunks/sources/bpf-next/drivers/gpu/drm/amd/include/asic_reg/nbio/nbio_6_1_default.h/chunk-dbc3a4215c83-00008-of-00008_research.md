## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register-default header. It contains only preprocessor constants mapping register/default-value names to 32-bit hex literals, ending the file with `#endif`. The visible region is dominated by Synopsys/DWC PCIe PHY default values, NBIF virtual-function defaults, and Syshub indirect register defaults.

Important symbol families:

- `smnDWC_E12MP_PHY_X4_NS_X4_3_*_DEFAULT`: defaults for a DWC E12MP PHY x4 instance, including raw lane PCS/PMA/FSM/AON/IRQ/TX/RX control, supervisor PLL/RTUNE blocks, lane-wide analog/digital controls, and large `RAWCMNX_DIG_MEM_CMN*` memory table defaults.
- `smnKPFIFO3_*_DEFAULT`: defaults for KPFIFO3 lane FIFO and PCS/PMA soft reset controls.
- `smnKPNP_SNPS3_*_DEFAULT`: defaults for KPNP/Synopsys PHY metadata, PMA control, lane reset, and register reset control.
- `mmBIF_BX_DEV0_EPF0_VF{0..15}_*_DEFAULT`: repeated per-virtual-function NBIF/BIF defaults for MM index/data registers, BME/atomic status, doorbell aperture control, HDP coherency flush, GPU HDP flush request/done, transaction pending, mailbox buffers/control/interrupt, and VMHV mailbox.
- `ixSYSHUB_MMREG_IND_*_DEFAULT`: Syshub indirect defaults for dynamic/static clock controls, QoS, client controls, MGCG, scratch, NIC400 function modifiers, and transaction/idle-related registers.

Dependencies are purely textual C preprocessor usage. There are no includes, types, functions, structs, or executable logic in this chunk. Consumers must pair these `_DEFAULT` macros with corresponding address, mask, and shift headers elsewhere; this file alone provides reset/default literal values, not register locations or bitfield semantics.

Integration role: the header is part of AMD DRM ASIC register metadata. It likely supports low-level bring-up, reset-state comparison, register initialization tables, diagnostics, or generated register access code where NBIO 6.1 hardware defaults need stable symbolic names.

Risks and study notes:

- The chunk begins mid-token (`_X4_3_RAWLANE1...`), so the first visible line may be a truncated macro from the previous chunk.
- Many values are repeated across lanes and VFs; manual edits are high-risk because a single copy/paste mismatch can silently alter hardware programming assumptions.
- `RAWCMNX_DIG_MEM_CMN*` entries look like dense firmware/microcode-style tables encoded as register defaults; they should be treated as opaque hardware data unless matched against authoritative register specs.
- Per-VF register groups are structurally identical for VF0 through VF15, with `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` consistently `0x00000100` and most mailbox/HDP/status defaults zero.
- Nonzero defaults worth noticing include PHY PLL/timing/power/adaptation values, lane reset defaults such as `KPNP_LANE_SOFT_RESET_DEFAULT 0x000000ff`, Syshub QoS/client defaults like `0x0000001e` and `0x20200000`, and clock-gating defaults such as `ixSYSHUB_MMREG_IND_SYSHUB_CG_CNTL_DEFAULT 0x00082000`.
- Because these are ABI/binary-tooling-relevant hardware constants, generated ordering, naming, and literal formatting are part of the practical interface for downstream register tooling and should remain stable.
