# Chunk Research: chunk_3103e621460a_0059

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 141069-143556

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register field mask header slice. It contains C preprocessor constants only: each visible hardware field is represented by a `__SHIFT` bit-position macro and a `_MASK` raw bit-mask macro. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this range.

The slice spans 2,488 source lines and contains 2,119 `#define` lines: 1,069 `__SHIFT` definitions and 1,050 `_MASK` definitions. The imbalance is caused by chunk boundaries: the range starts after the `BIF_CFG_DEV0_EPF5_1_MSI_MASK_64__MSI_MASK_64__SHIFT` definition and ends before the `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2` mask definitions. The visible macro prefixes are `BIF_CFG_DEV0_EPF5_1_` at the tail of endpoint/function 5, a complete `BIF_CFG_DEV0_EPF6_1_` address block, and the beginning of `BIF_CFG_DEV0_EPF7_1_`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU NBIO code and generated register helpers:

- `BIF_CFG_DEV0_EPF<n>_1_<register>__<field>__SHIFT` gives the low bit position of a field in a PCI configuration-space style register for endpoint/function `EPF<n>`.
- `BIF_CFG_DEV0_EPF<n>_1_<register>__<field>_MASK` gives the unshifted register mask for the same field.
- `// addressBlock:` comments group generated definitions by NBIF BIF configuration decode page, but they do not emit symbols.
- `//BIF_CFG_...` register comments mark the register whose following field macros belong together.

The `EPF5` tail starts in MSI/MSI-X and then covers PCIe extended capability masks:

- MSI pending/mask data and MSI-X capability, message-control, table, and pending-bit-array fields.
- Vendor-specific extended capability header fields and two scratch registers.
- Advanced Error Reporting fields for uncorrectable status, uncorrectable mask, uncorrectable severity, correctable status/mask, AER capability/control, header logs, and TLP prefix logs.
- BAR enhanced capability fields for BAR1-BAR6 capability and control registers, including BAR size, support, resize count, and BAR entry selection.
- Power Budgeting and Dynamic Power Allocation fields, including data select, power budget payload fields, DPA capability/control/status, latency indicator, and eight substate power allocation registers.
- ACS, PASID, ARI, and TPH requester extended capabilities, including ACS capability/control bits, PASID/ARI capability and enable controls, TPH requester capabilities/control, and 64 steering-table entries.

The `EPF6` block is complete in this chunk and exposes the same generated field-mask surface for a full PCI config function:

- Standard PCI configuration header fields: vendor/device IDs, command, status, revision/class/prog-if, cache-line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: vendor cap list, writable adapter ID, PMI cap list, PMI capability, PMI status/control, serial bus release number, FLADJ, and DBESL/DBESLD.
- PCIe base capabilities: PCIe cap list, PCIe capability header, device cap/control/status, link cap/control/status, device cap/control/status 2, and link cap/control/status 2.
- MSI/MSI-X registers for 32-bit and 64-bit message address/data, extended message data, vector masking, pending bits, MSI-X table and PBA descriptors.
- Vendor-specific and AER extended capabilities, including uncorrectable/correctable error status, masks, severity, AER control, header logs, and TLP prefix logs.
- BAR enhanced capability, Power Budgeting, DPA, ACS, PASID, ARI, TPH requester capability/control, and 64 TPH steering-table entries.

The `EPF7` block begins at its address-block marker and is visible through `DEVICE_CAP2` shift definitions:

- Standard PCI config header fields and vendor/power-management capability fields mirror the `EPF6` layout.
- PCIe capability, device capability/control/status, link capability/control/status, and the start of device capability 2 are present.
- The chunk ends after `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2__FRS_SUPPORTED__SHIFT`; the corresponding `DEVICE_CAP2` masks and all later `EPF7` registers are outside this range.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Optional address-block comments identify a repeated PCI configuration decode block.
2. A register comment identifies the register.
3. Field `__SHIFT` macros appear in bit-position order.
4. Matching `_MASK` macros normally follow in the same field order.

Runtime control flow belongs to users of the macros. Driver code can combine these constants with matching register address macros and read/modify/write helpers to enumerate PCI capabilities, program command and BAR control bits, configure MSI/MSI-X, handle AER status/masks, expose virtualization-related capabilities such as ACS/PASID/ARI, or manage TPH/DPA/Power Budgeting settings.

## State And Data Semantics

This chunk defines no in-memory state. It describes hardware state in NBIO BIF PCI configuration registers for device 0 endpoint/functions 5, 6, and 7.

Important state domains visible in the field names include:

- PCI configuration identity and decode state: vendor/device ID, class code, command enables, BAR base values, ROM BAR, subsystem IDs, and interrupt routing fields.
- PCIe link and device state: payload/read-request sizes, relaxed ordering, no-snoop, extended tags, FLR initiation, link speed/width, link training, link bandwidth notifications, clock power management, equalization, crosslink, DRS, and lane-margining-related capability bits.
- Power-management state: PME capability and status/control, D-states, DPA substate allocation, Power Budgeting data, emergency power reduction, LTR and OBFF support/enables, and completion-timeout controls.
- Interrupt state: MSI enable/multi-message fields, 64-bit message address/data fields, per-vector mask/pending bits, MSI-X enable/function-mask/table-size, table BIR/offset, and PBA BIR/offset.
- Error-reporting state: PCI status error bits, AER uncorrectable and correctable status/mask/severity, ECRC generation/checking controls, multiple-header-record support, root error command/status fields, and header/TLP prefix logs.
- Isolation and virtualization-facing capability state: ACS capability/control bits, PASID capability/control, ARI capability/control, atomic operation support/blocking, ID-based ordering controls, ten-bit tag controls, and TPH requester/steering table fields.

The masks do not encode access mode, reset value, write-one-to-clear behavior, sticky status behavior, privilege requirements, or sequencing rules. Many represented registers are protocol-sensitive: status bits may clear on write, control bits may self-clear, and table/address fields may have alignment requirements that are only implied by mask low bits.

## Dependencies

The direct language dependency is only the C preprocessor. These constants become meaningful when paired with:

- Matching NBIO 7.2.0 register address definitions from neighboring generated ASIC register headers.
- AMDGPU register access helpers that know whether the relevant BIF configuration space is reached through direct MMIO, indexed config access, SOC15 register helpers, or another NBIO-specific path.
- Linux PCI/PCIe semantic expectations for standard config-space and extended-capability fields, especially MSI, MSI-X, AER, ACS, PASID, ARI, DPA, TPH, and Power Budgeting.
- Hardware-generated metadata or AMD documentation for reset values, read/write permissions, side effects, legal field values, and ASIC stepping differences.

The naming pattern implies `EPF5`, `EPF6`, and `EPF7` are repeated endpoint/function config blocks. Consumers must use a mask prefix that matches the selected function's address macro; the preprocessor provides no type check for cross-function mixups.

## Risks

- The chunk starts mid-register. Line 141069 contains only the final `BIF_CFG_DEV0_EPF5_1_MSI_MASK_64__MSI_MASK_64_MASK`; its shift macro and register marker are in the previous chunk.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2` shift macros are visible, but the mask macros and following `EPF7` registers continue in the next chunk.
- Repeated `EPF5`/`EPF6`/`EPF7` macro families are easy to misuse with the wrong function's address constants. Such errors compile and can target the wrong PCI function.
- MSI/MSI-X fields include enable, function-mask, vector-mask, pending, table BIR, and table offset state. Incorrect programming can route interrupts incorrectly, mask vectors unexpectedly, or point MSI-X structures at the wrong BAR window.
- AER status, mask, severity, and logging fields are dense and include sticky/error-clearing behavior in normal PCIe semantics. A careless read/modify/write can clear diagnostics or change whether errors are fatal/nonfatal.
- BAR enhanced capability and standard BAR masks expose decode sizes and selection controls. Wrong size, BAR index, or enable values can break memory decoding or expose an unintended aperture.
- ACS/PASID/ARI/TPH and atomic-operation fields affect isolation, ordering, request routing, and IOMMU-facing behavior. Misconfiguration can cause security, DMA isolation, or transaction-ordering bugs.
- Power Budgeting, DPA, LTR, OBFF, emergency power reduction, and link power-management fields can affect link stability, latency, and power behavior; this header alone does not state safe programming sequences.
- The masks use `L`-suffixed constants. Callers doing arithmetic in narrower or signed types need to preserve 32-bit unsigned behavior, especially for masks using bit 31 such as `FRS_SUPPORTED_MASK` outside this chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `BIF_CFG_DEV0_EPF5_1_MSI_MASK_64` and earlier `EPF5` PCIe capability definitions, including the register marker and missing shift macro for the first visible mask.
- Previous chunks likely contain the beginning of the `EPF5` function block, including standard config header, PCIe base capabilities, and `LINK_STATUS2` definitions immediately preceding this chunk.
- Next chunk: `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2` mask definitions, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X, AER, BAR enhanced capability, Power Budgeting, DPA, ACS, PASID, ARI, and TPH definitions for `EPF7`.
- Register address macros for `BIF_CFG_DEV0_EPF5_1_*`, `BIF_CFG_DEV0_EPF6_1_*`, and `BIF_CFG_DEV0_EPF7_1_*` are outside this slice, so this report cannot map the fields to config offsets.
- Runtime call sites and hardware access paths are outside this chunk. Validation of interrupt setup, error handling, BAR programming, TPH steering, DPA/power budgeting, ACS/PASID/ARI policy, and FLR/link-control sequencing requires AMDGPU NBIO driver code and hardware documentation.
