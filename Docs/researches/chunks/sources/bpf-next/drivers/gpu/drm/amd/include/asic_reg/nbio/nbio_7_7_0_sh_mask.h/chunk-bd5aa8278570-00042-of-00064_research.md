## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.7.0 register field header: it defines `__SHIFT` and `__MASK` constants for PCIe/NBIO configuration, status, capability, error reporting, equalization, margining, CCIX/ESM, and physical/link-layer control registers. It contains no executable code, types, includes, or inline helpers in the visible range.

Important symbol families visible:

- `BIFPLR5_0_*`: PCIe root/slot/device/link capability and control/status fields, MSI fields, subsystem ID fields, VSEC/VC/AER/DPC/ACS/L1 PM/ESM/DLF/CCIX/32GT capability fields.
- `BIFPLR5_0_PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_*`, `PCIE_ROOT_ERR_*`: AER status, masks, severity, header/prefix logging, and root error reporting.
- `BIFPLR5_0_PCIE_LANE_[0-15]_EQUALIZATION_CNTL`: per-lane PCIe equalization fields.
- `BIFPLR5_0_LANE_[0-15]_EQUALIZATION_CNTL_16GT`: 16 GT/s lane preset fields.
- `BIFPLR5_0_ESM_LANE_[0-15]_EQUALIZATION_CNTL_20GT` and `_25GT`: CCIX/ESM lane preset controls.
- `BIFPLR5_0_LANE_[0-15]_MARGINING_LANE_{CNTL,STATUS}`: per-lane PCIe margining command/status fields.
- `BIFP0_1_PCIEP_*` and `BIFP0_1_PCIE_*`: start of another address block, `nbio_pcie1_bifp0_pciedir_p`, with port control, requester ID, lane status, RX/error controls, credit allocation, and physical error injection fields.

Dependencies are implicit: consumers need the matching register-address header and common AMDGPU bitfield read/modify/write helpers. This file provides field positions and masks only; it does not define register offsets, accessors, register locking, endian handling, or hardware sequencing.

Integration role: AMDGPU NBIO/PCIe code can combine these macros with register read/write helpers to extract fields, set capability bits, configure PCIe link features, inspect AER/DPC/ACS state, program lane equalization/margining, and control low-level port/RX behavior for this ASIC generation. The naming convention encodes register, field, and whether the macro is a shift or mask, which is important for automated use by generated register-access code.

Risks and cautions:

- Many fields are hardware control or error-injection bits; accidental writes can alter link training, error reporting, power management, or inject physical-layer faults.
- Mask widths vary from single-bit flags to multi-bit fields; callers must shift values before applying masks or use existing field helper macros if available.
- Several registers are reserved or full-width scratch/log fields; writes to reserved fields should be avoided unless hardware documentation explicitly requires them.
- This chunk starts in the middle of a prior definition and ends mid-register at `BIFP0_1_PCIEP_ERROR_INJECT_PHYSICAL__ERROR_INJECT_PL_BAD_PARITY_IN_SKP_MASK 0x0000`, so the visible excerpt is incomplete.

Study notes: read this as an ABI contract between the driver and NBIO hardware, not as normal application logic. The most useful way to study it is by grouping macros by capability block: PCIe standard capability fields, extended capability list headers, AER/DPC/ACS safety/error handling, link equalization by speed, margining, and vendor/CCIX/ESM extensions.
