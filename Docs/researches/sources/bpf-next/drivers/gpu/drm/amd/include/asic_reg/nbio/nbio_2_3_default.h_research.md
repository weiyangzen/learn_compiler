# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h/chunk-4133db1bdd0c-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h/chunk-4133db1bdd0c-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h/chunk-4133db1bdd0c-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h/chunk-4133db1bdd0c-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h/chunk-4133db1bdd0c-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h/chunk-4133db1bdd0c-00006-of-00007_research.md` |
| 7 | 1572864-1628028 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h/chunk-4133db1bdd0c-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4133db1bdd0c-00001-of-00007`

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

### Chunk 2: `chunk-4133db1bdd0c-00002-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMDGPU NBIO/NBIF register default header. It contains only preprocessor constants, each mapping a PCIe configuration-space register-like symbol to its hardware reset/default value for NBIO 2.3 device/function blocks and virtual functions.

Important symbol families visible here:

- `smnBIF_CFG_DEV0_EPF0_*_DEFAULT`: tail of EPF0 defaults, mostly PCIe enhanced capability defaults for ATS, Page Request, PASID, multicast, LTR, ARI, SR-IOV, TPH, Data Link Feature, 16GT PHY, PCIe margining, VF resizable BAR, and AMD GPU-IOV vendor-specific state.
- `smnBIF_CFG_DEV0_EPF1_*_DEFAULT`: EPF1 physical-function defaults. Notable identity/config values include vendor `0x1002`, device `0xab38`, adapter ID `0xab381002`, capability pointer `0x48`, interrupt pin `0x02`, PCIe capability `0x12`, and many PCIe/AER/SR-IOV/GPU-IOV defaults.
- `smnBIF_CFG_DEV0_EPF2_*_DEFAULT`: EPF2 defaults with vendor `0x1002`, device `0x7316`, class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x03`, `PROG_INTERFACE=0x30`, interrupt pin `0x03`, MSI control `0x86`, plus USB/SATA-named and PCIe capability registers.
- `smnBIF_CFG_DEV0_EPF3_*_DEFAULT`: EPF3 defaults with vendor `0x1002`, device `0x7314`, class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x80`, interrupt pin `0x04`, MSI control `0x82`.
- `smnBIF_CFG_DEV0_EPF0_VF0` through partial `VF23`: repeated virtual-function defaults. Most identity fields default to `0x00000000`, while `ADAPTER_ID_DEFAULT` is repeatedly `0x73101002`, capability pointer is `0x48`, PCIe cap list is `0xa000`, PCIe cap is `0x02`, MSI control is `0x82`, and AER/ATS/ARI defaults are mostly zero.

Dependencies are purely textual C preprocessor dependencies. This header likely integrates by being included from AMDGPU ASIC register code that needs symbolic reset values matching corresponding address/mask headers. There are no functions, types, includes, or compile-time logic in the visible chunk.

Integration role: these macros provide ABI-adjacent hardware constants for driver initialization, register programming, diagnostics, or generated register tables. The naming encodes hardware block (`NBIO/NBIF`), device/function (`DEV0_EPF*`), optional virtual function (`VF*`), register name, and `_DEFAULT` value.

Risks:

- Values are hardware-contract data; changing one macro can silently alter PCIe capability exposure, SR-IOV behavior, interrupt setup, BAR sizing, or error-reporting defaults.
- Repeated VF blocks are highly mechanical; copy/paste or generator drift could affect one VF while leaving neighbors unchanged.
- The chunk starts and ends mid-file, so header guards, provenance comments, adjacent EPF0 definitions, and the remainder of `VF23` are not visible.
- Many defaults are zero but not semantically equivalent; zero may mean disabled, unsupported, cleared status, or reserved depending on the register.

Study notes: read this alongside the matching `nbio_2_3_offset.h`/`*_sh_mask.h` style files if available, because this file gives default values but not register addresses or bit meanings. Pay special attention to nonzero constants such as capability-list links (`0x2c000000`, `0x41010025`, `0x4c010027`), class/device IDs, MSI controls, BAR controls, AER masks/severity, lane equalization values, margining lane controls, and GPU-IOV offsets.

### Chunk 3: `chunk-4133db1bdd0c-00003-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

Partial generated-style C header containing preprocessor constants for AMD NBIO 2.3 register reset/default values. This chunk is data-only: no functions, types, includes, conditionals, or executable logic are visible. The symbols are `#define` macros ending in `_DEFAULT`, intended to supply literal 32-bit register defaults to other AMDGPU/NBIO code.

Important visible groups:

- `smnBIF_CFG_DEV0_EPF0_VF24_*` through `smnBIF_CFG_DEV0_EPF0_VF30_*`: repeated PCI configuration-space defaults for virtual functions. Most fields default to `0x00000000`, with notable repeated values such as `ADAPTER_ID_DEFAULT 0x73101002`, `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, AER list `0x20020000`, and ATS enhanced capability list `0x2c000000`.
- `smnPCIEMSIX_VECT0_*` through `smnPCIEMSIX_VECT255_*`: MSI-X table defaults for 256 vectors, with each vector exposing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`, all defaulting to zero in this chunk.
- `smnPCIEMSIX_PBA_0_DEFAULT` through `_PBA_7_DEFAULT`: MSI-X pending bit array defaults, all zero.
- `smnPCIEP_*`, `smnPCIE_TX_*`, `smnPCIE_RX_*`, `smnPCIE_LC_*`, `smnPSWUSP0_*`: PCIe port/link-control defaults. These include nonzero link-training, flow-control, replay, reset, clock/power, and lane-control values such as `smnPCIEP_PORT_CNTL_DEFAULT 0x06000009`, `smnPCIE_LC_TRAINING_CNTL_DEFAULT 0x94009880`, `smnPCIE_LC_LINK_WIDTH_CNTL_DEFAULT 0xda800006`, and `smnPCIE_LC_CNTL9_DEFAULT 0xf0ffec00`.
- `cfgBIF_CFG_DEV0_SWDS0_*`: downstream switch/bridge PCI config defaults. Visible values identify AMD vendor ID `0x00001002`, bridge class/subclass defaults `BASE_CLASS 0x6`, `SUB_CLASS 0x4`, PCIe capability defaults, AER masks/severity, lane equalization defaults, ACS/DLF/16GT/margining enhanced capability lists, and per-lane margining/equalization defaults.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through visible start of `VF10_0`: another namespace for VF configuration defaults, structurally matching the earlier `smnBIF_CFG_DEV0_EPF0_VF*` blocks.

Dependencies are entirely preprocessor-level. The visible chunk does not depend on C library headers or kernel APIs, but consumers must know the corresponding register addresses and field meanings from companion ASIC register headers or generated metadata.

Integration role: this header is a hardware register-default catalog for AMDGPU/NBIO code. It likely supports register programming, reset validation, debug dumps, or generated register tables where code needs the documented default value for PCIe, SR-IOV VF config, MSI/MSI-X, AER, ATS, and link-control registers.

Risks and study notes:

- The file is highly repetitive and likely generated; manual edits are risky because a single wrong literal or VF index can silently change hardware behavior.
- There are two visible naming prefixes, `smn` and `cfg`, for similar VF config concepts. Consumers must use the namespace that matches their register-access path.
- Many zero defaults are meaningful hardware defaults, not absence of data.
- Chunk boundaries matter: this starts mid-`VF23` data and ends mid-`VF10_0`, so full VF coverage and header guards cannot be verified from this excerpt.
- ABI/binary-tooling relevance is high because these constants encode PCIe-visible configuration defaults and interrupt-table state used by low-level driver/hardware interactions.

### Chunk 4: `chunk-4133db1bdd0c-00004-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register-default header. It defines C preprocessor constants for default reset/configuration values of PCIe/BIF/NBIO register blocks, mostly for SR-IOV virtual functions. There is no executable logic in the visible range, only `#define` symbols and `// addressBlock:` comments grouping them by hardware register block.

Important visible symbol families:

- `cfgBIF_CFG_DEV0_EPF0_VF10_0_*_DEFAULT` through `cfgBIF_CFG_DEV0_EPF0_VF30_0_*_DEFAULT`: PCI configuration-space defaults for VFs 10-30.
- `mmBIF_BX_DEV0_EPF0_VF0_*_DEFAULT` through at least `VF23`: memory-mapped BIF defaults for per-VF blocks.
- `mmRCC_DEV0_EPF0_VF*_RCC_*_DEFAULT`: RCC-related per-VF defaults.
- `mmRCC_DEV0_EPF0_VF*_GFXMSIX_*_DEFAULT`: per-VF GFX MSI-X vector defaults.

Recurring PCIe defaults include `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, vendor-specific enhanced cap list `0x11000000`, AER enhanced cap list `0x20020000`, and ATS enhanced cap list `0x2c000000`. Most other PCI config fields default to zero. `ADAPTER_ID_DEFAULT` is consistently `0x73101002` for the visible VF config blocks.

The BIF/RCC per-VF blocks expose operational defaults for indirect MMIO access, doorbell apertures, HDP coherency flush controls, transaction-pending status, mailbox buffers/control/interrupts, and MSI-X vectors. Notable nonzero defaults are `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT 0x00000100` and each `GFXMSIX_VECT{0..3}_CONTROL_DEFAULT 0x00000001`; most address/data/status/mailbox fields are zero.

Dependencies are purely textual/preprocessor-level: consumers include this header to obtain named hardware reset values. The chunk itself includes no headers and declares no types, functions, enums, or data objects. Its integration role is ABI/hardware-description support for AMDGPU NBIO register programming, validation, or initialization code elsewhere in the driver tree.

Risks and maintenance notes:

- The file is highly repetitive and likely generated from hardware register metadata; manual edits risk introducing one-off VF inconsistencies.
- Macro names encode hardware topology (`DEV0_EPF0_VF*`, `BIF`, `RCC`, `SYSPFVFDEC`, `BIFPFVFDEC1`, `BIFDEC2`), so renames are ABI-like within the driver source even though they are preprocessor symbols.
- The visible chunk starts mid-definition and ends mid-line at `#define mmBIF_BX_DEV...`, so completeness cannot be assessed from this excerpt.
- Many VFs share identical defaults; downstream code should avoid assuming semantic differences among VFs unless defined in unavailable portions or other register headers.
- Values such as PCIe capability lists, MSI/MSI-X defaults, ATS/AER capability pointers, and doorbell aperture control are hardware-sensitive; incorrect constants could affect SR-IOV enumeration, interrupt setup, or VF isolation behavior.

### Chunk 5: `chunk-4133db1bdd0c-00005-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register-default header. It contains only preprocessor constants mapping NBIO/BIF/RCC/PCIe configuration register names to reset/default values. The visible region covers SR-IOV virtual-function blocks, PCIe switch/upstream configuration, PF config access windows, and endpoint function PCI config defaults.

Important symbol patterns:

- `mmBIF_BX_DEV0_EPF0_VF<n>_*_DEFAULT` and `mmRCC_DEV0_EPF0_VF<n>_*_DEFAULT`: memory-mapped defaults for virtual functions, visible here for VF23 through VF30, continuing from a truncated prior VF23 line.
- `cfgBIF_BX_DEV0_EPF0_VF<n>_*_DEFAULT` and `cfgRCC_DEV0_EPF0_VF<n>_*_DEFAULT`: config-space equivalents for VF0 through VF30.
- Per-VF register groups repeat the same blocks:
  - `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`
  - `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_IOV_FUNC_IDENTIFIER`
  - `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`
  - `DOORBELL_SELFRING_GPA_APER_*`, with `*_CNTL_DEFAULT` consistently `0x00000100`
  - HDP coherency flush controls and GPU flush request/done flags
  - mailbox transmit/receive DWORDs and control/interrupt fields
  - MSI-X vector address/data/control defaults, with vector control defaults consistently `0x00000001`
- `cfgPSWUSCFG0_1_*_DEFAULT`: PCIe upstream/switch config defaults, including standard PCI config fields, PCIe capability lists, MSI, VC, AER, ACS, LTR, ARI, L1 PM, DLF, 16GT PHY, lane equalization, margining, and CCIX/ESM-related defaults.
- `cfgBIF_CFG_DEV0_SWDS1_*_DEFAULT`: PCI bridge/switch downstream config defaults. Notable visible values include AMD vendor ID `0x00001002`, base class `0x06`, subclass `0x04`, PCIe cap `0x62`, MSI control `0x80`, and many PCIe extended capability defaults.
- `cfgBIF_CFG_DEV0_EPF0_1_*_DEFAULT`: endpoint function 0 config defaults. Notable visible values include vendor ID `0x1002`, device ID `0x7310`, adapter ID `0x73101002`, header `0x80`, cap pointer `0x48`, interrupt pin `0x01`, MSI control `0x84`, SR-IOV/PASID/ATS/Page Request capability defaults, and GPUIOV vendor-specific shadow/mailbox/framebuffer scheduling defaults.
- `cfgBIF_CFG_DEV0_EPF1_1_*_DEFAULT`: endpoint function 1 config defaults begin near the end. Visible values include vendor ID `0x1002`, device ID `0xab38`, adapter ID `0xab381002`, interrupt pin `0x02`, and similar PCIe capability layout to EPF0.

Dependencies are implicit: this header depends on C preprocessing only and is meant to be included by AMDGPU/NBIO register programming code alongside companion address, mask, and shift headers. No functions, structs, includes, or runtime logic are visible in this chunk.

Integration role: these constants provide canonical reset/default values for ASIC register definitions. Driver code or register-dump tooling can use them to initialize, compare, restore, or document NBIO/PCIe config state for AMD GPU hardware, especially SR-IOV VF/PF and PCIe capability behavior.

Risks:

- The file is highly repetitive and likely generated; manual edits risk silent register mismatches across VF instances.
- Many defaults are `0x00000000`, so the nonzero values are semantically important and easy to miss: MSI-X vector control `0x1`, doorbell aperture control `0x100`, PCIe capability/list values, device IDs, adapter IDs, link capability/status defaults, SR-IOV page size defaults, and GPUIOV offsets.
- The chunk starts and ends mid-file, so header guards, includes, earlier PF/VF definitions, and the remainder of EPF1 are not visible.
- Register names encode addressing hierarchy; renaming or de-duplicating mechanically could break consumers expecting exact generated macro names.

Study notes: treat this as hardware ABI data rather than ordinary source logic. The useful reading strategy is to compare repeating VF blocks for anomalies, then isolate nonzero defaults in PCIe capability regions. The `mm*` versus `cfg*` prefix split appears important: visible `mm*` entries are MMIO-style defaults, while `cfg*` entries describe PCI/config-space defaults.

### Chunk 6: `chunk-4133db1bdd0c-00006-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMD NBIO/PCIe register-default header. It contains only preprocessor constants, mostly `#define ..._DEFAULT 0x...`, for default PCI configuration-space values across NBIO BIF configuration address blocks. The visible content is declarative data, not executable logic.

Important symbol groups:

- `cfgBIF_CFG_DEV0_EPF1_1_*_DEFAULT`: tail end of EPF1 defaults, including PCIe ACS/ATS/PASID/MC/LTR/ARI/SRIOV/TPH, 16GT PHY, link equalization, margining, VF resizable BAR, and GPU IOV vendor-specific registers.
- `cfgBIF_CFG_DEV0_EPF2_1_*_DEFAULT`: defaults for `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`; visible PCI identity is AMD vendor `0x1002`, device `0x7316`, adapter ID `0x73161002`, base class `0x0c`, subclass `0x03`, programming interface `0x30`, interrupt pin `0x03`.
- `cfgBIF_CFG_DEV0_EPF3_1_*_DEFAULT`: defaults for `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`; visible PCI identity is AMD vendor `0x1002`, device `0x7314`, adapter ID `0x73141002`, base class `0x0c`, subclass `0x80`, interrupt pin `0x04`.
- `cfgBIF_CFG_DEV0_EPF0_VF0_1_*_DEFAULT` through visible `VF27`: repeated virtual-function config-space defaults. Most identity/class fields are zeroed, while `ADAPTER_ID_DEFAULT` remains `0x73101002`, `CAP_PTR_DEFAULT` is `0x48`, PCIe capability list defaults are present, and MSI capability defaults use `MSI_MSG_CNTL_DEFAULT 0x82`.

The constants model PCI/PCIe capability layout and reset/default state: standard config header fields, BARs, PM capability, PCIe device/link capability and control registers, MSI/MSI-X fields, AER registers, ATS/ARI/PASID/ACS, TPH requester tables, DPA/power budget, 16GT equalization, lane margining, SR-IOV, and GPU IOV vendor-specific mailbox/scheduling/framebuffer fields.

Dependencies are implicit: consumers must include this header alongside matching NBIO register offset/shift/mask headers for the same ASIC generation. This file itself has no includes or type dependencies in the visible chunk; it relies entirely on C preprocessor substitution.

Integration role: these macros likely feed AMDGPU register initialization, reset-state comparison, emulation/shadow config-space setup, or generated register tables. The address-block comments are important anchors because the same register names repeat across EPFs and VFs with only the function/VF index changing.

Risks:

- The chunk begins mid-token (`AULT 0x00007f00`) and ends mid-define, so this view is incomplete.
- Values are hardware ABI-like constants; changing them can affect PCI enumeration, capability exposure, SR-IOV behavior, interrupt setup, and guest/host virtualization semantics.
- Many VF blocks are mechanically repeated; copy/paste or generator drift can produce subtle per-VF inconsistencies.
- Several capability list values encode offsets/IDs in packed hex form, so edits require PCIe spec/register-map validation rather than visual pattern matching.

Study notes: treat this file as generated register metadata. The useful reading strategy is to group by `addressBlock`, then compare identities and capability defaults across EPF2, EPF3, and the VF blocks. Pay attention to nonzero defaults such as vendor/device IDs, adapter IDs, capability pointers, MSI message control, AER masks, BAR control defaults, SR-IOV page size, lane equalization/margining values, and GPU IOV offsets.

### Chunk 7: `chunk-4133db1bdd0c-00007-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

Partial view of a generated AMD GPU NBIO register-default header. This chunk defines reset/default values for NBIO/BIF/PCIe configuration-space and internal MMIO registers, mostly as `#define ..._DEFAULT 0x...` constants. It ends the header with `#endif`.

Important visible groups:

- SR-IOV virtual function PCIe config defaults for `VF28`, `VF29`, and `VF30`, plus the tail of `VF27`.
- Repeated PCIe capability defaults include `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, AER capability list `0x20020000`, ATS enhanced capability list `0x2c000000`, and adapter ID `0x73101002`.
- Shadow/config-access registers: `cfgSHADOW_*`, `cfgSUC_*`, `cfgPCIE_INDEX/DATA`, `cfgSYSHUB_INDEX/DATA`, BIOS scratch registers, and GFX MMIO remap/CAM defaults.
- PCIe strap and RCC defaults such as `cfgRCC_BIF_STRAP*`, `cfgRCC_DEV0_PORT_STRAP*`, `cfgRCC_DEV0_EPF0_STRAP*`, and `cfgRCC_DEV0_EPF1_STRAP*`; these contain many nonzero hardware configuration constants.
- Endpoint/downstream PCIe controls: `cfgEP_PCIE_*`, `cfgDN_PCIE_*`, `cfgPCIE_*`, DPA substate power allocation defaults, error control defaults, and link-speed control defaults.
- BIF/BX block defaults: reset control, interrupt control, doorbell controls, BACO timers, address LUT entries `0..15`, HDP flush remap controls, GPUIOV config sizes, pad controls, mailbox buffers, and transition-pending registers.
- GDC/NGDC defaults: `cfgA2S_*`, `cfgNGDC_*`, doorbell range defaults, and power-gating controls.
- MSIX vector table defaults for `cfgRCC_DEV0_EPF0_GFXMSIX_VECT0..3_*`, with vector control defaulting to `0x00000001`.

Dependencies are implicit C preprocessor use only: this chunk declares constants and does not include types, functions, structs, or other headers. Its consumers are expected to include this header alongside matching register offset/field headers and use the constants when programming or validating AMD NBIO 2.3 hardware state.

Integration role: it is ABI/binary-tooling relevant because the values encode hardware-visible PCIe/MMIO reset defaults. Driver initialization, diagnostics, register dumps, or generated register tooling may rely on exact macro names and literal values matching ASIC documentation.

Risks:

- The file appears generated and highly repetitive; manual edits can easily introduce one-off mismatches across VF blocks.
- Many defaults are `0x00000000`, so meaningful nonzero values like strap defaults, adapter IDs, capability pointers, reset bits, BACO timers, LUT mappings, and MSIX mask bits require extra attention.
- Macro names are long and encode block/function/register identity; renaming would break consumers even if values stay unchanged.
- This is a partial chunk, so include guards, comments, generation metadata, and earlier register blocks are not visible.

Study notes: treat this as a register database, not algorithmic code. Compare repeated VF blocks structurally, then focus on nonzero defaults and addressBlock comments to understand which NBIO sub-block each set configures.
