## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.7.0. It defines C preprocessor constants for register field shifts and masks, used by driver code to compose, extract, and test hardware register values without hard-coded bit positions.

Important symbol groups visible here:

- Device/function power and reset control:
  - `BIF_DEV*_PF*_DSTATE_VALUE__...` defines D-state target, reset-needed, and acknowledgement fields.
  - `DEV*_PF*_FLR_RST_CTRL__...` defines PF function-level-reset controls, including config/private reset enables, sticky behavior, grace mode, timeout, and dummy response status fields.
  - `DEV*_PF*_D3HOTD0_RST_CTRL__...` defines D3hot-to-D0 reset control fields.
- BIF port D-state status:
  - `BIF_PORT{0,1,2}_DSTATE_VALUE__...` exposes target and acknowledged D-state fields.
- RAS handling for `nbio_nbif0_bif_ras_bif_ras_regblk`:
  - `BIFL_RAS_CENTRAL_CNTL` and `BIFL_RAS_CENTRAL_STATUS` control and report central BIF RAS error, interrupt, link-disable, and egress-stall events.
  - `BIFL_RAS_LEAF{0,1,2}_CTRL` and `STATUS` define poison, parity, recoverable-error, generated-event, propagation, debug, and RAS interrupt bits.
  - `BIFL_IOHUB_RAS_IH_CNTL` and `BIFL_RAS_VWR_FROM_IOHUB` expose interrupt enable/trigger bits.
- SION decoder/control fields:
  - `SION_CL{0,1,2}_*` registers are mostly full-width `0xFFFFFFFFL` 32-bit halves of 64-bit burst target, time slot, and credit allocation values.
  - `SION_CNTL_REG0` defines many clock-gating soft override bits.
  - `SION_CNTL_REG1` defines livelock watchdog threshold and clock-gating off hysteresis.
- PCI/PCIe config space fields for `BIF_CFG_DEV0_EPF0_0_*`:
  - Standard config registers: vendor/device ID, command/status, revision/class, BARs, subsystem IDs, ROM base, interrupt line/pin.
  - PCIe capabilities: PM, PCIe device/link caps and controls, MSI/MSI-X, AER, VC, serial number, BAR extended caps, power budget, DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, equalization, and margining.
  - Per-lane definitions appear for lanes 0-15 in equalization and margining blocks, with repetitive field layouts.

Dependencies are purely preprocessor-level: this header provides constants and does not include functions, structs, or direct register access helpers in the visible chunk. It is meant to be included by AMDGPU NBIO/PCIe/RAS code that already knows the register addresses and read/write mechanisms. The constants pair with conventional bitfield operations such as `(value & MASK) >> SHIFT` or `(field << SHIFT) & MASK`.

Integration role: this file is an ABI-adjacent hardware interface map. It encodes hardware-visible register layouts for AMD GPU NBIO blocks, so correctness matters for power management, FLR, PCIe configuration, RAS reporting, SR-IOV virtualization, address translation services, MSI/MSI-X setup, link training/equalization, and advanced PCIe features.

Risks and maintenance notes:

- These macros must match the hardware register specification exactly; a wrong mask or shift can silently corrupt unrelated bits.
- Many names are mechanically repetitive across devices, PFs, lanes, and capability instances, so copy/paste or generator errors are plausible.
- Several masks use 16-bit, 32-bit, and full-width `L` literals; consumers should use unsigned-width-safe operations to avoid sign/extension surprises on unusual build targets.
- Field names ending in `_MASK_MASK`, such as AER mask fields, are intentional-looking but awkward: the register field itself is named `*_MASK`, and the macro suffix adds another `_MASK`.
- This chunk starts and ends mid-file, so include guards, address definitions, and surrounding generated context are not visible. Study should cross-reference the matching register-address header before using these field masks.
