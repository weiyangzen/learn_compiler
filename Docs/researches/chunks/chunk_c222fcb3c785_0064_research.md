# Chunk Research: chunk_c222fcb3c785_0064

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 152440-154426

## Scope

This chunk is generated-style preprocessor register metadata for AMD NBIO 7.7.0 BIF/PCIe configuration space masks and shifts. It contains no functions, structs, or executable statements. Its public surface is a large set of `#define` constants with names of the form:

- `BIF_CFG_DEV2_EPF*_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV2_EPF*_1_<REGISTER>__<FIELD>_MASK`

The chunk starts in the middle of the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` field list, completes EPF0 lane 15 margining control/status masks, then defines the complete visible address block for `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`. It then defines the visible `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` block and ends at the file-level `#endif`.

## APIs And Register Surfaces

The exposed API is macro-only. Consumers include this header and use the constants to compose, extract, or update register fields in NBIO/BIF configuration registers.

Visible EPF0 tail:

- `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` status field masks/shifts for receiver number, margin type, usage model, and margin payload.
- `BIF_CFG_DEV2_EPF0_1_LANE_15_MARGINING_LANE_CNTL` control field masks/shifts for receiver number, margin type, usage model, and margin payload.
- `BIF_CFG_DEV2_EPF0_1_LANE_15_MARGINING_LANE_STATUS` readback/status field masks/shifts mirroring lane 15 control semantics.

EPF1 address block, beginning at line 152468:

- PCI configuration identity and command/status registers: vendor ID, device ID, command bits, status bits, revision ID, programming interface, subclass, base class, cache line, latency, header, and BIST.
- BAR and identification fields: base address registers 1-6, CardBus CIS pointer, adapter/subsystem IDs, ROM base address, capability pointer, interrupt line/pin, minimum grant, and maximum latency.
- Standard capability structures: vendor capability, power management capability/status-control, PCIe capability, device capability/control/status, link capability/control/status, device/link capability 2 and control/status 2.
- MSI/MSI-X structures: MSI capability list, MSI message control, 32-bit and 64-bit MSI address/data/ext-data/mask/pending fields, MSI-X capability list, message control, table pointer, and PBA pointer.
- PCIe extended capability structures: vendor-specific enhanced capability, AER enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER capability control, TLP header logs, TLP prefix logs, BAR enhanced capability, power budget, dynamic power allocation, ACS, PASID, and ARI.

EPF2 address block, beginning at line 153447:

- Mirrors the same PCI configuration, standard capability, interrupt, AER, BAR, power budget, DPA, ACS, PASID, and ARI register-mask surface as EPF1.
- Ends with `BIF_CFG_DEV2_EPF2_1_PCIE_ARI_CNTL` field masks/shifts at lines 154417-154423.

## Control Flow

There is no C control flow in this chunk. Ordering is declarative and follows hardware register layout:

1. A remaining EPF0 lane-margining sequence.
2. The EPF1 PCI config header and capability chain, from base identity registers through advanced PCIe capabilities.
3. The EPF2 PCI config header and capability chain, with the same pattern as EPF1.
4. The header terminator `#endif`.

The only control-like concept present is capability-list linkage through `NEXT_PTR` fields in capability-list macros. Those constants do not perform traversal themselves; traversal and register I/O happen in consumers outside this chunk.

## State Model

These macros describe hardware-backed register state rather than allocate software state.

- Control fields include enable/request/configuration bits such as `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `PME_EN`, `INITIATE_FLR`, `RETRAIN_LINK`, MSI/MSI-X enables, AER mask bits, ACS/PASID/ARI enables, and DPA substate controls.
- Status fields expose hardware-observed state such as PCI status errors, interrupt status, PME status, device/link status, link training state, AER correctable/uncorrectable error status, DPA substate status, and lane margining status payloads.
- Capability fields describe supported hardware features: payload sizes, link speeds/widths, power-management support, LTR, atomic operations, 10-bit tags, OBFF, DRS, MSI/MSI-X capabilities, AER/ECRC capabilities, ACS, PASID, ARI, power budget, and DPA.
- Log fields such as `PCIE_HDR_LOG*` and `PCIE_TLP_PREFIX_LOG*` expose full 32-bit captured TLP header/prefix words.

All constants are fixed compile-time integers. Most masks use an `L` suffix and cover 8-bit, 16-bit, or 32-bit fields depending on the underlying PCI/PCIe register.

## Dependencies

This chunk depends on no local C symbols, but it is coupled to several external contracts:

- The surrounding header guard and earlier generated register definitions in this same file. This chunk closes that guard with `#endif` at line 154426.
- Register offset/address headers or tables elsewhere in the AMDGPU NBIO ASIC register set. This file supplies masks and shifts only; it does not define the register addresses used to read/write the fields.
- AMDGPU register access helpers outside this chunk, typically patterns that combine a register value with `*_MASK` and `*_SHIFT` constants to extract or update fields.
- PCI/PCIe architectural layout. Many fields correspond directly to standard PCI configuration space and PCIe extended capability definitions, so consumers must preserve the semantics and access rules for write-one-to-clear status bits, read-only capability bits, and enable/control bits.

## Risks And Notes

- The line range begins inside an EPF0 register definition. The comment naming `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` is outside this chunk, so a merged report should connect these first eight lines to the previous chunk.
- The EPF1 and EPF2 blocks are highly repetitive. Manual edits are error-prone because a single wrong suffix, mask width, or shift value can silently target the wrong field.
- Some names intentionally contain repeated words, for example `*_MASK__..._MASK_MASK`, because the register field is itself named `*_MASK`. These are not necessarily typographical errors.
- Several registers contain fields with hardware side effects when written by consumers, especially command/control bits, PME status, AER status/mask/severity, FLR initiation, link retraining, MSI/MSI-X enable/mask, ACS/PASID/ARI controls, and DPA controls.
- The chunk ends the whole header. Any generated-content validation should confirm that no expected EPF2 lane-margining or later address block definitions are supposed to follow before `#endif`.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` and likely the earlier EPF0 lane-margining series. This chunk only sees the final field masks/shifts for lane 14 status.
- The file-level opening guard, include context, and any comments describing generation source/version are outside this range.
- Register address definitions paired with these masks are not visible here and must be resolved in adjacent ASIC register headers or earlier/later per-file research.
- Runtime users of these macros are outside this chunk. The report cannot determine whether each field is read-only, write-one-to-clear, or writeable from this header alone; names and PCIe convention provide only partial guidance.
