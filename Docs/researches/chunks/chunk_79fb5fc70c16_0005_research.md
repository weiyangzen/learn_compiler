# Chunk Research: chunk_79fb5fc70c16_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 9900-12288

## Scope

This chunk is a generated AMD NBIO 7.9.0 register shift/mask header segment. It contains only C preprocessor `#define` constants and register-name comments; it defines no functions, structs, enums, storage, includes, or executable statements.

The range starts inside the `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` definition, continues through EPF0 PCIe SR-IOV, data-link-feature, 16 GT/s and 32 GT/s link, lane equalization, lane margining, and GPUIOV vendor-specific registers, then switches at `addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` to EPF1 PCI configuration-space field masks. It ends inside `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY`.

Major visible areas:

- EPF0 SR-IOV capability fields for VF device ID, supported/system page sizes, VF BAR base addresses, and VF migration-state array offset.
- EPF0 PCIe extended capability list headers and link feature/status groups for DLF, 16 GT/s PHY/link status, 16-lane equalization presets, margining control/status per lane, and 32 GT/s link status.
- EPF0 GPUIOV vendor-specific capability fields: VSEC header, SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox bits, context and framebuffer partition fields, per-VF framebuffer size/offset entries, offset registers, scheduler scratch DWORDs for UVD and GFX instances, and engine interrupt enable/status masks.
- EPF1 PCI config header and capability fields: vendor/device IDs, command/status, class/revision/header/BIST fields, BARs, ROM and capability pointers, power-management and PCIe capabilities, MSI/MSI-X, vendor-specific capability fields, and the beginning of Advanced Error Reporting uncorrectable error status/mask/severity fields.

## APIs And Macro Surface

The public surface is macro-only. Field constants use the generated AMD register convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these field constants with matching register offsets from sibling NBIO 7.9.0 offset/address headers, then use AMDGPU register helpers or local bitfield operations to compose, update, and extract register values.

Visible EPF0 macro families include:

- `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_*`: SR-IOV VF identifiers, page-size registers, VF BAR base address fields, and VF migration-state array BIR/offset fields.
- `BIF_CFG_DEV0_EPF0_0_*DLF*`, `*_PCIE_PHY_16GT_*`, `*_LINK_*_16GT`, and `*_LINK_*_32GT`: extended capability list IDs, versions, next pointers, link status bits, parity mismatch status, and link equalization request/completion signals.
- `BIF_CFG_DEV0_EPF0_0_LANE_[0-15]_EQUALIZATION_CNTL_16GT`: repeated downstream/upstream 16 GT/s transmit preset fields for all 16 lanes.
- `BIF_CFG_DEV0_EPF0_0_LANE_[0-15]_MARGINING_LANE_{CNTL,STATUS}`: repeated receiver-number, margin-type, usage-model, and payload fields for all 16 lanes.
- `BIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV*`: GPUIOV VSEC header, mailbox, context, framebuffer accounting, VF framebuffer allocation, scheduler, and engine interrupt fields.

Visible EPF1 macro families include:

- `BIF_CFG_DEV0_EPF1_0_{VENDOR_ID,DEVICE_ID,COMMAND,STATUS,...}`: conventional PCI config-space header fields.
- `BIF_CFG_DEV0_EPF1_0_{PMI,PCIE}_*`: power-management and PCIe capability-list, device, link, and secondary capability fields.
- `BIF_CFG_DEV0_EPF1_0_MSI*` and `BIF_CFG_DEV0_EPF1_0_MSIX*`: MSI/MSI-X control, address, data, mask, pending, table, and PBA fields.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC*`: generic VSEC list/header and scratch fields.
- `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_{STATUS,MASK,SEVERITY}`: AER uncorrectable error status, mask, and severity fields for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned TLP egress blocked conditions.

## Control Flow

There is no runtime control flow in this chunk. All behavior is implied by hardware register naming and by external driver code that reads or writes these fields.

The visible programming flows are:

- SR-IOV setup code can discover or program VF counts and layout using previous adjacent fields, then use this chunk's VF device ID, VF BAR base address, supported/system page size, and migration-state offset masks.
- PCIe link-management code can read data-link feature status, 16 GT/s and 32 GT/s link equalization completion/request bits, parity mismatch status, per-lane 16 GT/s equalization presets, and lane margining ready/status fields.
- GPUIOV virtualization code can coordinate PF/VF state through HVVM mailbox transfer-acknowledge and receive-valid bits, allocate or report framebuffer slices per VF, publish context/region information, toggle P2P-over-XGMI enables, and monitor command-complete/hang/FLR/vm-busy interrupt state per engine group.
- EPF1 enumeration and configuration code can use the header, BAR, PM, PCIe, MSI, MSI-X, and VSEC masks to expose or configure a second endpoint function.
- AER handling code can classify uncorrectable PCIe errors by reading status, suppressing selected reports through mask bits, and assigning fatal/nonfatal treatment through severity bits. The severity register is only partially visible in this chunk.

## State Represented

The chunk models bit-level state for two address areas:

- EPF0 virtualization and link state: SR-IOV VF BAR/page/migration metadata, data-link feature support/valid flags, PCIe 16 GT/s and 32 GT/s equalization state, per-lane transmit presets, and lane margining control/status payloads.
- EPF0 GPUIOV state: VSEC list/header metadata, SR-IOV shadow state, GPUIOV interrupt enable/status bits, reset control, mailbox transfer/receive-valid bits for VF0-VF30 and PF, context size/location/offset, total framebuffer available/consumed, framebuffer region counts, P2P-over-XGMI enables, per-VF framebuffer allocation, scheduler DWORD payloads, and per-engine interrupt enable/status bits for command completion, self-recovered hangs, FLR-needed hangs, and VM-busy transitions.
- EPF1 PCI config state: identity, command enables, status flags, class code, BAR address fields, ROM enable/base, capability pointers, interrupt routing, PM capability/status/control, PCIe device/link capability and control/status fields, MSI/MSI-X state, VSEC scratch fields, and AER uncorrectable error status/mask/severity bits.

Many masks cover whole 16-bit or 32-bit fields, while capability headers split standard PCIe fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR`. Repeated lane, VF, UVD, GFX, ENGA, and ENGB groups are mechanically indexed in the macro names rather than represented as arrays.

## Dependencies

This header fragment depends on the generated AMD ASIC register ecosystem:

- Matching NBIO 7.9.0 offset/address definitions are required to turn these field masks into actual MMIO or config-space accesses.
- Consumer code must use the same generated naming convention and bitfield helpers to combine masks and shifts correctly.
- Correct semantics depend on the NBIO 7.9.0 hardware specification and the generator inputs that produced this `*_sh_mask.h` file and the corresponding offset header.
- Adjacent chunks are required to complete the partial registers at the start and end of this range and to understand the immediately preceding EPF0 SR-IOV fields.

No local type, function, include, or global data dependency is introduced by this chunk itself.

## Risks

- The line range starts at the first `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` `#define`, while the register comment is on line 9899 outside this chunk. A merged report should not treat that register as missing its header.
- The line range ends after only one shift definition for `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY`; the remaining severity shifts and all severity masks are in the next chunk.
- Several fields likely have write-sensitive semantics that the header cannot encode: `_STATUS`, `_MASK`, `_INTR_ENABLE`, `_INTR_STATUS`, `_RESET_CONTROL`, mailbox valid/ack bits, and AER status bits may be read-only, write-one-to-clear, self-clearing, or firmware-owned depending on hardware documentation.
- GPUIOV fields expose virtualization controls for reset, mailbox handshakes, per-VF framebuffer allocation, P2P-over-XGMI, and engine hang/FLR notifications. Misprogramming these fields could affect VF isolation, reset behavior, interrupt routing, or guest-visible resource accounting.
- Repeated lane, VF, UVD, GFX, ENGA, and ENGB macro blocks are highly mechanical. A generator or copy/paste mismatch would compile cleanly but could map a field to the wrong bit for one lane, VF, or engine group.
- Full-width `0xFFFFFFFFL` masks appear alongside narrower 16-bit masks. Consumers must use the correct register access width and preserve reserved bits where required.
- This header gives bit positions only, not legal encodings. Multi-bit fields such as page sizes, BAR bases, margin types, payloads, capability pointers, link widths/speeds, framebuffer sizes/offsets, and AER severity policy need external specification or consumer-side validation.
- EPF0 and EPF1 fields share similar PCIe capability names with different prefixes. Accidental use of an EPF0 mask with an EPF1 offset, or the reverse, would not be caught by the C preprocessor.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the EPF0 SR-IOV capability fields immediately before `VF_DEVICE_ID`, including VF counts, first VF offset, VF stride, and the missing register comment for `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID`.
- Previous chunk: needed to determine the complete SR-IOV setup context leading into the VF BAR/page-size and migration-state definitions visible here.
- Next chunk: needed to complete `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY` and any subsequent EPF1 AER corrected-error, root-error, or extended capability fields.
- Adjacent generated offset headers: needed to map `BIF_CFG_DEV0_EPF0_0_*` and `BIF_CFG_DEV0_EPF1_0_*` masks to register addresses and to confirm access width.
- External AMDGPU NBIO/virtualization consumers: needed to establish which GPUIOV mailbox, reset, framebuffer, scheduler, and interrupt fields are actively used by the driver or firmware interface.
