## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

**Purpose:** Partial AMDGPU register-offset header for NBIO 7.2.0. This chunk is entirely preprocessor constants mapping symbolic NBIO/BIF/PCIe configuration register names to numeric offsets plus matching `_BASE_IDX` values, mostly `5`.

**Important symbols/configuration:**
- BIF/NBIO control and telemetry registers around `0xe829`-`0xe8d2`: PASID, SDP, ATHUB activity, performance counters, power break, atomic/PASID error logs, OBFF, virtual wire, clock/power controls, timeout detection, and pool credit allocation.
- Reset block `nbio_nbif0_bif_rst_bif_rst_regblk`, base `0x10100000`: hard/soft reset controls, FLR reset controls for `DEV0`-`DEV2` / `PF0`-`PF7`, D-state values, interrupt status/mask registers.
- RAS block `nbio_nbif0_bif_ras_bif_ras_regblk`: central/leaf RAS control/status and IOHUB RAS integration registers.
- SION decoder block: repeated client lane/class scheduling and pool-credit registers, plus `regSION_CNTL_REG0/1`.
- PCIe config decode blocks for `DEV0_EPF0`, `EPF1`, `EPF2`, and start of `EPF3`, with standard config-space-like fields: vendor/device ID, command/status, BARs, MSI/MSI-X, PCIe capabilities, AER, ACS, ATS, PASID, ARI, SR-IOV, TPH, 16GT PHY, margining, resizable BARs, and AMD GPUIOV vendor-specific registers.

**Dependencies:** No includes, functions, structs, or conditional compilation are visible in this chunk. Consumers depend on these macro names as constants for register access; bitfield masks/shifts are not present here.

**Integration role:** This header is part of the AMD DRM ASIC register map. It provides the symbolic offset layer used by driver code to address NBIO, reset, RAS, PCIe configuration, virtualization, and error-reporting registers without hardcoding numeric offsets.

**Risks:**
- Many symbolic names intentionally share the same numeric offset because they represent fields within the same DWORD, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, MSI data variants, and control/status pairs. Callers need the corresponding mask/shift definitions elsewhere.
- Register groups are highly repetitive across EPFs with offset strides such as `0x10000`, `0x10400`, `0x10800`, `0x10c00`; copy/paste or generation errors would be hard to spot manually.
- All visible `_BASE_IDX` values are `5`; using the right base index is as important as the offset for correct register access.
- This is hardware-facing source: incorrect writes to reset, FLR, D-state, RAS, PASID, SR-IOV, or GPUIOV registers could affect device stability or virtualization isolation.

**Study notes:** Treat this file as generated register metadata, not behavioral logic. When reading driver code using these symbols, pair each `reg...` offset with its mask/shift header and the register access macro in use. Pay special attention to shared-offset field aliases and to address-block comments, since the same numeric-looking register pattern can belong to different PCIe endpoint function windows.
