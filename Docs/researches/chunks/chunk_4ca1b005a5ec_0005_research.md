# Chunk Research: chunk_4ca1b005a5ec_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 9825-12321

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header for AMDGPU. It contains C preprocessor constants for PCIe/NBIO BIF configuration-space bitfields under `BIF_CFG_DEV0_EPF*` endpoint-function blocks.

The range is data-only macro content. It has no functions, structs, enums, inline helpers, or executable statements. The visible content starts inside the `BIF_CFG_DEV0_EPF3_LINK_CNTL` register definition, continues through the rest of EPF3's PCIe capability and extended-capability field definitions, covers a complete large EPF4 block, and ends inside the `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` register definition.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `BIF_CFG_DEV0_EPF4_DEVICE_CNTL__BUS_MASTER_EN__SHIFT` and `BIF_CFG_DEV0_EPF4_DEVICE_CNTL__BUS_MASTER_EN_MASK`.
- `__SHIFT` macros give the starting bit position of a field. `MASK` macros give the field mask in the register value, usually with an `L` suffix.
- This chunk contains 2,123 visible `#define` lines: 1,063 `__SHIFT` macros and 1,126 `_MASK` matches by text scan. The counts are not expected to pair exactly inside this slice because the requested range starts and ends mid-register.
- EPF3 coverage begins with remaining `LINK_CNTL` masks, then defines `LINK_STATUS`, PCIe capability 2 registers, MSI/MSI-X registers, vendor-specific extended capability, advanced error reporting, BAR extended capability, power budget, DPA, ACS, PASID, ARI, TPH requester capability, and TPH steering table entries 0-63.
- EPF4 coverage is the largest portion. It includes conventional PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, subsystem IDs, ROM, interrupt metadata), vendor and power-management capabilities, PCIe capability registers, MSI/MSI-X, vendor-specific extended capability, AER, BAR extended capability, power budget, DPA, ACS, PASID, ARI, TPH requester capability, and TPH steering table entries 0-63.
- EPF5 coverage starts at the address block marker `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` and includes the conventional PCI config header plus vendor capability, adapter ID, PM capability list, PM capability, and the beginning of PM status/control.

Major register families visible in this range include:

- PCI command/status and identity fields: vendor/device IDs, revision/class code, header/BIST, BAR1-BAR6, subsystem adapter IDs, ROM base, capability pointers, interrupt line/pin, min grant, and max latency.
- PCI power management: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL` fields such as `POWER_STATE`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, and `PMI_DATA`.
- PCIe device/link capability and control: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: MSI address/data/mask/pending fields and MSI-X message control, table, and PBA fields.
- PCIe AER: uncorrectable error status/mask/severity fields, correctable error status/mask fields, advanced error capability/control, header logs, and TLP prefix logs.
- Optional PCIe extended capabilities: vendor-specific, BAR, power budget, dynamic power allocation, access control services, PASID, ARI, and TPH requester/ST table fields.

## Control Flow

There is no runtime control flow in this chunk. It is a declarative bitfield map consumed by driver code at compile time.

The typical consuming flow is:

1. AMDGPU NBIO or PCIe code includes `nbio_7_2_0_sh_mask.h` alongside matching offset/base headers.
2. Register access helpers read or update a hardware/config-space register using an offset macro from another generated header.
3. The code extracts fields with `(value & FIELD_MASK) >> FIELD__SHIFT`, or constructs writes by shifting values into place and masking them.
4. Higher-level driver paths use those extracted or programmed fields to configure PCIe link behavior, power-management state, interrupt delivery, error reporting, and optional PCIe capabilities for a particular endpoint function.

This chunk therefore affects control flow indirectly: an incorrect field position or mask can make later branch decisions and register updates operate on the wrong PCIe/NBIO field.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants describe hardware/configuration state exposed by NBIO BIF configuration-space registers for EPF3, EPF4, and the start of EPF5.
- Consumers may use these fields to observe or change PCI command enablement, bus mastering, interrupt disablement, power state, PME state, PCIe link speed/width/training status, completion timeout behavior, atomic operation controls, LTR/OBFF settings, MSI/MSI-X programming, AER status/masks/severity, ACS/PASID/ARI enablement, DPA power allocation, and TPH steering entries.
- Status fields such as `DL_ACTIVE`, link bandwidth status, MSI pending bits, AER error status, PME status, and DPA status represent hardware-updated state. Control fields such as `BUS_MASTER_EN`, `MEM_ACCESS_EN`, `CPL_TIMEOUT_DIS`, `LTR_EN`, MSI enablement, AER masks, ACS controls, PASID enablement, and TPH requester control can be written by consumers.
- The repeated EPF3/EPF4/EPF5 naming is part of the API. It lets token-pasting or table-based driver code select the same conceptual register layout for different endpoint functions.

## Dependencies

- This header depends on C preprocessor semantics only; the macros are plain numeric constants.
- Correct use depends on matching NBIO 7.2.0 register offset/address definitions from sibling generated headers. This file supplies bit positions and masks, not register addresses.
- Consumers must know the register width and access path. Many fields are 16-bit PCI config-space style values, while AER, BAR, DPA, and other extended-capability fields are commonly 32-bit masks.
- The field names follow PCI/PCIe capability terminology, so semantic interpretation depends on the PCI and PCI Express specifications as implemented by this AMD NBIO generation.
- The EPF blocks are generated copies with function-specific prefixes. Cross-checking against neighboring EPF definitions is useful for detecting copy/generation drift, but identical shape across functions is not proof that every numeric field should always match.

## Risks And Invariants

- The key invariant is exact hardware contract fidelity. Changing any shift or mask can silently corrupt reads or writes to PCIe configuration fields.
- Shift/mask pairs must describe the same field width and position. Chunk-local validation must account for boundaries because this slice starts after the `BIF_CFG_DEV0_EPF3_LINK_CNTL` shifts and stops before all `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` masks are visible.
- Several fields are multi-bit ranges, such as link widths/speeds, timeout values, PME support, OBFF, DPA substate counts, ACS vectors, TPH table locations/sizes, and error pointer fields. Treating them as booleans would lose information.
- Some status/error bits may be write-one-to-clear or hardware-updated in consuming code. The macros do not encode access type, side effects, reset values, or volatility.
- Repeated EPF3 and EPF4 blocks invite mechanical edits, but endpoint-function prefixes are semantically significant. Accidentally mixing an EPF3 mask with an EPF4/EPF5 register can compile while targeting the wrong function's config block.
- Literal widths vary between 8-bit, 16-bit, and 32-bit style masks. Consumers must avoid truncating 32-bit masks such as AER status fields, MSI masks, BAR fields, and capability headers.
- The generated naming convention with double underscores before field names is part of the compile-time API. Renaming or normalizing macro spelling would break token-pasting users.

## Unresolved Cross-Chunk References

- Lines before 9825 contain the opening part of `BIF_CFG_DEV0_EPF3_LINK_CNTL`, including its register comment and field shifts for the two masks visible at the start of this chunk.
- Lines before 9825 also contain earlier EPF3 conventional PCI config, PM, and first-generation PCIe capability fields that this chunk continues from.
- Lines after 12321 contain the remaining `BIF_CFG_DEV0_EPF5_PMI_STATUS_CNTL` masks, the rest of EPF5's PCIe/MSI/AER/extended capability definitions, and later file content.
- The matching offset/address header for NBIO 7.2.0 is outside this chunk, so absolute register locations cannot be resolved here.
- Driver source files that include and apply these masks are outside this range; this chunk alone cannot prove which fields are actively used by Linux AMDGPU paths versus generated but unused.
- Access-type metadata, reset values, and authoritative generation inputs are not visible in this header slice.
