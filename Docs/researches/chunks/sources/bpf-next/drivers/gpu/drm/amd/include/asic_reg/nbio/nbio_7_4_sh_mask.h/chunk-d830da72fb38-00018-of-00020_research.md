## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a C preprocessor register-field mask/shift header for AMD NBIO 7.4 PCIe/BIF hardware blocks. It contains no functions or types, only `#define` constants mapping register field names to bit shifts and masks.

Purpose: provide symbolic bitfield definitions for driver code that reads, writes, or modifies AMD GPU NBIO PCIe configuration and link-control registers. The visible portion covers SR-IOV virtual function PCI config fields, PCIe capability structures, AER/error reporting, MSI/MSI-X, ATS/ARI, PCIe TX/RX datapath controls, link training, speed/width negotiation, power management, equalization, and debug/status registers.

Important symbols/configuration:
- `BIF_CFG_DEV0_EPF0_VF15_0_*`: PCI config-space-style fields for virtual function 15, including `COMMAND`, `STATUS`, class/revision IDs, BARs, MSI/MSI-X, PCIe capabilities, AER, ATS, and ARI.
- `PCIEP_*` / `PSWUSP0_PCIE_*`: per-port PCIe pipeline and upstream-port controls, including error injection, RX/TX behavior, SR-IOV mapping, NAK counters, link control, speed control, and lane/link state history.
- `PCIE_LC_*`: link controller masks for training, width/speed changes, ASPM/L1 substates, equalization at 8GT/16GT, retimer detection, SRIS, and state tracing.
- `PCIE_*`: broader PCIe directory registers for control, config overrides, tracking, bandwidth/performance counters, CI/SDP controls, physical layer status, last TLP capture, and I2C register access.
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the right-shift amount; `REGISTER__FIELD_MASK` gives the already-positioned bit mask.

Dependencies: this chunk has no direct includes or code dependencies visible. It is intended to be consumed by C driver code alongside matching address/register-offset headers. The constants depend on AMD hardware register layout correctness.

Integration role: driver code can use these masks with register access helpers to extract or update specific hardware fields without hard-coded bit positions. This header is ABI/binary-tooling relevant because wrong masks or shifts would program hardware registers incorrectly.

Risks:
- The file is generated-style and very large; manual edits are high risk.
- Mask/shift mismatches would silently corrupt PCIe configuration, link training, interrupt, power-management, or error-reporting behavior.
- Some names are easy to misuse because status, mask, and severity registers share nearly identical field names, e.g. `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, and `PCIE_UNCORR_ERR_SEVERITY`.
- Several registers expose error-injection and override controls; using these in production paths without strict gating could destabilize PCIe links.
- The chunk begins mid-token (`TEPPING_MASK`), so this is not a complete-file view.

Study notes:
- Treat this as hardware schema, not executable logic.
- Pair each mask with its matching shift from the same register/field prefix.
- Group symbols by address block comments: `nbio_pcie0_pswusp0_pciedir_p` and `nbio_pcie0_pciedir` are visible in this chunk.
- For debugging PCIe issues, the most relevant visible areas are AER fields, `PCIE_LC_STATE*`, `PCIE_LINK_MANAGEMENT_*`, NAK counters, last-TLP logs, and link speed/width controls.
