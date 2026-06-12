# Chunk Research: chunk_1f391f538394_0061

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 145095-147541

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped under generated `//BIF_CFG_*` register comments and `// addressBlock:` markers. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this line range.

The slice covers PCI/PCIe configuration-space field definitions for embedded functions under `BIF_CFG_DEV0`: the tail of the `EPF5_1` command register and the remainder of the visible `EPF5_1` capability surface, a complete `EPF6_1` block, and the start of the analogous `EPF7_1` block through the first mask of `LINK_STATUS2`. The line range contains 2,144 `#define` lines: 1,074 shift constants and 1,070 mask constants. The shift/mask imbalance is expected because the chunk starts and ends inside register groups.

## APIs And Macro Surface

The exported API is a flat macro namespace consumed by AMDGPU/NBIO register access code and generated bitfield helpers:

- `BIF_CFG_DEV0_EPF5_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF5_1_<REGISTER>__<FIELD>_MASK` describe field positions and raw masks for the `DEV0_EPF5_1` PCI/PCIe config block.
- `BIF_CFG_DEV0_EPF6_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF6_1_<REGISTER>__<FIELD>_MASK` provide the same style of field metadata for the `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` address block.
- `BIF_CFG_DEV0_EPF7_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF7_1_<REGISTER>__<FIELD>_MASK` begin the equivalent metadata for the `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` address block.
- `//BIF_CFG_*` comments identify the register whose fields follow; they are documentation markers only and do not emit C symbols.

The `EPF5_1` portion starts mid-`COMMAND`, then covers standard PCI identity/configuration fields, BARs, subsystem IDs, capability pointers, interrupt line/pin, vendor and power-management capabilities, PCIe capability, device/link capability-control-status groups, MSI/MSI-X fields, SATA capability/index/data fields, vendor-specific enhanced capability fields, Advanced Error Reporting fields, BAR enhanced capabilities, power-budgeting and Dynamic Power Allocation fields, ACS, PASID, and ARI enhanced capability fields.

The `EPF6_1` portion is structurally complete in this range. It begins with `VENDOR_ID`, `DEVICE_ID`, and `COMMAND`, then repeats the same broad PCI/PCIe endpoint-function surface: basic PCI config registers, PM capability/status-control, PCIe device/link capability-control-status groups including PCIe 2.0 fields, MSI/MSI-X, SATA, vendor-specific enhanced capabilities, AER status/mask/severity/logging, BAR enhanced capabilities, power budget, DPA substates, ACS, PASID, and ARI.

The `EPF7_1` portion begins with basic PCI configuration and proceeds through PM and PCIe capability groups up to `LINK_STATUS2`. Its MSI/MSI-X, SATA, AER, BAR, power budget, DPA, ACS, PASID, ARI, and later enhanced capability definitions continue after this chunk.

## Control Flow

There is no runtime control flow in this header slice. The only operational behavior is compile-time macro substitution.

The generated pattern is regular:

1. A register comment names the logical register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the raw bit masks for those fields.
4. The next register comment starts another group, or an address-block comment starts another EPF instance.

Runtime control flow is created only by external users. Typical consumers read or write an NBIO/PCIe configuration register, isolate fields with `_MASK`, shift values with `__SHIFT`, and perform read/modify/write updates through AMDGPU register helpers. These fields may be used while enabling PCI command bits, configuring BAR-like resources, reading identity/class information, handling PME/MSI/MSI-X state, programming PCIe link controls, inspecting link training/equalization status, configuring AER masks/severity, using ACS/PASID/ARI controls, or managing DPA/power-budget capabilities.

## State And Data Semantics

This chunk owns no mutable software state. It describes hardware-visible state in NBIO PCI/PCIe configuration registers.

Important state domains visible here include:

- PCI command/status and identity state: I/O, memory, bus master, SERR, interrupt-disable, capability-list, parity/error status, revision/class, header type, BIST, cache line, latency, vendor ID, device ID, and subsystem IDs.
- Resource and interrupt state: six base address registers, ROM base address, CardBus CIS pointer, capability pointer, interrupt line/pin, minimum grant, maximum latency, MSI message address/data/mask/pending fields, and MSI-X table/PBA metadata.
- Power and PM capability state: PMI capability, PME support/status, power state, data select/scale, B2/B3 support, bus-power enable, FLADJ, DBESL/DBESLD, and SATA-related capability/index/data registers.
- PCIe link/device state: device capabilities and controls, max payload/read-request size, relaxed ordering/no-snoop/phantom/extended tag controls, error reporting enables, link speed/width, ASPM-like power controls, retrain/disable/common-clock controls, negotiated link status, equalization status, DRS signaling, and PCIe 2.0 link/device fields.
- Enhanced PCIe capability state: vendor-specific capability metadata, AER uncorrectable/correctable status/mask/severity, ECRC and header-log controls, TLP prefix logs, enhanced BAR controls, power budget, DPA substate allocation, ACS source/translation/P2P controls, PASID execution/privileged-mode controls, and ARI next-function/function-group controls.

Several fields represent capability metadata or status rather than writable controls. This header does not encode access permissions, reset values, write-one-to-clear semantics, reserved-bit behavior, or sequencing requirements; those must be resolved from hardware documentation and the driver call sites.

## Dependencies

- The direct language dependency is the C preprocessor.
- These masks and shifts must be paired with the matching NBIO 7.7.0 address/offset header that defines the actual `BIF_CFG_DEV0_EPF5_1_*`, `BIF_CFG_DEV0_EPF6_1_*`, and `BIF_CFG_DEV0_EPF7_1_*` register addresses.
- Consumers generally depend on AMDGPU/NBIO/SOC15 register helpers and bitfield helper idioms such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or related generated access macros.
- Correct interpretation also depends on PCI and PCIe architectural semantics for configuration space, PM capabilities, MSI/MSI-X, PCIe capability structures, AER, ACS, PASID, ARI, DPA, and SATA capability fields.
- Neighboring chunks are structurally important because this source file is one large generated header with repeated EPF blocks; the register comments and full shift/mask pairs may be split by line-range boundaries.

## Risks And Invariants

- The chunk starts mid-register. Earlier `BIF_CFG_DEV0_EPF5_1_COMMAND` shift macros for `IO_ACCESS_EN` through `PAL_SNOOP_EN`, plus the `EPF5` address-block marker and vendor/device ID groups, are above line 145095.
- The chunk ends mid-register. Most `BIF_CFG_DEV0_EPF7_1_LINK_STATUS2` mask macros are after line 147541, and the later `EPF7_1` capabilities are outside this range.
- EPF5, EPF6, and EPF7 blocks are highly repetitive. C macros provide no type safety, so a caller can accidentally combine an `EPF5` field mask with an `EPF6` or `EPF7` register address and still compile.
- Shift and mask definitions must remain numerically paired. A wrong shift with a correct mask, or vice versa, can silently corrupt adjacent hardware fields during read/modify/write updates.
- Status, mask, severity, and control registers sit close together in the namespace, especially under AER. Confusing an error status field with a mask or severity field can lose diagnostics or change reporting policy.
- Link training, equalization, DRS, power management, and DPA fields are sequencing-sensitive in hardware even though this header only exposes bit positions. External code must preserve required ordering and reserved bits.
- Capability-list `CAP_ID`, `NEXT_PTR`, and enhanced capability header fields describe layout metadata. Treating them as ordinary mutable controls would be risky unless the hardware explicitly allows it.
- Because these are generated constants, manual edits are high risk: naming convention, EPF instance number, field suffix, and numeric mask/shift values are all part of the ABI-like macro contract used by token-pasting consumers.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `BIF_CFG_DEV0_EPF5_1_COMMAND`, including earlier shift fields, and the `EPF5` vendor/device ID definitions appear before line 145095.
- Next chunk: the remaining `BIF_CFG_DEV0_EPF7_1_LINK_STATUS2` masks, `EPF7_1` MSI/MSI-X groups, and later SATA, vendor-specific, AER, BAR, power, DPA, ACS, PASID, and ARI capability definitions continue after line 147541.
- The matching NBIO 7.7.0 register address header is outside this chunk, so this report cannot map these fields to offsets or access spaces by itself.
- Runtime users are outside the slice. Actual flows for PCI command programming, MSI/MSI-X setup, link control, AER handling, ACS/PASID/ARI enablement, and power/DPA behavior must be traced in AMDGPU NBIO/PCIe code.
- Hardware access modes, reset values, reserved-bit rules, and write-one-to-clear behavior are not represented in this generated mask header and remain external to the chunk.
