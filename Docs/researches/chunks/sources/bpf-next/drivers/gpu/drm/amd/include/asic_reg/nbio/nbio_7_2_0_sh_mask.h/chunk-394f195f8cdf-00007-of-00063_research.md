## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.2.0 register bitfield mask/shift header. It defines C preprocessor constants for PCI/PCIe bridge/root-port configuration space under the `BIFPLR0_*` prefix: each register field generally has a `__SHIFT` and `__MASK` macro used to extract, set, or test packed hardware register bits.

Important visible symbol groups include standard PCI config fields (`BIFPLR0_STATUS`, revision/class/header/BIST, bridge bus numbers, I/O and memory base/limit, interrupt line/pin), PCI power management (`BIFPLR0_PMI_*`), PCIe capability/control/status (`BIFPLR0_PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `SLOT_*`, `ROOT_*`), MSI and SSID capability fields, and extended capabilities for VC, serial number, AER, ACS, multicast, L1 PM sub-states, DPC, ESM, data link feature, 16GT PHY, lane equalization, margining, and CCIX/ESM controls.

There are no functions, structs, includes, or runtime logic in the visible chunk. Its dependency surface is the C preprocessor and whichever AMD DRM/NBIO code includes it to perform register access. The constants are ABI/binary-tooling relevant because they encode hardware register layouts; callers must combine these masks with matching register address definitions from another header, not visible here.

Integration role: this file is a low-level hardware definition layer for AMD GPU driver code. Higher-level NBIO/PCIe initialization, error handling, link training, power management, or diagnostics can use these macros to read/write specific fields without hard-coding bit positions.

Risks and caveats:
- The chunk starts mid-definition (`2B_EN_MASK 0x0200L`) and ends mid-macro (`BIFPLR0_ESM_LANE_12_EQUALIZATION_CNTL_20GT`), so boundary lines are incomplete.
- These constants must exactly match silicon documentation; a one-bit error can silently misconfigure PCIe link, power, error-reporting, ACS, DPC, or MSI behavior.
- Some names intentionally repeat words, e.g. `BIFPLR0_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because the register field itself is named `*_MASK`.
- Many fields use `0xFFFFFFFFL` or high-bit masks such as `0x80000000L`; consumers should use unsigned-width-safe operations when shifting or composing values.
- Reserved fields are exposed as full masks in several places; writing reserved bits is usually unsafe unless the hardware programming guide explicitly allows it.

Study notes: read this as a register map, not application code. The recurring pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; extraction is typically `(value & FIELD_MASK) >> FIELD_SHIFT`, and updates require preserving unrelated bits. The most behaviorally sensitive areas in this chunk are PCIe AER/DPC error reporting, link equalization and speed control, L1 PM substates, ACS isolation, and ESM/CCIX data-rate controls.
