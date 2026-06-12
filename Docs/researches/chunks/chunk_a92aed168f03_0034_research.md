# Chunk Research: chunk_a92aed168f03_0034

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 81382-82050

## Scope

This chunk is the tail of the generated NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for PCIe configuration-space register fields, almost entirely under the `BIF_CFG_DEV0_EPF3_1_*` prefix, followed by one `PCIE_LC_RXRECOVER_RXSTANDBY_CNTL` mask and the file's closing `#endif`.

The chunk starts mid-register: lines 81382-81414 continue `BIF_CFG_DEV0_EPF3_1_DEVICE_CAP2`, but the earliest `DEVICE_CAP2` field shifts are outside this chunk.

## APIs and Exposed Constants

There are no functions, structs, inline helpers, or callable APIs here. The public surface is a set of `#define` constants naming bit shifts and bit masks for hardware register fields.

The macros follow the generated AMD register-header convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.
- Capability-list registers use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Full-register data/log fields commonly use shift `0x0` and masks such as `0xFFFFFFFFL`, `0xFFFFL`, or `0xFFL`.

Major register groups in this chunk:

- PCIe device capabilities/control/status: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`.
- PCIe link second capability/control/status: `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI and MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific enhanced capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- Resizable BAR capability/control fields for BAR1 through BAR6 under `PCIE_BAR*`.
- Power Budgeting fields under `PCIE_PWR_BUDGET_*`.
- Dynamic Power Allocation fields under `PCIE_DPA_*`, including substate power allocation entries 0 through 7.
- Access Control Services fields under `PCIE_ACS_*`.
- PASID, ARI, and Readiness Time Reporting fields under `PCIE_PASID_*`, `PCIE_ARI_*`, and `PCIE_RTR_*`.
- Standalone `PCIE_LC_RXRECOVER_RXSTANDBY_CNTL__LC_RX_L0S_STANDBY_EN_MASK` at line 82048.

## Control Flow

This chunk has no runtime control flow. Its only compile-time control-flow element is the closing `#endif` at line 82050, which terminates an include guard or conditional opened earlier in the file.

Consumers are expected to combine these constants with register reads/writes, for example by masking a register value and shifting it by the corresponding `__SHIFT`, or by constructing values to write into hardware configuration registers. No such read/write logic is present in this chunk.

## State Modeled

The macros model state encoded in PCIe/NBIO hardware registers for endpoint function `DEV0_EPF3_1`:

- Negotiated and supported PCIe features: completion timeout, ARI forwarding, AtomicOp, LTR, TPH, OBFF, ten-bit tags, end-to-end TLP prefixes, emergency power reduction, FRS, DRS, crosslink, and link equalization.
- Interrupt programming state: MSI enable/multiple-message configuration, 64-bit MSI support, MSI mask/pending bits, MSI-X table size, MSI-X function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- AER state: uncorrectable/correctable status bits, masks, severities, ECRC controls, multiple-header-recording controls, first-error pointer, TLP header logs, and TLP prefix logs.
- BAR capability and control state: supported BAR sizes, selected BAR index, total BAR count, programmed BAR size, and upper supported-size bits for BAR1-BAR6.
- Power-management capability state: power budget data selection, base power, scale, PM state/substate, type, power rail, DPA substates, DPA transition latency, and DPA substate power allocation.
- Isolation/translation capability state: ACS capability/control, PASID capability/control, ARI capability/control, and RTR timing data.

## Dependencies

This file fragment depends on no local declarations in the C language sense; all definitions are literals. Semantic dependencies are external:

- Correctness depends on the NBIO 4.3.0 hardware register specification and on matching offset/address macros, likely in sibling generated register headers.
- Driver code that includes this header depends on exact macro spelling and generated field layout.
- The `CAP_ID`/`CAP_VER`/`NEXT_PTR` constants participate in PCIe enhanced capability traversal, but the traversal logic is outside this chunk.
- The `DEVICE_CAP2` block is incomplete within the chunk; its first fields are in the previous chunk.
- The trailing `PCIE_LC_RXRECOVER_RXSTANDBY_CNTL__LC_RX_L0S_STANDBY_EN_MASK` only defines a mask here. A matching shift macro or related register address definition is outside this visible range if it exists.

## Risks and Edge Cases

- This is generated hardware interface data. A single wrong bit position or mask can produce silent hardware misconfiguration, especially for AER masks/severities, ACS isolation controls, PASID/ARI enablement, MSI/MSI-X programming, and power-management fields.
- Some identifiers naturally contain repeated suffixes such as `...ERR_MASK__..._MASK_MASK`; these look odd but are generated from a register named `*_MASK` and a field named `*_MASK`. Consumers should not "simplify" these names manually.
- Multi-bit fields require both masking and shifting. Using a mask as a shifted value, or writing an unshifted value directly into fields such as `OBFF_EN`, `SUPPORTED_LINK_SPEED`, BAR size fields, ACS target-access controls, or power-budget fields, would corrupt neighboring bits.
- Several status fields in AER and link status registers may have clear-on-write or hardware-latched semantics in real hardware. This header does not encode access type, reset values, or side effects.
- The chunk ends with the file-level `#endif`; adding definitions after line 82050 would place them outside the guarded header unless the guard structure is changed elsewhere.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF3_1_DEVICE_CAP2` begins before line 81382, so earlier shifts for fields such as completion timeout, ARI, AtomicOp, and CAS128 are not visible here even though their masks are present.
- The include guard or conditional opened before this range is not visible; only its closing `#endif` appears at line 82050.
- Register address/offset definitions for these field masks are not present in this `_sh_mask.h` chunk and must be resolved from companion ASIC register headers.
- Any accessor macros or helper functions that apply these masks and shifts are outside this chunk.
