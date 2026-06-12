# Chunk Research: chunk_2affe0095af3_0024

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 56084-58566

## Scope

This chunk is a generated-style ASIC register bitfield mask header segment for AMD NBIO 7.2.0 BIF/PCIe configuration space. It contains only preprocessor definitions and register-name comments; there are no C functions, structs, inline helpers, includes, or executable control paths in this line range.

The visible macro surface is 2,120 `#define` entries: 1,065 `__SHIFT` constants and 1,055 `_MASK` constants. The imbalance is caused by the chunk ending inside `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2`, after several shift constants but before the corresponding masks.

## APIs And Exports

The exported API is the macro namespace consumed by AMDGPU/NBIO register access code. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for packing, unpacking, or shifting a field value.
- `<REGISTER>__<FIELD>_MASK`: bit mask for isolating that field in the register value.

The chunk covers three endpoint-function namespaces:

- `BIF_CFG_DEV0_EPF2_0`: continuation of endpoint function 2, starting at vendor-specific PCIe enhanced capability payload, then AER, BAR, power-budgeting, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table entries 0-63.
- `BIF_CFG_DEV0_EPF3_0`: a nearly complete endpoint function 3 PCI/PCIe config-space block, from standard PCI identity/control/status fields through MSI/MSI-X, vendor-specific capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table entries 0-63.
- `BIF_CFG_DEV0_EPF4_0`: start of endpoint function 4 config-space block, from standard PCI identity/control/status fields through PCIe capability registers and into `DEVICE_CNTL2`.

Representative register groups visible here include:

- PCI conventional config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code bytes, cache line, latency, header, BIST, BARs, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI power-management fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, plus USB-flavored `SBRN`, `FLADJ`, and `DBESL_DBESLD` naming that appears in this generated config block.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capabilities: vendor-specific capability, advanced error reporting, enhanced BAR sizing/control, power budgeting, dynamic power allocation, access control services, PASID, ARI, and TPH requester/steering table fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which mirrors PCI/PCIe configuration-space layout and repeated endpoint-function blocks. Downstream control flow is external: driver code includes this header, reads or writes a register by an address macro from a companion offset header, then uses these shift/mask macros to test or modify bitfields.

The repeated endpoint-function pattern matters operationally: EPF2, EPF3, and EPF4 expose similar field contracts with different macro prefixes, allowing the same driver logic pattern to target a specific PCI endpoint function by selecting the matching register namespace.

## State Model

This file segment defines symbolic state layout, not state storage.

- Configuration state is represented by hardware registers outside this header.
- Field state includes enable bits, status bits, sizes, capability-presence bits, masks, and encoded values for PCIe behavior.
- Error state definitions cover AER uncorrectable status/mask/severity fields, correctable status/mask fields, header logs, and TLP prefix logs.
- Power state definitions cover PMI, captured slot power, power budget data, DPA substates, latency indicators, DPA status/control, and substate power allocations.
- Topology/isolation state definitions cover ACS capabilities/control, PASID capabilities/control, ARI capabilities/control, and TPH requester/steering table configuration.

Writes to status or control fields may have hardware-specific side effects, but those semantics are not expressed here. This header only fixes bit positions and masks.

## Dependencies

Direct dependencies are implicit rather than textual:

- C preprocessor consumers must include this header where NBIO 7.2.0 bitfield names are needed.
- Companion register offset/index headers for the same ASIC block are required to identify the actual register addresses; this chunk only provides field masks and shifts.
- AMDGPU register helper macros in other files likely combine address constants with these field constants for read-modify-write operations.
- PCI/PCIe architectural definitions determine the meaning of many fields, including MSI/MSI-X, AER, ACS, PASID, ARI, DPA, power-budget, and TPH encodings.

The chunk itself has no include guards visible in the selected range, no local declarations, and no compile-time checks.

## Risks

- Boundary incompleteness: the chunk starts after `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` and ends inside `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2`, so local analysis cannot prove those two neighboring register definitions are complete without adjacent chunks.
- Macro correctness is critical: a single wrong shift or mask can cause driver code to read stale capability values, enable the wrong PCIe feature, clear the wrong error bit, or program an invalid BAR/power-management setting.
- Generated repetition increases copy-propagation risk. EPF2, EPF3, and EPF4 blocks are highly similar; an upstream generation error could silently affect many endpoint functions with plausible-looking names.
- Width suffixes vary with field size but use `L` literals. Consumers should avoid assumptions about signedness or host word size when combining these with wider register helper types.
- Some register names expose side-effect-prone hardware states, especially AER status, PME status, FLR initiation, retrain-link control, DPA control, ACS/PASID/ARI enables, and TPH controls. The header does not document write-one-to-clear, read-only, reserved, or sequencing constraints.
- The line-range report cannot validate whether every field has a corresponding address macro or whether all fields are actually supported by NBIO 7.2.0 silicon.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk define `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; this chunk starts with `BIF_CFG_DEV0_EPF2_0_PCIE_VENDOR_SPECIFIC_HDR`, so the full EPF2 vendor-specific extended capability chain depends on the previous chunk.
- Earlier EPF2 standard PCI, MSI/MSI-X, PCIe, and part of extended capability definitions are outside this chunk. This segment only observes the tail of EPF2.
- The EPF3 block starts here at an `addressBlock` comment and appears complete through TPH steering table 63, but address constants are not in this `_sh_mask.h` chunk and must be correlated with companion register definition files.
- EPF4 continues after line 58566. The `BIF_CFG_DEV0_EPF4_0_DEVICE_CNTL2` masks and later EPF4 registers, including the rest of PCIe capability 2 and likely interrupt/extended capability blocks, must be resolved by the next chunk.
- No include guard, file-level generation metadata, or top-level namespace comments are visible in this range; those are expected in earlier or later chunks of the same oversized header.
