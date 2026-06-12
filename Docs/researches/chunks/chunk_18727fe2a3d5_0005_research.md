# Chunk Research: chunk_18727fe2a3d5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 9888-12361

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains preprocessor constants for PCI/PCIe configuration-space bitfields in the NBIF BIF config decoder blocks, not executable C code.

The requested range starts inside `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY`, with only the final two severity masks visible for EPF5. It then covers the rest of the visible EPF5 advanced PCIe capability tail, the complete visible `DEV0_EPF6_0` block, the complete visible `DEV0_EPF7_0` block, and the beginning of `DEV1_EPF0_0` through `BIF_CFG_DEV1_EPF0_0_DEVICE_CNTL2`. The chunk ends immediately before `BIF_CFG_DEV1_EPF0_0_DEVICE_STATUS2`.

The address-block comments visible in this chunk are:

- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` starting at line 10173.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` starting at line 11089.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` starting at line 12005.

## APIs And Data Defined

- The public surface is a set of `#define` constants named like `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF6_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- Each register field normally has a `__SHIFT` macro giving the bit offset and a matching `_MASK` macro giving the field mask. The suffix convention is part of the API used by AMD register helper macros and token-pasting accessors.
- EPF5 content in this range is the tail of PCIe extended capabilities: corrected-error status/mask, AER capability/control, AER header and TLP prefix logs, enhanced BAR capability/control for BAR1-BAR6, power budget, DPA, ACS, and ARI fields.
- EPF6 and EPF7 repeat a broader endpoint-function register layout: standard PCI config identity and command/status fields, revision/class/header/BIST fields, BARs, subsystem IDs, ROM/capability pointer, interrupt line/pin, vendor capability, power management, PCIe capability, device/link capabilities and controls, MSI/MSI-X, SATA capability and indexed data pair, vendor-specific extended capability, AER, enhanced BAR, power budget, DPA, ACS, and ARI.
- DEV1/EPF0 begins the same standard PCI and PCIe capability shape but this chunk reaches only through PCIe `DEVICE_CNTL2`; later capability fields are outside the line range.

Important field groups visible here include:

- Error reporting: command/status legacy PCI errors, PCIe device status/control enables, AER uncorrectable status/mask/severity, corrected status/mask, ECRC controls, header logs, and TLP prefix logs.
- Link training and link state: link speed/width, ASPM and power management controls, link disable/retrain/common clock/extended sync, negotiated speed/width, data-link active, bandwidth-management status, and Gen2 link control/status fields.
- Capability discovery: classic `CAP_ID`/`NEXT_PTR` lists and PCIe extended `CAP_ID`/`CAP_VER`/`NEXT_PTR` lists.
- Addressing and resource description: base address registers, ROM base address, enhanced BAR supported-size and BAR sizing/index fields.
- Interrupts: legacy interrupt line/pin plus MSI and MSI-X message-control, address/data, mask, pending, table, and PBA fields for EPF6 and EPF7.
- Power management: PMI status/control, power budget data and selectors, DPA capability/status/control, and per-substate power allocations.
- Isolation and function routing: ACS capability/control and ARI capability/control.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants consumed by driver code that reads, writes, or updates NBIO PCIe configuration registers.

The typical consuming flow is:

1. A source file includes the generated NBIO offset header and this matching shift/mask header.
2. Register-access macros identify a register by name and use the matching `__SHIFT` and `_MASK` constants to extract, compose, or update one bitfield.
3. MMIO or indirect config-space helpers perform the actual hardware read/write against the address supplied by the offset header.
4. Hardware state changes or status observations happen in the consuming code, not in this header.

Because the chunk is macro-only, branch behavior is entirely outside this range. However, incorrect masks or shifts here would alter later control-flow decisions that depend on decoded PCIe status, link status, AER status, power-management state, interrupt enablement, or capability bits.

## State And Data Effects

- This chunk has no mutable C state, no storage definitions, and no side effects.
- The constants define how consumers interpret or construct hardware register values for NBIO PCI/PCIe endpoint functions.
- Consumers can use these masks to affect hardware-visible state such as command enables, bus mastering, memory access, SERR/interrupt disable, FLR initiation, link retraining, completion timeout controls, LTR/OBFF/IDO enables, MSI/MSI-X enables and masks, AER masks/severities, BAR sizing state, DPA substates, ACS controls, and ARI controls.
- Status fields decoded with these masks report hardware state such as parity/abort/system errors, PCIe correctable and uncorrectable errors, link training and negotiated width/speed, data-link active, pending transactions, PME status, MSI pending bits, DPA substate status, and AER header/TLP-prefix logs.
- Register groups are duplicated across endpoint functions. The same bit semantics recur under different prefixes (`DEV0_EPF6_0`, `DEV0_EPF7_0`, `DEV1_EPF0_0`), so the prefix selects the hardware function while the suffix selects the field.

## Dependencies

- This file depends on matching generated NBIO register offset definitions, likely in `nbio_7_0_offset.h`, to provide register addresses for the field masks defined here.
- Consumers depend on AMDGPU/NBIO register helper macros that combine offsets, masks, and shifts for read-modify-write operations. Those helpers are outside this chunk.
- The field names and masks mirror PCI, PCI Express, PCIe Advanced Error Reporting, MSI, MSI-X, ACS, ARI, DPA, power budget, and SATA capability layouts. Correct use depends on the PCIe capability chain and endpoint-function mapping established by the surrounding generated register map.
- The chunk is part of a larger include guard and generated header. Declarations before line 9888 and after line 12361 provide neighboring endpoint functions, earlier fields in EPF5, later fields in DEV1/EPF0, and the final `#endif`.
- Absolute behavior depends on NBIO 7.0 hardware semantics. The header does not document reset values, access permissions, write-one-to-clear behavior, side effects, or whether a field is read-only versus writable.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit error in a mask or shift can silently corrupt register programming or status decoding.
- The naming convention is also an invariant. Token-pasting users expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms; renaming fields can break compilation even if numeric values are unchanged.
- The range is not a standalone logical unit. It starts after most of `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY` and ends before `BIF_CFG_DEV1_EPF0_0_DEVICE_STATUS2`, so chunk-local completeness checks would report false gaps.
- Many repeated fields are intentional copies across endpoint functions. Automated duplicate detection must include the register prefix before deciding that repeated masks are suspicious.
- Some fields have reserved or broad masks, such as full 32-bit header/TLP logs, full-width scratch fields, reserved status fields, and BAR/base-address masks. Simplifying or narrowing them without the hardware spec would be unsafe.
- Several fields control disruptive hardware behavior: `INITIATE_FLR`, `RETRAIN_LINK`, `LINK_DIS`, AER masks/severities, MSI/MSI-X enables, ACS controls, ARI controls, and atomic/IDO/LTR/OBFF controls. Misusing the macros in consumers can affect enumeration, error handling, isolation, interrupts, or link stability.
- Header generation order appears to follow PCI/PCIe capability layout. Reordering blocks is usually harmless for preprocessing but may make generated-diff review and cross-header alignment much harder.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF5_0_PCIE_UNCORR_ERR_SEVERITY` is before this chunk; only its final two masks are visible here.
- The standard PCI config header and earlier PCIe capability fields for EPF5 are outside this range, so EPF5 cannot be described as complete from this chunk alone.
- `DEV1_EPF0_0` continues after line 12361 with `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, likely later status/capability and extended-capability groups; those are not covered here.
- The offset macros that locate these registers are outside this chunk, so absolute register addresses and base-index selection cannot be verified here.
- Consuming driver functions that read or write these fields are outside this chunk. Access type, locking, reset sequencing, and error-handling behavior must be researched in the NBIO/PCIe AMDGPU implementation files.
- The generator or hardware register database that produced this header is not visible, so there is no chunk-local way to verify whether omitted or reserved bits are intentional.
