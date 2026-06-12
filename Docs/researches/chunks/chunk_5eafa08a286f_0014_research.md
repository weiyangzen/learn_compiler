# Chunk Research: chunk_5eafa08a286f_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 31786-34220

## Scope

This chunk is part of a generated AMDGPU NBIO 2.3 ASIC register shift/mask header. It exports C preprocessor constants only; there are no functions, structs, enums, storage definitions, includes, or executable statements in this line range. The visible constants describe bit positions and bit masks for PCI/PCIe configuration-space style registers under `BIF_CFG_DEV0_EPF0_VF*`, covering virtual functions VF4 through VF8.

The chunk starts inside the tail of the VF4 block, contains complete VF5 and VF6 blocks, contains almost all of VF7, and ends shortly after the VF8 block begins.

## APIs And Exports

The public API surface is the set of `#define` macros consumed by other driver code that reads, writes, or composes NBIO/BIF configuration registers. Each register field is generally emitted as two macros:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset for the field.
- `<REGISTER>__<FIELD>_MASK`: pre-shifted mask for the field.

Visible macro families:

- `BIF_CFG_DEV0_EPF0_VF4_*`: 292 macros in this chunk. The VF4 portion starts at `LINK_CNTL2` mask tail lines 31786-31789, then continues with `LINK_STATUS2`, MSI/MSI-X capability fields, vendor-specific capability fields, Advanced Error Reporting fields, TLP/header logging fields, ATS fields, and ARI fields through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF5_*`: 614 macros. This is a complete visible address block beginning at line 32120, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF6_*`: 614 macros. This is a complete visible address block beginning at line 32816, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF7_*`: 614 macros. This is a complete visible address block beginning at line 33512, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF8_*`: 9 macros. The chunk opens the VF8 address block at line 34208 and includes `VENDOR_ID`, `DEVICE_ID`, and the first five `COMMAND` field shifts.

Register groups visible for full VF5/VF6/VF7 blocks include:

- Basic PCI header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, and latency grant fields.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers, and corresponding 64-bit variants; `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capability fields: vendor-specific capability header/scratch fields, Advanced Error Reporting capability and status/mask/severity fields, header log and TLP prefix log fields, ATS capability/control fields, and ARI capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Macros are grouped under comment headers naming each register.
2. Each register group lists `__SHIFT` macros first, followed by matching `_MASK` macros.
3. Full virtual-function blocks repeat the same register group order for VF5, VF6, and VF7.
4. The file-level include guard exists outside this chunk; this slice relies on that outer header context.

Driver code that includes this header will use these macros in its own control flow, typically by masking and shifting register values or by constructing write values. That consuming logic is not visible here.

## State And Data Model

The chunk has no mutable state. It models hardware state through constants:

- Single-bit fields use masks such as `0x0001L`, `0x0020L`, or `0x8000L`.
- Multi-bit fields use masks spanning contiguous bit ranges, such as `COMMAND` enable bits, PCIe payload/read-request sizes, link widths/speeds, OBFF encodings, error pointer fields, MSI/MSI-X table sizes, and capability-list pointers.
- 32-bit registers or logs often use `0xFFFFFFFFL`, including BARs, scratch registers, MSI masks/pending bits, AER header logs, and TLP prefix logs.
- The VF5/VF6/VF7 blocks are structurally identical in this chunk, implying a generated per-virtual-function register map where the VF number is encoded in the macro prefix rather than in a parameterized API.

The hardware-visible state described by these macros includes PCI command/status bits, PCIe link training/equalization state, MSI/MSI-X state, AER uncorrectable/correctable error state and masks, ECRC controls, ATS enablement, and ARI function-group controls.

## Dependencies

Visible dependencies are compile-time and convention-based:

- C preprocessor support for macro substitution.
- The outer include guard `_nbio_2_3_SH_MASK_HEADER`, defined near the top of the file outside this chunk.
- Companion register address headers are likely required by consumers, because this file provides only field shifts and masks, not register offsets. The corresponding address definitions are outside this chunk.
- Consumers must know the AMDGPU register access helpers and field helper idioms used elsewhere in the driver, such as masking with `_MASK` and shifting by `__SHIFT`. Those helpers are not defined here.
- The semantic meaning of fields depends on PCI/PCIe specifications and AMD NBIO/BIF hardware documentation; this generated header only encodes field positions.

No local header includes, external symbols, or type dependencies appear within lines 31786-34220.

## Risks And Edge Cases

- The chunk begins mid-register: lines 31786-31789 are only the mask tail for `BIF_CFG_DEV0_EPF0_VF4_LINK_CNTL2`; the associated comment and shift macros are in the previous chunk. A per-file merge must join this with the prior chunk to avoid presenting VF4 `LINK_CNTL2` as incomplete.
- The chunk ends mid-register: VF8 `COMMAND` begins at line 34215 but only shift macros through `MEM_WRITE_INVALIDATE_EN` are included by line 34220. The remaining VF8 `COMMAND` shifts and all masks continue in the next chunk.
- The generated macro names are very long and differ mainly by VF number or by `STATUS`/`MASK`/`SEVERITY`; copy/paste or generated-data drift would be hard to spot manually. Consumers rely on exact spelling.
- Several macros have repeated words by convention, such as `*_MASK_MASK`, because the field name itself contains `MASK`. This is intentional in generated register headers but can look suspicious to manual reviewers.
- Numeric literals use the `L` suffix. On kernel-supported C targets this is normal, but consumers should avoid assumptions about signedness beyond the intended bitmask use.
- Any mismatch between `_SHIFT` and `_MASK` values would silently produce incorrect field extraction or writes. This chunk is not self-validating.
- VF5/VF6/VF7 duplicate layouts suggest generated consistency, but the chunk does not prove that the matching register address offsets exist or that all VFs are implemented on every ASIC variant.

## Unresolved Cross-Chunk References

- VF4 begins before this line range. Earlier chunks should cover the start of the `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp` address block and all VF4 PCI/PCIe fields before the `LINK_CNTL2` mask tail seen here.
- VF4 `LINK_CNTL2` is split: this chunk contains only masks for `XMIT_MARGIN`, `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS`; prior lines contain the register header and the corresponding shift macros.
- VF8 continues after this line range. Later chunks should cover the remainder of `BIF_CFG_DEV0_EPF0_VF8_COMMAND`, its masks, and the rest of the VF8 register-map block.
- File-level include guard closure and any following address blocks are outside this chunk.
- The merged report should reconcile this `_sh_mask.h` file with companion address-offset headers and actual AMDGPU call sites if whole-file dependency analysis requires concrete users of these macros.
