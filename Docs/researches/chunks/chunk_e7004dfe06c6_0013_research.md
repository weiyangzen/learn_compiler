# Chunk Research: chunk_e7004dfe06c6_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 29606-31992

## Scope

This chunk is a middle slice of the generated AMD NBIO 4.3.0 shift/mask header. It is pure C preprocessor data: 2,157 visible `#define` macros and block-label comments, with no functions, structs, enums, executable statements, or include logic.

The range starts inside the `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK` field set, continues through the tail of VF13 PCIe Advanced Error Reporting and ARI/RTR masks, then covers complete PCIe config-space field masks for virtual functions VF14 and VF15. It then switches to the `nbio_pcie0_pswusp0_pciedir_p` address block and defines field shifts/masks for PCIe port, RX, error injection, link control, speed, lane, equalization, CDR, bandwidth-change, SRIS, and retimer-related registers. The chunk ends inside the `PCIE_LC_CNTL7` shift list before its remaining shifts and all masks.

## APIs And Data Defined

- The public API is a generated macro namespace. Each register field is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The VF13 portion includes the end of uncorrectable AER mask fields, full uncorrectable severity fields, correctable status/mask fields, AER capability/control bits, TLP header log words, TLP prefix log words, ARI enhanced capability/control fields, RTR enhanced capability list fields, and RTR timing data fields.
- VF14 and VF15 each define a near-identical PCI config capability surface:
  - Standard PCI header fields: vendor/device IDs, command/status, revision/class code, cache/latency/header/BIST, six BARs, CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
  - PCIe capability fields: capability list header, capability register, device capability/control/status, link capability/control/status, device/link capability 2, control 2, status 2.
  - MSI and MSI-X capability fields: message control, address/data/mask/pending registers, table and PBA BAR/offset fields.
  - Vendor-specific enhanced capability fields and AER enhanced capability fields, including uncorrectable status/mask/severity, correctable status/mask, AER capability/control, TLP header logs, TLP prefix logs, ARI, and RTR timing data.
- The `nbio_pcie0_pswusp0_pciedir_p` portion defines low-level PCIe port and link-controller field APIs:
  - `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `PCIE_TX_REQUESTER_ID`, and `PCIE_P_PORT_LANE_STATUS`.
  - `PSWUSP0_PCIE_ERR_CNTL`, `PSWUSP0_PCIE_RX_CNTL`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, `PCIE_RX_CNTL3`, credit-allocation registers, physical/transaction error injection, and NAK counter fields.
  - `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PSWUSP0_PCIE_LC_SPEED_CNTL`, link-controller state registers 0-5, `PSWUSP0_PCIE_LC_CNTL2`, bandwidth-change control, CDR control, lane control, `PCIE_LC_CNTL3` through the visible start of `PCIE_LC_CNTL7`, and equalization force/best-setting registers.
- Numeric values are field bit positions and bit masks, not register addresses. Address offsets are expected to come from the matching `nbio_4_3_0_offset.h` header.

## Control Flow

There is no runtime control flow in this chunk. It influences compiled driver behavior through token-pasted register helpers and field update macros that combine a register symbol, a field symbol, a shift, and a mask.

The usual consumer flow is:

1. AMDGPU/NBIO code includes the generated offset and shift/mask headers for NBIO 4.3.0.
2. Register-access helpers select a register offset from the offset header and a field's shift/mask from this header.
3. Code reads, writes, or updates MMIO/config-space register values using these constants to isolate or position individual fields.
4. Hardware state changes in PCIe config capabilities, AER handling, MSI/MSI-X setup, virtual-function config exposure, link training, equalization, lane configuration, error injection, and link power/speed management.

Bad constants in this chunk would not create direct C control-flow errors, but they can redirect control decisions in the hardware by causing consumers to read the wrong bit, clear the wrong status, mask the wrong interrupt/error, or program the wrong link-training option.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its compile-time constants describe hardware-visible state fields for PCIe virtual functions and the physical PCIe/link-controller block.
- VF14/VF15 field state includes PCI command enable bits, status/error indications, BAR sizing/type bits, ROM aperture bits, MSI/MSI-X routing and masking state, PCIe capability negotiation fields, AER status/mask/severity bits, header/prefix log capture words, ARI controls, and reset-time reporting.
- Port/link-controller field state includes requester IDs, lane reversal/width, AER private masks, RX error dropping/generation controls, advertised/negotiated credits, explicit error-injection controls, NAK counters, link training timers, link width and speed controls, equalization settings, bandwidth-change signaling, CDR behavior, SRIS/SRNS configuration, hot-plug/native PME controls, ASPM/L1 behavior, retimer presence controls, and debug/status fields.
- Many masks describe multi-bit fields rather than single flags. Consumers must pair each mask with its corresponding shift before comparing or composing values.
- Several status fields are hardware-owned or write-one-to-clear in the underlying register contract; this chunk does not encode access type, reset value, or side-effect semantics.

## Dependencies

- The matching register-offset definitions should be in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk supplies field positions only.
- Consumers are NBIO/PCIe portions of AMDGPU that use generated register macros through helpers such as `RREG32`, `WREG32`, SOC15/NBIO register accessor macros, and field helpers that expect `__SHIFT`/`_MASK` naming.
- PCIe and SR-IOV code depends on the VF14/VF15 config-space macro families matching the same field layout used by neighboring VF chunks.
- AER, MSI/MSI-X, ARI, RTR, link training, speed switching, equalization, and retimer handling depend on PCIe architectural definitions plus AMD-specific PSWUSP0/LC register semantics.
- This header depends on generated-name consistency across the whole file. The adjacent chunks provide the earlier VF13 fields and the rest of `PCIE_LC_CNTL7` plus later PCIe/NBIO blocks.

## Risks And Invariants

- Register-map fidelity is the central invariant. Any numeric shift or mask change can silently corrupt PCIe config, AER classification, MSI/MSI-X masking, link training, or lane/speed programming.
- Shift/mask pairs must stay synchronized. A correct mask with an incorrect shift, or the reverse, will compile cleanly but extract or write the wrong value.
- VF14 and VF15 are intentionally repetitive. Copy/paste or generator drift between VF instances is high risk because differences may compile while exposing the wrong virtual-function capability or error behavior.
- The chunk starts mid-register: only the final shift and masks for `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK` are visible here. Local completeness checks must not treat the absent earlier shifts as deletion.
- The chunk ends mid-register: visible `PCIE_LC_CNTL7` contains only shifts through `LC_WAIT_FOR_LANES_IN_CONFIG`; its remaining shifts and all masks are outside the range.
- Long masks ending in `L` are intended C integer constants. Mechanical conversions that drop suffixes or narrow types could affect build warnings or expression typing on some configurations.
- Some fields are reserved, debug, strap, or error-injection controls. Accidentally using them in normal paths can alter link behavior or create artificial PCIe errors.
- This header does not define access permissions or write side effects. Consumers must still know which fields are read-only, sticky, write-one-to-clear, strap-derived, or safe to update.

## Unresolved Cross-Chunk References

- Lines before 29606 contain the beginning of `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK`, including most of its shift definitions.
- Lines after 31992 contain the rest of `PCIE_LC_CNTL7`, including additional shift definitions and the matching mask definitions for the visible fields.
- Neighbor chunks are needed to verify that VF13, VF14, VF15, and subsequent VF/register families remain complete and consistently generated.
- The matching `nbio_4_3_0_offset.h` chunk is needed to map these field macros to concrete register offsets and base indices.
- Runtime use sites in AMDGPU NBIO, PCIe, SR-IOV, AER, and link-management code are outside this header chunk, so field access direction and sequencing cannot be proven here.
- The generator or hardware register database that produced this header is not present in the chunk, so reserved-bit meanings, reset values, and access attributes remain external.
