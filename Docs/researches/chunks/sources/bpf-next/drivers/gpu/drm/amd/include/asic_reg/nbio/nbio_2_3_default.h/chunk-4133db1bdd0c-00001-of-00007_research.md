## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

**Purpose:** Partial generated AMDGPU register-default header for NBIO 2.3. It defines reset/default values for NBIO, BIF, RCC, GDC, SYSHUB, PCIe config-space, RAS, reset, power, doorbell, mailbox, GPU IOV, and related SMN/MMIO-facing register symbols. The file is guarded by `_nbio_2_3_DEFAULT_HEADER` and contains only preprocessor constants, no functions or data objects.

**Important symbols/configuration:**
- Naming is mostly `mm*_DEFAULT`, `cfg*_DEFAULT`, and `smn*_DEFAULT`.
- `mm` groups cover MMIO-style register defaults such as `mmBIF_*`, `mmRCC_*`, `mmPCIE_*`, `mmGFX_MMIOREG_CAM_*`.
- `cfg` groups describe PCI configuration defaults for devices/functions, including:
  - `cfgBIF_CFG_DEV0_EPF0_0_*` with AMD vendor `0x1002`, device `0x7310`.
  - `cfgBIF_CFG_DEV0_EPF1_0_*` with device `0xab38`.
  - `cfgBIF_CFG_DEV0_EPF2_0_*` with class/prog-if values suggesting a visible PCI function: base class `0x0c`, subclass `0x03`, prog interface `0x30`.
  - `cfgBIF_CFG_DEV0_EPF3_0_*` with base class `0x0c`, subclass `0x80`.
- `smn` groups mirror many `mm`/`cfg` defaults for SMN access paths, plus additional blocks for SYSHUB, SION, BIF misc, reset, RAS, and RCC strap internals.
- Notable defaults include PCIe capability chains, MSI/MSI-X capability defaults, link capability/status, AER masks/severity, ACS/ATS/PASID/SRIOV/LTR/ARI capability headers, lane equalization defaults, 16GT/20GT/25GT equalization defaults, and PCIe margining lane defaults.
- Several reset/power-related defaults are nonzero, e.g. `smnHARD_RST_CTRL_DEFAULT 0xb0000055`, `smnDEV0_PF0_FLR_RST_CTRL_DEFAULT 0x8206a0a9`, `smnBIF_D3HOTD0_INTR_MASK_DEFAULT 0x000000ff`.
- GPU virtualization-related symbols appear in GPUIOV vendor-specific headers and per-VF framebuffer defaults, mostly zeroed, with offsets such as `0x0012000c`.

**Dependencies:** This chunk has no includes besides its own include guard. It depends implicitly on consumers including the matching NBIO 2.3 register offset/shift/mask headers, but those are not visible here. The constants are raw 32-bit hex literals intended for preprocessor use.

**Integration role:** In the AMD DRM driver, headers like this usually serve as ASIC-specific register metadata: code can compare, initialize, document, or generate tables using default reset values for a hardware block. This file is ABI/binary-tooling-relevant because many constants encode PCI configuration space, device IDs, capability layout, reset behavior, interrupt masks, and virtualization-visible defaults.

**Risks:**
- These are generated hardware constants; manual edits are high risk because a wrong default can misdocument PCIe capabilities, reset sequencing, interrupt behavior, or virtualization state.
- Many symbols differ only by prefix/path, such as `mmBIF_CFG_DEV0_EPF0_0_*`, `smnBIF_CFG_DEV0_EPF0_*`, and `cfgBIF_CFG_DEV0_EPF0_0_*`; accidental substitution could target the wrong access domain.
- Several duplicate-looking names exist across blocks, for example DPA substate defaults and lane equalization arrays. Consumers must choose the correct block-specific symbol.
- The provided chunk ends mid-definition at `smnBIF_CFG_DEV0_EPF0_PCIE_ACS_CNTL_DEFAULT`, so the visible file is incomplete and later defaults/closing guard are unavailable.

**Study notes:**
- Treat comments beginning `// addressBlock:` as the main structure. They partition defaults by hardware decode block.
- Separate `mm`, `cfg`, and `smn` prefixes before comparing names; similar logical registers may be exposed through multiple address spaces.
- PCI config defaults are especially useful for understanding enumerated device/function identity, capability chains, MSI behavior, PCIe link properties, AER policy, PASID/ATS/SRIOV exposure, and class codes.
- Reset, RAS, and power-management defaults are concentrated in `*_rst_*`, `*_ras_*`, `BACO`, `D3HOTD0`, `FLR`, `MGCG`, and `DS_CTRL` symbols.
- Most zero defaults are still meaningful: they document disabled or unprogrammed hardware state rather than absent code behavior.
