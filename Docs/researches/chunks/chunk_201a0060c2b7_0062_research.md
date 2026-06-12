# Chunk Research: chunk_201a0060c2b7_0062

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 148505-150975

## Scope

This chunk is a generated C preprocessor shift/mask slice for NBIO 7.2.0 PCIe configuration-space registers. It contains only `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

Within the requested range there are 2,115 visible `#define` lines and 354 visible comment/register marker lines. The chunk starts in the tail of `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS`, after its earlier field shifts and first status masks were defined in the previous chunk. It ends at `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_26`, immediately before the marker for `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_27`; later table entries continue in the next chunk.

The generated naming convention is the API:

- `REGISTER__FIELD__SHIFT` defines the field start bit.
- `REGISTER__FIELD_MASK` defines the bit mask, usually with an `L` suffix for 32-bit literals or shorter 16-bit masks for PCI config capability words.
- Comment lines of the form `//REGISTER` delimit register field groups.

## APIs And Data Defined

The public surface is a large group of preprocessor symbols for packed PCIe/NBIO register fields. Consumers combine these symbols with matching offset/address definitions and register-access helpers to encode or decode MMIO/config-space values.

The visible chunk covers the latter part of endpoint/function `BIF_CFG_DEV2_EPF0_1` and the beginning through middle of `BIF_CFG_DEV2_EPF1_1`.

Major `BIF_CFG_DEV2_EPF0_1` families visible here include:

- Advanced Error Reporting continuation: uncorrectable error status tail, uncorrectable error mask, uncorrectable severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- BAR enhanced capability: capability-list fields plus BAR1 through BAR6 capability/control fields such as supported size, selected size, index, total count, and supported upper bits.
- Power Budgeting and DPA: power budget enhanced capability, data select/data/capability fields, dynamic power allocation capability, latency indicator, status/control, and substate power allocation 0 through 7.
- Secondary PCIe and link/lane equalization: secondary enhanced capability, link control 3, lane error status, 8 GT/s equalization controls for lanes 0 through 15, and 16 GT/s PHY capability/link/status/equalization fields.
- ACS, PASID, LTR, ARI, TPH, and Data Link Feature capabilities: capability-list headers, capability fields, control fields, TPH requester controls, and TPH steering table entries 0 through 63.
- PCIe margining for `EPF0_1`: margining capability/status plus per-lane margining control/status for lanes 0 through 15.

The `BIF_CFG_DEV2_EPF1_1` block begins at line 149851 with `addressBlock: nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`. Visible `EPF1_1` families include:

- Standard PCI config header fields: vendor/device ID, command, status, revision/interface/class, cache/latency/header/BIST, base address registers, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: vendor capability list/adapter ID write fields, PMI capability list, PMI capability, PMI status/control, SBRN, FLADJ, and DBESL/DBESLD fields.
- PCIe core capability: PCIe capability list/capability, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X: MSI capability list/message control/address/data/extended data/mask/pending fields, 64-bit variants, MSI-X capability list/message control/table/PBA fields.
- Vendor-specific and AER: vendor-specific enhanced capability header/scratch fields, AER enhanced capability, uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, header logs, and prefix logs.
- BAR, Power Budgeting, DPA, ACS, PASID, ARI, and TPH requester fields for `EPF1_1`, ending with visible TPH steering table entries 0 through 26.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is in external consumers:

1. A driver includes the NBIO 7.2.0 offset header and this shift/mask header.
2. Register helper macros paste or reference symbolic register and field names.
3. Code reads a hardware register or config dword/word, masks and shifts fields, and writes modified values back when needed.
4. Hardware interprets the encoded values as PCIe endpoint capability, error-reporting, interrupt, BAR, power, ACS/PASID/ARI/TPH, lane equalization, or margining state.

Because these are raw preprocessor constants, there is no compile-time type checking that a field belongs to the register being accessed. Correctness depends on exact symbol spelling and matching the shift/mask header with the corresponding offset/header generation for the same ASIC version.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. It describes hardware state that other code may read or modify.

Hardware state represented here includes:

- PCIe AER status, masks, severity, first-error pointer, ECRC controls, and captured TLP header/prefix logs.
- Correctable and uncorrectable error classes such as data-link protocol, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, multicast-blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned-TLP egress blocked.
- BAR sizing and enhanced BAR capability controls for up to six BARs.
- Power budget and dynamic power allocation capability/control/status fields.
- PCIe link capability, target speed, negotiated link status, equalization state, supported speeds, 8 GT/s and 16 GT/s equalization presets, parity mismatch status, and lane error/margining state.
- Access-control and address-space features including ACS, PASID, ARI, LTR, TPH requester controls, and TPH steering tables.
- Standard endpoint function identity/configuration, MSI/MSI-X interrupt state, and vendor-specific scratch/capability fields for `EPF1_1`.

By naming, `*_STATUS`, `*_CAP`, `*_PENDING`, `*_HDR_LOG*`, `*_TLP_PREFIX_LOG*`, and parity/status groups are likely status or capability fields, while `*_CNTL`, `*_MASK`, `*_SEVERITY`, `*_EN`, and BAR/DPA/TPH steering entries may be writable controls. This chunk alone does not encode access permissions, reset values, side effects, or required write sequencing.

## Dependencies

- The direct in-tree include found for this mask header is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`.
- The matching register offset/address definitions are expected in the NBIO 7.2.0 offset header in the same generated ASIC register family. This chunk supplies field layout, not register addresses or base instances.
- Consumers depend on AMDGPU/NBIO register access macros and MMIO/config-space helpers outside this chunk.
- The exact macro names are generated hardware ABI. They likely originate from AMD register database tooling rather than being hand-authored C interfaces.
- PCIe semantic dependencies are external to this file: PCI/PCIe capability layout, AER, ACS, PASID, ARI, LTR, TPH, DPA, MSI/MSI-X, link equalization, and lane margining behavior are only represented here as bitfields.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently target an unrelated PCIe field while all C code continues to compile.
- This chunk contains many near-duplicate register groups for `EPF0_1` and `EPF1_1`, repeated lanes, repeated BARs, repeated TPH steering table entries, and repeated status/mask/severity triplets. Copy/paste or token-pasting mistakes can select the wrong endpoint function, lane, table entry, or capability block.
- The chunk starts and ends inside larger generated blocks. Chunk-local checks must not assume `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS` or the `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_*` array are complete here.
- Several field groups have access-sensitive naming. Error status fields may be write-one-to-clear in hardware, mask fields may suppress reporting, and severity fields can affect fatal/nonfatal classification. The header does not document those semantics.
- BAR size/control and ACS/PASID/ARI/TPH fields affect address decoding, isolation, requester identity, and steering. Using the wrong mask in driver code can cause security, virtualization, peer-to-peer, or routing defects even though this file is only constants.
- `L`-suffixed masks and mixed 16-bit/32-bit-looking values should be preserved as generated. Normalizing literal widths or suffixes could change warnings, macro expansion behavior, or generated comparisons in consumers.
- Some generated spellings appear hardware-database-specific and should not be "fixed" without checking all consumers. For example, `TPH_REQR_EXTND_TPH_REQR_SUPPORED` appears with the misspelling `SUPPORED` in both `EPF0_1` and `EPF1_1`.

## Unresolved Cross-Chunk References

- Lines before 148505 contain the beginning of `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS`, including its comment marker, all shift definitions, and early masks through at least `RCV_OVFL_STATUS_MASK`.
- Lines after 150975 continue the `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_*` sequence, beginning with `BIF_CFG_DEV2_EPF1_1_PCIE_TPH_ST_TABLE_27` and likely continuing through later steering table entries.
- The preceding portion of the file is needed to understand earlier `BIF_CFG_DEV2_EPF0_1` standard PCIe header, device/link capability, MSI/MSI-X, and vendor-specific fields that lead into this chunk.
- The following portion of the file is needed to complete `EPF1_1` enhanced capability coverage after the visible TPH table entries.
- Register addresses, instance base selection, and actual read/write call sites are outside this chunk and require the paired NBIO offset header plus AMDGPU NBIO 7.2.0 driver code.
- Access permissions, reset values, write-one-to-clear behavior, and hardware sequencing constraints are not encoded in this generated mask header and must be resolved from driver code, generated register metadata, or external hardware documentation.
