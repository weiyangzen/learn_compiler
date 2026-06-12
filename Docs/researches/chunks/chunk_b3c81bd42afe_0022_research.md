# Chunk Research: chunk_b3c81bd42afe_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 51311-53744

## Scope

This chunk is a generated-style slice of the NBIO 7.7.0 shift/mask header. It defines preprocessor constants for AMD PCIe/BIF configuration-space register fields. Every visible API is a `#define` ending in either `__SHIFT` or `_MASK`; there are no functions, structs, enums, global variables, include directives, or executable statements in this range.

The range contains 2,146 `#define` lines, 282 visible register comment markers, and 2 `addressBlock` markers. It starts at `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP`, covers the remainder of the endpoint function 2 PCIe capability block, complete endpoint function 3 field definitions, and begins endpoint function 4 definitions through the shift fields for `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`.

## APIs And Data Defined

The API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field in a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register groups visible in this chunk:

- `BIF_CFG_DEV0_EPF2_0`: PCIe capability tail from `DEVICE_CAP` through `PCIE_ARI_CNTL`. This includes device/link capability and control/status fields, MSI/MSI-X registers, vendor-specific capability fields, Advanced Error Reporting registers, BAR enhanced capability registers, power-budgeting registers, Dynamic Power Allocation registers, ACS, PASID, and ARI capability/control fields.
- `BIF_CFG_DEV0_EPF3_0`: complete endpoint-function configuration block under `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`. It starts with base PCI config header fields such as vendor/device IDs, command/status, class/revision, BARs, ROM base, interrupt pins/lines, PM capability registers, and PCIe capability registers, then continues through MSI/MSI-X, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, and ARI definitions.
- `BIF_CFG_DEV0_EPF4_0`: partial endpoint-function configuration block under `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`. It mirrors the EPF3 base header, PM, PCIe capability, MSI/MSI-X, vendor-specific, and AER status/severity/correctable-error status definitions, ending inside `PCIE_CORR_ERR_MASK`.

Notable field families include PCI command/status bits, memory and I/O BAR attributes, capability-list `CAP_ID` and `NEXT_PTR`, power-management state and PME fields, link speed/width/ASPM fields, FLR and atomic-operation controls, completion-timeout controls, MSI address/data/mask/pending fields, MSI-X table/PBA offsets, AER uncorrectable/correctable status/mask/severity fields, header and TLP prefix logs, ACS/PASID/ARI controls, and DPA substate power allocation fields.

## Control Flow

There is no runtime control flow in this chunk. The content is a flat sequence of macro definitions with no `#if`, `#ifdef`, macro functions, or include-time branching inside the requested range.

The meaningful order is register-map order:

1. Continue EPF2 after earlier PCIe capability-list/capability definitions, starting with `DEVICE_CAP`.
2. Finish the EPF2 PCIe extended capability area through ARI.
3. Start a new generated address block for EPF3 and define its complete config-space field set.
4. Start a new generated address block for EPF4 and define its config-space field set until the chunk boundary cuts through the AER correctable-error mask register.

Runtime sequencing, register access, read-modify-write ordering, polling, and interrupt handling are implemented by consumers of these macros, not by this header slice.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware registers, allocate memory, mutate driver state, acquire locks, or emit code.

The constants indirectly affect hardware state when included by AMDGPU/NBIO code and paired with register offsets and register helper macros. In particular:

- PCI config header fields describe values that identify and expose endpoint functions, BAR layouts, class codes, command/status bits, and interrupt routing.
- PCIe capability fields describe negotiated and programmable endpoint behavior, including payload size, read request size, error reporting enables, link training controls, ASPM/power-management fields, link speed/width status, FLR, LTR, OBFF, ten-bit tags, DRS, and completion timeout behavior.
- MSI/MSI-X fields describe interrupt capability control, message addresses/data, masking, pending state, MSI-X table size, function mask, enable bit, table BIR/offset, and PBA BIR/offset.
- AER and related fields describe uncorrectable/correctable error status, masks, severity, first-error pointer, ECRC controls, header logs, TLP prefix logs, and error types such as DLP, surprise down, poisoned TLP, completion timeout, unsupported request, ACS violation, malformed TLP, and replay timeout.
- DPA, ACS, PASID, and ARI fields describe optional PCIe extended capabilities used for power allocation, access-control services, process address-space IDs, and alternative routing-ID interpretation.

Read-only, write-one-to-clear, sticky, reset, or side-effect semantics are not encoded in these macro definitions; those semantics must come from hardware documentation or the code that consumes these constants.

## Dependencies

Visible and inferred dependencies:

- The matching NBIO 7.7.0 offset/base-index header is required to pair these shift/mask definitions with actual register addresses.
- AMDGPU register helper macros rely on the `__SHIFT` and `_MASK` naming convention to extract fields and build masked writes.
- The definitions depend on the PCI/PCIe configuration-space layout and AMD NBIO-generated register database for endpoint functions EPF2, EPF3, and EPF4.
- Consumers must select the correct endpoint-function prefix (`EPF2`, `EPF3`, or `EPF4`) and ASIC-generation header; the repeated field names differ mainly by prefix.
- Capability-list fields depend on surrounding offset definitions and adjacent chunks to reconstruct the full PCI/PCIe capability chain.

## Risks And Invariants

- Boundary risk: the chunk begins at `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP`; the immediately preceding EPF2 PCIe capability-list and `PCIE_CAP` fields are outside this range.
- Boundary risk: the chunk ends inside `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK`, after the shift definitions and before the corresponding mask definitions.
- Within complete register blocks, each field is expected to have matching `__SHIFT` and `_MASK` constants. The final EPF4 register in this chunk intentionally violates that local completeness because of the line boundary.
- EPF2, EPF3, and EPF4 blocks are highly repetitive. Copying a macro from the wrong endpoint function can silently target the wrong PCI function while retaining the same field name and bit layout.
- Many fields are multi-bit masks, including BAR sizes/types, link speed/width, payload sizes, completion timeout values, MSI table offsets, power allocation values, PASID width, and AER first-error pointer. Consumers must shift and mask together to avoid corrupting adjacent bits.
- AER status and mask fields include similarly named `STATUS`, `MASK`, and `SEVERITY` registers. Mixing these can cause missed errors, stuck status, or incorrect fatal/non-fatal classification.
- MSI and MSI-X fields include enable/mask bits and address/data payloads. Incorrect field use can break interrupt delivery or mask interrupts unexpectedly.
- Header names are global preprocessor symbols. Including incompatible ASIC shift/mask headers in the same translation unit risks macro redefinition or use of a layout from the wrong generation.

## Unresolved Cross-Chunk References

- Earlier EPF2 definitions, including its base PCI config header, PM fields, `PCIE_CAP_LIST`, and `PCIE_CAP`, are outside this chunk.
- Later EPF4 definitions, including the `_MASK` constants for `BIF_CFG_DEV0_EPF4_0_PCIE_CORR_ERR_MASK` and subsequent AER/BAR/power/DPA/ACS/PASID/ARI fields, are outside this chunk.
- File-level license text, include guards, earlier NBIO register families, later register families, and the final `#endif` are outside the requested range.
- Register offset macros, base-index macros, generated address metadata beyond the visible comments, access helper macros, and all call sites that read or write these fields are not visible here.
- Hardware reset values, access permissions, side effects, interrupt clear semantics, capability presence rules, and required programming sequences require adjacent generated headers, consumer code, or hardware documentation beyond this macro-only slice.
