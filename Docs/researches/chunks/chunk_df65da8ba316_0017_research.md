# Chunk Research: chunk_df65da8ba316_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 39111-41540

## Scope

This chunk is a middle slice of the generated NBIO 7.4 shift/mask header. It contains C preprocessor constants for bit positions and bit masks in PCIe configuration-space registers for SR-IOV virtual functions under `BIF_CFG_DEV0_EPF0`.

The range starts inside the `BIF_CFG_DEV0_EPF0_VF11_0_LINK_CNTL2` field list, then covers the rest of VF11's visible PCIe capability and extended capability fields. It includes complete address blocks for `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`, `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`, and `nbio_nbif0_bif_cfg_dev0_epf0_vf14_bifcfgdecp`, and ends near the start of `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp` after the first few `VF15_0_STATUS` shift definitions.

The content is data-only. There are no functions, structs, enums, inline helpers, branches, loops, storage definitions, or executable statements.

## APIs And Data Defined

- The public API surface is a dense set of `#define` constants named `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the field's bit offset within its register. Each `_MASK` macro gives the field bit mask, usually with an `L` suffix.
- The chunk defines field metadata for VF11, VF12, VF13, VF14, and the beginning of VF15. The complete VF blocks visible here repeat the same PCI/PCIe configuration shape with only the VF number in the macro prefix changing.
- Standard PCI configuration header fields for VF12-VF14 include vendor/device IDs, command and status bits, revision and class-code bytes, cache-line and latency fields, header/BIST fields, BARs, adapter ID, ROM BAR, capability pointer, interrupt line, and interrupt pin.
- PCIe capability fields include capability list header, `PCIE_CAP`, device capabilities/control/status, link capabilities/control/status, device capability/control/status 2, link capability/control/status 2, and slot capability/control/status 2. These expose fields such as payload size, phantom functions, extended tags, error enables, relax/no-snoop controls, link speed/width, ASPM, read completion boundary, retrain link, common clock, link bandwidth management, completion timeout, atomic op controls, LTR/OBFF, equalization, and compliance controls.
- MSI and MSI-X fields include capability list headers, MSI enable and multi-message controls, 64-bit support and per-vector masking capability, MSI address/data/mask/pending registers, MSI-X table size/function mask/enable bits, and table/PBA BIR plus offset fields.
- Vendor-specific capability fields include enhanced capability list header fields, VSEC ID/revision/length, and two scratch registers.
- Advanced Error Reporting fields include enhanced capability list headers, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs. The error fields cover DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic op egress blocked, and TLP prefix blocked conditions.
- ATS and ARI extended capability fields include capability list headers, ATS queue depth/page-aligned/global-invalidate support, ATS STU and ATC enable, ARI MFVC/ACS function group capability and enable bits, next function number, and function group selection.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by other C code at compile time when building register access expressions, field extraction, or register update values.

The usual consuming flow is:

1. A NBIO implementation includes the generated offset and shift/mask headers for `nbio_7_4`.
2. Register access macros identify a register, while token-pasted field helpers identify the matching `__SHIFT` and `_MASK` constants from this file.
3. Callers read a PCIe/NBIO register value, isolate a field with the mask, shift it to or from bit zero, and then optionally write the modified value back.
4. The resulting hardware behavior is determined outside this file by the NBIO, PCIe, SR-IOV, interrupt, or error-handling code that uses the constants.

Because this is a generated field-definition header, a wrong value affects control flow indirectly: consumers may branch on the wrong status bit, enable the wrong control bit, program an invalid capability field, or clear/mask the wrong error source.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state fields in virtual-function PCI configuration and PCIe capability registers.
- Consumer-visible state includes VF command/status enablement, BAR interpretation, capability-list navigation, PCIe device/link configuration, MSI/MSI-X interrupt setup, AER status and masking, TLP header/prefix error logs, ATS translation-cache enablement, and ARI function-group controls.
- Many fields are write-sensitive hardware controls or write-one-to-clear style status bits in PCIe/AER contexts. The header does not encode access permissions, reset values, or side effects; those must come from the hardware specification and consuming code.
- The repeated VF prefixes are semantically significant. A `VF12` mask with the same numeric value as a `VF14` mask still belongs to a different virtual-function configuration aperture when paired with the matching offset macros.

## Dependencies

- This file depends on the generated NBIO 7.4 register naming contract used throughout AMDGPU. Consumers expect exact macro spelling and suffix conventions for token pasting.
- The matching offset header for this IP, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`, supplies register offsets for the `BIF_CFG_DEV0_EPF0_VF*_0_*` registers. This shift/mask header only defines bit layout within those registers.
- Register access code in the AMDGPU NBIO, PCIe, SR-IOV, interrupt, and error-reporting paths supplies the actual MMIO/config-space read-modify-write helpers. This chunk does not identify a concrete helper by itself.
- The bit definitions follow PCI/PCIe capability layouts for common configuration, MSI/MSI-X, AER, ATS, and ARI capabilities, plus AMD/vendor-specific VSEC scratch fields.
- Neighbor chunks are required to recover complete generated groups for VF11 before line 39111 and VF15 after line 41540.

## Risks And Invariants

- Exact generated values are the primary invariant. A one-bit shift or mask drift can silently corrupt PCIe capability programming or status decoding.
- Macro names are part of the API. Token-pasting users require the `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT` and `...__<FIELD>_MASK` spellings to remain exact.
- The chunk starts mid-register: only four `VF11_0_LINK_CNTL2` mask definitions are visible here, while their corresponding shifts and earlier fields are outside the range. A chunk-local completeness check must not report those as malformed without considering the previous chunk.
- The chunk ends mid-register in `VF15_0_STATUS`: only the first status shifts through `MASTER_DATA_PARITY_ERROR__SHIFT` are visible. The remaining shifts and all masks for that register are outside the range.
- VF12, VF13, and VF14 blocks are highly repetitive. Copying a line between blocks without updating the VF number would compile but expose a misleading symbolic API to consumers.
- Repeated numeric masks across VF instances are expected. Duplicate values are not evidence of aliasing bugs because the register instance is encoded in the macro name and in the corresponding offset header.
- Some masks cover reserved or full-register fields such as slot capability/control/status reserved fields and scratch/TLP log payloads. Consumers must avoid treating reserved masks as permission to write arbitrary bits unless the hardware contract allows it.
- AER status, mask, and severity registers share very similar field names and bit positions. Mixing the `STATUS`, `MASK`, and `SEVERITY` macro families can produce code that compiles while changing error reporting behavior.
- Capability-list `NEXT_PTR` and enhanced-capability `NEXT_PTR` fields have different widths and positions. Generic capability walking code must use the matching field macros for normal versus extended capability headers.

## Unresolved Cross-Chunk References

- The beginning of the VF11 `LINK_CNTL2` definition and any prior VF11 registers are outside this chunk. The visible `XMIT_MARGIN`, `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS` masks need the previous chunk for their shift definitions and full context.
- The rest of the VF15 `STATUS` register and the remainder of the VF15 configuration block are outside this chunk.
- Register offsets, base indices, and address-block placement are not present in this shift/mask header slice; they must be resolved from the matching NBIO 7.4 offset header and adjacent generated chunks.
- Access semantics such as read-only, read-write, write-one-to-clear, sticky status, and reset values are not encoded here.
- The actual AMDGPU code paths that use these macros are outside the chunk, so specific runtime call chains for VF PCIe setup, MSI/MSI-X programming, AER handling, ATS, and ARI control remain unresolved.
