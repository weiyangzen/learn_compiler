# Chunk Research: chunk_cd26a1e196c6_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 10478-12735

## Scope

This chunk is a generated-style AMDGPU NBIO 2.3 register-offset header segment. It contains only C preprocessor `#define` constants mapping PCIe/NBIO configuration-space register names to absolute register addresses. There are no functions, types, inline helpers, branches, loops, or runtime data structures in this range.

The chunk contains 2,190 visible `#define` entries. It starts in the middle of the `cfgBIF_CFG_DEV0_SWDS1_*` register list, then defines complete or partial address blocks for device 0 endpoint functions `EPF0` through `EPF3`, followed by SR-IOV virtual-function configuration blocks `EPF0_VF0` through the beginning of `EPF0_VF12`.

## APIs and Exposed Constants

The public API is the macro namespace exported by this header. Consumers include AMDGPU register-access code that needs exact NBIO/BIF PCI configuration register addresses.

The first visible group is the tail of the `cfgBIF_CFG_DEV0_SWDS1_*` block at addresses around `0xfffe10100082` through `0xfffe10100486`. It covers:

- PCIe capability 2 registers such as `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_*2`.
- MSI register offsets including `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, and data aliases where `MSI_MSG_DATA` shares the high-address slot and `MSI_MSG_DATA_64` follows it.
- SSID, vendor-specific, VC, device-serial-number, advanced-error-reporting, secondary PCIe, ACS, data-link-feature, 16GT PHY, equalization, and margining capability offsets.
- Per-lane PCIe equalization and margining control/status offsets for lanes 0-15.

The chunk then defines physical endpoint-function blocks:

- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, base `0xfffe10200000`, through `cfgBIF_CFG_DEV0_EPF0_1_*`.
- `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, base `0xfffe10201000`, through `cfgBIF_CFG_DEV0_EPF1_1_*`.
- `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, base `0xfffe10202000`, through `cfgBIF_CFG_DEV0_EPF2_1_*`.
- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base `0xfffe10203000`, through `cfgBIF_CFG_DEV0_EPF3_1_*`.

`EPF0` and `EPF1` expose broad PCIe endpoint configuration coverage: standard PCI config header registers, BARs, ROM BAR, capability pointers, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific enhanced capability, virtual-channel capability, device serial number, AER, BAR enhanced capability, power budget, DPA, secondary PCIe, lane equalization, ACS, ATS, page request, PASID, multicast, LTR, SR-IOV, TPH requester, DLF, 16GT PHY/equalization, margining, VF resizable BARs, and GPU IOV vendor-specific mailbox/context/framebuffer/scheduler registers.

`EPF2` and `EPF3` are smaller endpoint-function blocks. They include standard config header, PM/PCIe/MSI/MSI-X, SATA-specific capability and IDP registers, vendor-specific capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and TPH requester entries. They also define `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63`.

The final major group is SR-IOV virtual-function config-space definitions for `EPF0_VF0` through `EPF0_VF11`, plus the first part of `EPF0_VF12`. Each complete VF block uses a 0x1000 stride:

- `VF0` base `0xfffe10300000`
- `VF1` base `0xfffe10301000`
- `VF2` base `0xfffe10302000`
- `VF3` base `0xfffe10303000`
- `VF4` base `0xfffe10304000`
- `VF5` base `0xfffe10305000`
- `VF6` base `0xfffe10306000`
- `VF7` base `0xfffe10307000`
- `VF8` base `0xfffe10308000`
- `VF9` base `0xfffe10309000`
- `VF10` base `0xfffe1030a000`
- `VF11` base `0xfffe1030b000`
- `VF12` base `0xfffe1030c000`, visible only through `DEVICE_STATUS` at line 12735.

The complete VF blocks define standard PCI config header fields, PCIe capability fields, MSI/MSI-X offsets, vendor-specific enhanced capability offsets, AER status/mask/severity/header/TLP-prefix logs, ATS capability/control, and ARI capability/control. The VF blocks are intentionally narrower than the PF blocks and omit PF-only capability families such as SR-IOV control and GPU IOV per-VF framebuffer allocation registers.

## Control Flow

There is no executable control flow in this chunk. The only semantics are preprocessor symbol replacement: each macro name expands to a numeric hardware register address.

There are no conditional compilation directives in the visible range. Address-block comments group the macros for humans and generated-code tooling, but they do not affect compilation.

## State and Data Model

This chunk models hardware configuration state as immutable compile-time address constants. The software state is not stored here; downstream code reads or writes the hardware registers represented by these addresses.

The address layout is regular:

- `SWDS1` visible addresses sit under the `0xfffe10100000` region.
- Physical endpoint functions `EPF0` through `EPF3` sit under `0xfffe10200000`, with each function separated by `0x1000`.
- `EPF0` virtual functions sit under `0xfffe10300000`, with each VF also separated by `0x1000`.
- Register offsets within each PF/VF block generally mirror PCI configuration-space offsets, such as `0x00` for vendor ID, `0x04` for command/status, `0x10` and later for BARs, `0x64` and later for PCIe capability entries, `0xa0` and later for MSI, and `0x150` and later for AER.

Some names intentionally alias the same address to represent PCI capability layout variants. Examples visible in PF and VF blocks include `MSI_MSG_ADDR_HI` sharing an address with `MSI_MSG_DATA`, and `MSI_MASK_64` sharing an address with `MSI_PENDING`. Consumers must select the alias that matches the configured MSI mode and access width.

## Dependencies

This file depends on the AMDGPU generated register-header naming scheme and on matching NBIO 2.3 hardware documentation. It supplies register offsets only; field masks and shifts are expected from companion `_sh_mask.h` headers or nearby generated files.

Runtime consumers are expected to pair these constants with AMDGPU register access helpers and with hardware discovery code that decides which endpoint function or virtual function exists on the ASIC. The chunk itself does not validate function presence, VF count, supported capabilities, access size, or privilege level.

The `cfgBIF_CFG_DEV0_*` prefixes tie these constants to device 0 NBIO/BIF configuration-space decoding. Reusing the same offset suffixes for a different device, NBIO instance, or ASIC generation requires cross-checking against the corresponding generated header.

## Risks

The main risk is silent hardware misconfiguration if a caller uses a constant from the wrong function, VF, capability family, or ASIC version. These are untyped raw macros, so the compiler cannot distinguish `EPF0`, `EPF1`, `EPF0_VF0`, or `SWDS1` addresses.

The PF blocks expose sensitive virtualization and PCIe control areas, including SR-IOV, PASID, ATS, ARI, ACS, MSI/MSI-X, BAR sizing, GPU IOV mailbox/context/framebuffer allocation, and scheduler-related vendor-specific registers. Incorrect writes can affect interrupt delivery, DMA translation, function isolation, framebuffer partitioning, PCIe link behavior, or error reporting.

The duplicated alias addresses around MSI layout are normal for PCI config space but risky for generic tooling that assumes one macro name per address. Any automated documentation, validation, or register dump decoder should preserve aliases rather than treating them as duplicate-definition mistakes.

The visible VF sequence and GPU IOV `VF*_FB` definitions imply a larger virtualization model than this chunk fully shows. Callers must not infer the total VF count solely from the lines visible here because `EPF0` contains `VF0_FB` through `VF30_FB`, while the visible VF config blocks only reach the start of `VF12`.

## Unresolved Cross-Chunk References

The chunk starts mid-block at line 10478 with `cfgBIF_CFG_DEV0_SWDS1_DEVICE_STATUS2`; the `SWDS1` address-block comment, base address, and earlier standard PCI/PCIe config offsets are outside this range.

The `EPF0_VF12` block begins at line 12703 but is cut off at line 12735 after `cfgBIF_CFG_DEV0_EPF0_VF12_1_DEVICE_STATUS`. Its remaining link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI offsets are expected in the following chunk.

Earlier and later chunks are needed to determine whether additional `EPF0_VF*` blocks exist beyond `VF12`, and whether the visible `EPF0` GPU IOV framebuffer entries through `VF30_FB` correspond to all supported virtual functions on this ASIC.

No direct users of these macros are visible in this header slice. Driver source files that program NBIO PCIe config space, SR-IOV, GPU IOV, interrupt setup, link management, error reporting, or ATS/PASID/ARI configuration must be inspected separately to establish runtime behavior.
