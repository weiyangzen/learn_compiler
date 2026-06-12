# Chunk Research: chunk_7ee3aa12361a_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 63542-66005

## Scope

This chunk is a generated NBIO 7.2.0 shift/mask header slice. It contains C preprocessor constants for PCI/PCIe configuration-space fields under device 1 endpoint functions, not executable code.

The range starts inside the `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` register block, after that block's `//` heading, and continues through the rest of the visible `BIF_CFG_DEV1_EPF0_0` capability/extended-capability field definitions. At line 65455 it crosses into `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, then defines the beginning of the `BIF_CFG_DEV1_EPF1_0` function's standard PCI config and early PCIe capability masks. The range ends inside `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`; its `NEXT_PTR_MASK` definition and following AER fields are outside this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants with names shaped like `BIF_CFG_DEV1_EPF0_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV1_EPF0_0_<REGISTER>__<FIELD>_MASK`, plus the same pattern for `BIF_CFG_DEV1_EPF1_0`.
- The chunk contains 2,125 visible `#define` lines across 337 register-name groups.
- Each `*_SHIFT` macro gives the bit position for a field in a 16-bit or 32-bit PCI config register image. Each `*_MASK` macro gives the already-positioned bit mask, usually with an `L` suffix.
- These macros are field definitions only. Register offsets and base-index selectors live in the matching `nbio_7_2_0_offset.h` file under names like `regBIF_CFG_DEV1_EPF0_0_PCIE_TPH_REQR_CAP` and `regBIF_CFG_DEV1_EPF1_0_DEVICE_CAP2`.

Major `BIF_CFG_DEV1_EPF0_0` groups visible here include:

- Standard PCI config fields after BAR3: BAR4-BAR6, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability headers.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, plus USB-style `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and the PCIe capability 2 registers.
- MSI/MSI-X fields: capability headers, message control, 32-bit and 64-bit address/data/mask/pending aliases, MSI-X table and PBA descriptors.
- PCIe extended capabilities: vendor-specific capability, VC resources, AER status/mask/severity/correctable-error/capability/header-log/TLP-prefix-log fields, resizable BAR controls, power budget, dynamic power allocation, secondary PCIe, ACS, PASID, LTR, ARI, TPH requester, data-link feature, PHY 16GT, and margining.
- Repeated lane-oriented field groups: PCIe lane equalization controls for lanes 0-15, 16GT equalization controls for lanes 0-15, and margining control/status pairs for lanes 0-15.
- The `PCIE_TPH_ST_TABLE_0` through `_63` entries use the same lower/upper 8-bit entry field pattern; paired table entries share offsets in the matching offset header.

Major `BIF_CFG_DEV1_EPF1_0` groups visible here include:

- Standard PCI config fields from `VENDOR_ID` through BARs, subsystem IDs, interrupt line/pin, and capability list pointers.
- PM, PCIe, device/link capability/control/status, MSI, MSI-X, and vendor-specific extended capability fields.
- The beginning of `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, ending after `CAP_VER_MASK` and before `NEXT_PTR_MASK`.

## Control Flow

There is no direct runtime control flow in this chunk. The definitions are compile-time constants consumed by NBIO and PCIe register access code.

The usual consuming flow is:

1. A source file includes `nbio_7_2_0_offset.h` for `reg...` offsets and `nbio_7_2_0_sh_mask.h` for field masks/shifts.
2. Code reads a register through helpers such as `RREG32_SOC15`, `RREG32_PCIE`, or `RREG32_PCIE_PORT`, or computes an address with `SOC15_REG_OFFSET`.
3. Code uses helper macros such as `REG_SET_FIELD` or bitwise mask operations to update a named field using the `__SHIFT`/`_MASK` pair.
4. Code writes the updated register through `WREG32_SOC15`, `WREG32_PCIE`, or `WREG32_PCIE_PORT`.

This chunk therefore affects control flow indirectly: an incorrect mask or shift can cause a later branch, feature enable, interrupt setup, link-management action, or PCIe error-handling decision to observe or program the wrong hardware bit.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state fields in PCI config space for NBIO device 1 endpoint functions 0 and 1.
- Consumer writes may affect PCI command/status bits, BAR decode fields, power-management state, PME signaling, PCIe payload/read-request sizing, relaxed ordering, no-snoop, FLR initiation, link control, link retraining, ASPM/clock power management, link bandwidth notification, MSI/MSI-X enable/mask/table state, AER masks/severity, ACS/PASID/LTR/ARI/TPH controls, 16GT link state, and lane margining controls.
- Consumer reads may expose device/link status, pending transactions, error status bits, AER logs, MSI/MSI-X pending state, equalization state, parity mismatch status, and margining lane status.
- Many apparent register-name aliases are intentional PCI config layout overlays. For example, command/status share one offset in the offset header, device control/status share one offset, MSI address/data/mask variants can overlap depending on 32-bit vs 64-bit capability layout, and some DPA or lane table fields pack several logical entries into one dword.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header and the matching offset header for NBIO 7.2 register programming.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the companion `regBIF_CFG_DEV1_EPF0_0_*` and `regBIF_CFG_DEV1_EPF1_0_*` offsets and `*_BASE_IDX` values. The visible offset block places these config registers under base index `5`; `BIF_CFG_DEV1_EPF1_0` starts at base address comment `0x10149000`.
- AMDGPU register helpers and macros outside this chunk provide the actual access mechanics: `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and related field extraction/update helpers.
- The field meanings are tied to PCI/PCIe capability layouts: PM capability, PCI Express capability, MSI/MSI-X, AER, VC, ACS, PASID, LTR, ARI, TPH, data-link feature, 16GT PHY, and lane margining.
- Neighbor chunks in this same generated header define preceding `BIF_CFG_DEV1_EPF0_0` fields and following `BIF_CFG_DEV1_EPF1_0` extended capability/error-reporting fields.

## Risks And Invariants

- The primary invariant is exact agreement between mask, shift, field name, register name, and the matching offset macro. A wrong numeric mask or shift can compile cleanly while programming the wrong PCIe config bit.
- Token-pasting and `REG_SET_FIELD`-style consumers depend on exact macro spelling. Renaming fields or changing suffix order is an API break even if values remain unchanged.
- Shift/mask pairs must stay consistent. For a field named `X`, `X__SHIFT` and `X_MASK` must describe the same bit range.
- Width matters. Some registers are 8-bit or 16-bit PCI config fields represented in 32-bit access words; masks such as `0xFFL`, `0xFFFFL`, and high-word masks must not be widened or narrowed casually.
- Shared offsets in the companion offset header are expected for packed PCI config registers and capability aliases. Duplicate offset or repeated field-pattern checks must account for these intentional overlays.
- Repeated lane and table macros are highly regular but instance-sensitive. Copy/paste or generation errors in a lane number, prefix, or mask can affect only one physical lane and may be hard to diagnose from generic link failures.
- The line range is not a standalone semantic unit: it begins after the heading for `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` and ends before the last mask for `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`.
- This is generated ASIC register-map data. Manual edits should be treated as high risk unless checked against the authoritative register database or generator output.

## Unresolved Cross-Chunk References

- The definitions immediately before line 63542 include the heading for `BIF_CFG_DEV1_EPF0_0_BASE_ADDR_3` and earlier `BIF_CFG_DEV1_EPF0_0` standard config fields such as vendor/device ID, command/status, class code, BAR1, and BAR2.
- The definitions immediately after line 66005 include `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST__NEXT_PTR_MASK` and the rest of EPF1 AER status/mask/severity/correctable-error/log fields.
- The matching offsets, base addresses, and base indexes are in `nbio_7_2_0_offset.h`; this chunk alone cannot resolve absolute MMIO/PCIe config addresses.
- Direct use sites for most specific `BIF_CFG_DEV1_EPF0_0_*` and `BIF_CFG_DEV1_EPF1_0_*` macros are not visible in this chunk. Some may be unused, generated for completeness, or consumed indirectly through common register-field macros.
- Hardware reset values, access permissions, side effects on read/write-one-to-clear fields, and generation provenance are not encoded in this mask header and must be obtained from the ASIC register specification or generator inputs.
