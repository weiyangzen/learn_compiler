## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `_SHIFT` and `_MASK` macros for PCIe/BIF configuration registers under `BIF_CFG_DEV2`, covering root-complex/function blocks and endpoint functions `EPF0_0` and the beginning of `EPF1_0`.

Important visible symbol families:

- `BIF_CFG_DEV2_RC0_*`: lane equalization at 16GT, PCIe margining capability/status/control/status per lane, and readiness timing reporting (`RTR_DATA1`, `RTR_DATA2`).
- `BIF_CFG_DEV2_EPF0_0_*`: full PCI/PCIe endpoint configuration-space field definitions for vendor/device IDs, command/status, revision/class, BARs, power management, PCIe capability, MSI/MSI-X, SATA capability, vendor-specific enhanced capability, VC resources, AER, resizable BAR-style controls, power budget, DPA, ACS, PASID, LTR, ARI, data link feature, 16GT PHY, margining, and readiness timing.
- `BIF_CFG_DEV2_EPF1_0_*`: starts a parallel endpoint-function register map with the same PCI/PCIe base capability layout; the chunk ends while defining `DEVICE_CNTL2`.

The macro pattern is regular: each register comment names a hardware register, and each field has a `__SHIFT` bit offset plus a mask literal. Examples include `*_COMMAND__BUS_MASTER_EN_MASK`, `*_LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK`, `*_PCIE_UNCORR_ERR_STATUS__ECRC_ERR_STATUS_MASK`, and per-lane fields such as `*_LANE_15_MARGINING_LANE_STATUS__LANE_15_MARGIN_PAYLOAD_STATUS_MASK`.

Dependencies are implicit C preprocessor use only. This file likely pairs with address/offset headers and AMDGPU register access helpers elsewhere, but this chunk itself contains no includes, functions, types, or executable logic. Consumers use these constants to compose, extract, and test MMIO/config-space bitfields.

Integration role: this is ABI/hardware-interface source. The values encode the NBIO 7.11.0 register contract used by low-level AMD GPU driver code. Correctness matters because these masks govern PCIe link training, error reporting, interrupt capability, power management, BAR sizing, PASID/ACS isolation features, and margining controls.

Risks and notes:

- The file is highly repetitive and likely generated; hand edits are error-prone.
- Several adjacent fields differ only by function or lane number, so copy/paste drift is the main maintenance risk.
- Masks use `L` suffixes and include 32-bit full masks such as `0xFFFFFFFFL`; consumers should use compatible unsigned-width handling when combining values.
- The chunk begins mid-definition and ends mid-line, so no conclusions should be drawn about file guards, includes, or the completeness of `EPF1_0_DEVICE_CNTL2`.
- Study this alongside the matching register address header and register access macros to understand how `*_SHIFT`/`*_MASK` names are applied in actual reads and writes.
