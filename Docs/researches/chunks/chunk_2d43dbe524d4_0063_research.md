# Chunk Research: chunk_2d43dbe524d4_0063

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 150976-152483

## Scope

This chunk is the final slice of the generated AMD NBIO 7.2.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, variables, branches, loops, or direct register-access statements appear in the requested range.

The range starts in the middle of the `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26` definition, continues through the end of the `BIF_CFG_DEV2_EPF1_1` TPH steering table at entry 63, then enters `addressBlock: nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` and defines the complete visible `BIF_CFG_DEV2_EPF2_1` PCI configuration and PCIe capability mask surface. It ends after `BIF_CFG_DEV2_EPF2_1_PCIE_TPH_ST_TABLE_63` and the file-level `#endif`.

## APIs And Data Defined

The chunk defines 1,276 public preprocessor constants: 638 `__SHIFT` macros and 638 `_MASK` macros. The naming convention is the generated AMD register form `REGISTER__FIELD__SHIFT` for the field bit offset and `REGISTER__FIELD_MASK` for the already-positioned bit mask.

Major macro groups visible in this range:

- `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26` through `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_63`. Each table register exposes `TPH_ST_LOWER_ENTRY` at shift `0x0` with mask `0x00FFL` and `TPH_ST_UPPER_ENTRY` at shift `0x8` with mask `0xFF00L`.
- `BIF_CFG_DEV2_EPF2_1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header fields, BAR1-BAR6, ROM BAR, capability pointer, interrupt line/pin, subsystem adapter IDs, and legacy PCI/PCI-PM fields.
- Standard PCIe capability fields for `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and their PCIe capability 2 counterparts.
- MSI and MSI-X capability fields, including message control, message address/data, masks, pending bits, table BIR/offset, and PBA BIR/offset fields.
- Vendor-specific and advanced error reporting capability fields, including uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- Resizable BAR capability/control fields for BAR1-BAR6, with repeated `BAR_SIZE_SUPPORTED`, `BAR_INDEX`, `BAR_TOTAL_NUM`, `BAR_SIZE`, and `BAR_SIZE_SUPPORTED_UPPER` fields.
- Power budget and dynamic power allocation fields, including data select/data/capability, DPA capability, latency indicator, DPA status/control, and substate power allocation entries 0-7.
- ACS, PASID, ARI, and TPH requester extended capability fields, including capability-list headers, capability bits, control bits, and TPH steering table entries 0-63 for `BIF_CFG_DEV2_EPF2_1`.

## Control Flow

There is no runtime control flow in this header slice. All behavior is indirect through compile-time macro expansion in AMDGPU code that combines these field constants with matching register-address macros and register access helpers.

The typical consuming flow is:

1. NBIO 7.2.0 code includes `nbio_7_2_0_offset.h` for register addresses and this `nbio_7_2_0_sh_mask.h` file for field positions.
2. Driver code reads, modifies, or constructs a register value through AMDGPU register helpers.
3. Bitfield helper macros paste register and field names to locate `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
4. The resulting value is written to hardware or decoded from hardware status.

Wrong masks or shifts in this chunk would therefore alter downstream control flow indirectly: a caller could enable the wrong PCIe feature, test the wrong error/status bit, clear the wrong sticky condition, or program the wrong TPH table entry even though this file has no executable statements.

## State And Data Effects

The chunk defines no mutable software state and performs no reads or writes. The represented state is NBIO PCI configuration and PCIe capability state for device 2 endpoint/function blocks.

Important hardware state domains represented here include:

- PCI command/status and identification state: vendor/device IDs, IO/memory/bus-master enables, interrupt disable, status/error bits, class code, header type, BIST, BARs, ROM BAR, and subsystem IDs.
- PCI power-management state: PMI capability bits, power state, PME enable/status, data select/scale, and auxiliary/bus-power fields.
- PCIe link/device state: payload and read-request sizes, relaxed ordering/no-snoop, FLR initiation, link speed/width, ASPM-related controls, link training/status, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, ten-bit tags, TLP prefix controls, and emergency power reduction fields.
- Interrupt-delivery state: MSI/MSI-X enable/capability fields, 32-bit and 64-bit message address/data fields, per-vector masks, pending bits, MSI-X table location, and pending-bit-array location.
- Error-reporting state: AER uncorrectable/correctable status, mask, severity, first-error pointer, ECRC controls, multi-header logging, completion-timeout logging, TLP header logs, and TLP prefix logs.
- Resource and power state: resizable BAR support/control, power budget records, dynamic power allocation transition latency, substate control/status, and per-substate power allocations.
- Isolation and transaction-tagging state: ACS source validation, translation blocking, peer-to-peer redirect/egress controls, PASID capability/control, ARI function grouping, and TPH requester/steering-tag state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies matching `regBIF_CFG_DEV2_EPF1_1_*` and `regBIF_CFG_DEV2_EPF2_1_*` address/base-index macros. This chunk supplies only field shifts and masks.
- AMDGPU register helpers such as SOC15/NBIO read-modify-write helpers and field helpers are required to apply these constants to actual MMIO or PCIe-port register values.
- PCI/PCIe architectural definitions are implicit semantic dependencies. Many fields mirror standard PCIe capability, AER, MSI/MSI-X, ACS, PASID, ARI, TPH, power budget, DPA, and resizable BAR register layouts.
- Neighbor generated NBIO headers for other ASIC revisions can help compare repeated generated shapes, but this header is the authoritative NBIO 7.2.0 shift/mask source for users that include it.

## Risks And Invariants

- The core invariant is generated register-map fidelity. A one-bit error in any shift or mask can silently corrupt PCIe configuration, interrupt delivery, error handling, power management, or transaction tagging.
- Every visible field in this chunk has both a `__SHIFT` and `_MASK` macro, but the requested line range begins with the four macro lines for `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26`; its register comment is in the previous chunk.
- Repeated TPH steering table entries are highly regular. Copy/generator drift in one index would compile cleanly while directing steering-tag programming to the wrong table entry or bit half.
- Similar-looking `BIF_CFG_DEV2_EPF1_1` and `BIF_CFG_DEV2_EPF2_1` names must not be mixed. Their TPH table fields have identical bit layouts but correspond to different device/function register addresses.
- Error status, error mask, and error severity macro groups intentionally have very similar field names. Callers must select the right register family because status bits, mask bits, and severity bits have different side effects and meanings.
- Several fields expose full-register masks such as `0xFFFFFFFFL` for BARs, MSI addresses, header logs, and TLP prefix logs. These are expected and should not be flagged as overly broad without register context.
- The file-level `#endif` at the end of the chunk closes the include guard for the whole generated header. Any merged report should treat this as the terminal chunk of the source file.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26`, including its register comment, and all earlier `BIF_CFG_DEV2_EPF1_1` PCIe/TPH definitions.
- Runtime call sites that use these specific `BIF_CFG_DEV2_EPF1_1` or `BIF_CFG_DEV2_EPF2_1` fields are outside this range. This chunk only establishes the macro API.
- Register offsets and base indexes for all fields named here must be resolved from `nbio_7_2_0_offset.h`; this report cannot infer addresses from the mask header alone.
- Reset values, access permissions, write-one-to-clear behavior, sticky status semantics, and ASIC errata are not encoded in this generated shift/mask file.
- The complete per-file narrative must merge this terminal `BIF_CFG_DEV2_EPF2_1` block with earlier chunks covering prior address blocks in `nbio_7_2_0_sh_mask.h`.
