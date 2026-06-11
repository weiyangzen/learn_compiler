## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This is a generated-style AMDGPU ASIC register default-value header for NBIO 6.1. The visible chunk contains only preprocessor constants: no functions, structs, enums, includes, or executable logic. It is guarded by `_nbio_6_1_DEFAULT_HEADER` and licensed under the MIT-style AMD permission notice.

Purpose: provide reset/default values for NBIO, NBIF/BIF, PCIe config-space, RCC, GDC, SYSHUB, SION, reset, RAS, doorbell, MSI/MSI-X, SR-IOV/GPU IOV, and related register blocks. Constants follow the pattern:

```c
#define <register_name>_DEFAULT 0x........
```

Important symbol families:
- `cfgPSWUSCFG0_*_DEFAULT`: upstream switch/PCIe config defaults, including PCIe capability, link, MSI, VC, AER, ACS, LTR, ARI, L1 PM, and ESM fields.
- `cfgBIF_CFG_DEV0_EPF{0,1}_0_*_DEFAULT`: endpoint physical function defaults for device 0, functions 0 and 1. Includes BARs, MSI/MSI-X, AER, BAR enhanced capability, DPA, ATS, PASID, PRI, TPH, SR-IOV, and GPUIOV vendor-specific fields.
- `cfgBIF_CFG_DEV0_SWDS0_*_DEFAULT` and `smnBIF_CFG_DEV0_SWDS1_*_DEFAULT`: downstream switch/device config defaults, with bridge-like fields and PCIe lane/equalization defaults.
- `cfgBIF_CFG_DEV0_EPF0_VF0..VF15_0_*_DEFAULT`: virtual-function config defaults. These are highly repetitive and include base PCI config, PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI defaults.
- `mm*` constants: MMIO-style defaults for indexed access, BIOS scratch, interrupt control, RCC, BIF, doorbells, BACO timers, VDDGFX ranges, mailbox, GDC, and MSI-X vectors.
- `smn*` constants: SMN-addressed equivalents for GDC, SYSHUB, SION, reset/RAS, shadow config, RCC endpoint/downstream, and PF-specific BIF blocks.

Dependencies are implicit: this header is meant to be paired with address and bitfield headers for NBIO 6.1. By itself it does not define register offsets or masks; it only supplies default literal values. Consumers likely include it when comparing, initializing, or documenting hardware register state, but the visible chunk does not show any caller.

Integration role: this file is ABI/binary-tooling relevant because the constants encode hardware-visible reset/config values. Many defaults describe PCIe capability layout and device behavior, such as `*_PCIE_CAP_LIST_DEFAULT`, `*_LINK_CAP_DEFAULT`, `*_MSI_MSG_CNTL_DEFAULT`, `*_PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT`, `*_PCIE_SRIOV_*_DEFAULT`, doorbell aperture defaults, and reset control defaults. Any tooling that decodes AMDGPU register dumps may rely on these names and values staying aligned with the corresponding ASIC register map.

Risks:
- The file is mechanically repetitive; copy/paste or generator errors would be hard to spot manually, especially across `EPF0`, `EPF1`, and `VF0..VF15`.
- Several symbols share similar semantic names under different prefixes (`cfg`, `mm`, `smn`), so consumers must use the matching address space/register namespace.
- Most defaults are `0x00000000`, which makes nonzero values especially significant; accidental zeroing of values like `0x00002810`, `0x00011c03`, `0x00000080`, `0x00440010`, `0x30000000`, or doorbell/VDDGFX aperture values could alter hardware interpretation.
- The provided chunk ends mid-definition at `smnRCC_DWN_DEV0_1_DN_PCIE_BUS_CNTL_DEFAULT`, so this is only a partial view of the file.

Study notes: read this alongside the matching NBIO 6.1 offset and shift/mask headers. Treat names as structured metadata: prefix identifies address access family, middle identifies hardware block/function/VF, and suffix identifies the register. Focus on nonzero defaults first, because they encode actual enabled capability bits, timer defaults, aperture ranges, reset defaults, and PCIe capability list placement.
