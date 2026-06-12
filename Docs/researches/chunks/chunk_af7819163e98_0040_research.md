# Chunk Research: chunk_af7819163e98_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 94639-97059

## Scope

This chunk is a data-only slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for PCIe/NBIO register bitfields and no functions, structs, enums, inline helpers, or executable statements.

The range begins in the tail of `BIFPLR3_1_PCIE_UNCORR_ERR_MASK`, continues through the remainder of the `BIFPLR3_1` PCIe root-port capability and extended-capability field definitions, then crosses at line 96427 into `// addressBlock: nbio_pcie1_bifplr4_cfgdecp`. It ends at the first field macro of `BIFPLR4_1_SSID_CAP`, so both the opening and closing boundaries are mid-register from the perspective of this header.

## APIs And Data Defined

- The public API surface is 2,167 visible `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` macros define bit offsets within a register field. Examples include `BIFPLR3_1_PCIE_ROOT_ERR_STATUS__ADV_ERR_INT_MSG_NUM__SHIFT 0x1b` and `BIFPLR4_1_DEVICE_CAP2__FRS_SUPPORTED__SHIFT 0x1f`.
- `*_MASK` macros define the bit masks for those same fields. Examples include `BIFPLR3_1_PCIE_ADV_ERR_CAP_CNTL__FIRST_ERR_PTR_MASK 0x0000001FL` and `BIFPLR4_1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK 0x8000L`.
- The chunk defines 1,596 `BIFPLR3_1` field macros and 571 `BIFPLR4_1` field macros.
- The matching register addresses are not defined here. They live in `nbio_7_7_0_offset.h`, for example `regBIFPLR3_1_PCIE_UNCORR_ERR_SEVERITY 0x440c57` and `regBIFPLR4_1_DEVICE_CAP2 0x44101f`, both with base index `5`.

Major `BIFPLR3_1` groups visible in this chunk include:

- Advanced Error Reporting fields: uncorrectable error severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- PCIe extended capability lists and controls: secondary enhanced capability list, Link Control 3, lane error status, per-lane 8 GT/s equalization controls for lanes 0-15, ACS capability/control, multicast capability/control/address/receive/blocking/overlay registers, L1 PM substate capability/control, and DPC capability/control/status/error-source fields.
- Root Port PIO and ESM fields: PIO status/mask/severity/system-error/exception registers plus header and prefix logs; ESM headers/status/control and capability registers 1-7 with large sets of supported-speed, lane, preset, DFE, FOM, LFSR, loopback, and equalization-advertisement bits.
- Data Link Feature, 16 GT/s PHY, margining, CCIX, 20/25 GT/s ESM lane equalization, CCIX transition, and 32 GT/s link capability/control/status fields.

Major `BIFPLR4_1` groups visible in this chunk include:

- Legacy PCI configuration and bridge fields: vendor/device IDs, command/status, revision and class code, cache/latency/header/BIST, bus numbers, I/O and memory windows, prefetchable windows, capability pointer, ROM base address, interrupt line/pin, bridge control, vendor capability, adapter ID, and power-management capability/status/control.
- PCIe capability fields: PCIe capability header, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, Device Capabilities 2, Device Control 2, Link Capabilities 2, Link Control 2, Link Status 2, Slot Cap 2, Slot Control 2, and Slot Status 2.
- MSI and subsystem-ID capability fields: MSI capability list, MSI message control, message address/data fields, MSI 64-bit data variant, SSID capability list, and the first `SUBSYSTEM_VENDOR_ID` shift for `BIFPLR4_1_SSID_CAP`.

## Control Flow

There is no runtime control flow in this chunk. The control-flow impact is indirect through compile-time constants consumed by register access macros.

Typical consuming flow:

1. A C source includes `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h` header.
2. Code computes a register address with a SOC15 helper such as `SOC15_REG_OFFSET(NBIO, inst, reg...)`, using the matching `reg...` and `reg..._BASE_IDX` constants from the offset header.
3. Code reads or writes the register through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
4. Code extracts or updates fields with token-pasting helpers such as `REG_GET_FIELD(value, REGISTER, FIELD)` or `REG_SET_FIELD(value, REGISTER, FIELD, new_value)`, which depend on these exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.

Because these macros describe PCIe error reporting, link capabilities, power management, lane equalization, DPC, ACS, CCIX, and MSI fields, wrong constants can redirect later driver decisions about error handling, link training, bridge configuration, interrupt setup, and capability exposure.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe bit layout for hardware state in NBIO PCIe configuration/register space.
- Driver state affected by consumers includes PCIe AER status/severity/masks, correctable/uncorrectable error reporting, root error status, DPC state, ACS and multicast controls, L1 PM substates, ESM/equalization settings, lane margining controls/status, CCIX/transition capabilities, link status/control fields, bridge-window fields, power-management status/control, MSI message programming, and subsystem IDs.
- Several config-space registers intentionally share an address in the offset header while this header splits their field names by semantic register view. Examples visible near this chunk include `BIFPLR4_1_LINK_CNTL` and `BIFPLR4_1_LINK_STATUS` sharing `0x44101a`, `BIFPLR4_1_SLOT_CNTL` and `BIFPLR4_1_SLOT_STATUS` sharing `0x44101c`, and `BIFPLR4_1_DEVICE_CNTL2` and `BIFPLR4_1_DEVICE_STATUS2` sharing `0x441020`.
- The chunk contains many repeated lane patterns. Lanes 0-15 use repeated field shapes for 8 GT/s equalization, 16 GT/s equalization, margining control/status, and 20/25 GT/s ESM equalization. Consumers may rely on this regularity when assembling per-lane operations, even though this header only provides individual macros.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and this shift/mask header for NBIO 7.7.0 register programming.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the companion `reg...` addresses and `reg..._BASE_IDX` constants for these field macros.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` defines SOC15 register-address helpers that combine an IP block, instance, register offset, and base index.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines lower-level MMIO/PCIe read-write helpers and `REG_SET_FIELD`/`REG_GET_FIELD` style field manipulation helpers that consume the `__SHIFT` and `_MASK` macros.
- Neighbor generated NBIO headers such as `nbio_7_0_sh_mask.h` and `nbio_7_2_0_sh_mask.h` contain related field layouts, but this file is the ASIC-specific contract for NBIO 7.7.0.

## Risks And Invariants

- The core invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently extract the wrong status bit or write a neighboring control bit.
- Macro names are part of the API. Token-pasting helpers require the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling; renames or suffix changes are compile-time breaks.
- Shift/mask pairs must remain consistent. For single-bit fields, the mask should equal `1 << shift`; for multi-bit fields, the mask must cover the documented width at the documented shift.
- Boundary-local validation must account for chunk splitting. This range starts after the `BIFPLR3_1_PCIE_UNCORR_ERR_MASK` shift definitions and ends before the rest of `BIFPLR4_1_SSID_CAP`, so a local pair check would report false missing fields unless adjacent chunks are included.
- Repeated per-lane blocks are copy-paste sensitive. A lane number mismatch in a macro name, or a copied mask from a different speed-generation block, would compile but could corrupt link-training or margining behavior for only one lane.
- Shared offset aliases in the companion offset header are intentional for split PCI config words. Duplicate register addresses should not be treated as errors without checking whether the field groups represent different halves or views of the same config dword.
- Some masks use 16-bit-looking values and others use 32-bit values with an `L` suffix. Consumers should treat them as unsigned bit masks in register-width context and avoid sign-sensitive transformations.
- Since this is generated hardware definition data, manual edits should be considered high risk unless backed by the ASIC register database or a regeneration step.

## Unresolved Cross-Chunk References

- The preceding chunk contains the comment and earlier shift definitions for `BIFPLR3_1_PCIE_UNCORR_ERR_MASK`; this chunk only includes that register's later mask macros.
- The following chunk contains the rest of `BIFPLR4_1_SSID_CAP`, including `SUBSYSTEM_ID__SHIFT` and both masks, plus subsequent `BIFPLR4_1` capability groups.
- The rest of the `BIFPLR3_1` address block before line 94639 is needed to understand the full root-port configuration context leading into AER.
- Absolute register-address correctness cannot be verified from this chunk alone; it requires the matching offset header and the runtime `adev->reg_offset` base table used by SOC15 helpers.
- Actual write/read semantics, reset values, write-one-to-clear behavior, and hardware side effects are not encoded in this shift/mask slice. They require the AMD register specification, default headers where present, and consuming NBIO/PCIe driver code.
