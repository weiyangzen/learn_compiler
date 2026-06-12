# Chunk Research: chunk_d10f2ba47600_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 4883-7316

## Scope and Role

This chunk is a generated AMD NBIO 6.1 shift/mask header segment. It contains preprocessor `#define` constants only: there are no functions, structs, enums, local variables, executable statements, or include directives in the requested range.

The visible API is a large set of globally named bitfield macros for NBIF/BIF PCI configuration registers. Within this line range there are 2,127 `#define` lines: 1,053 `__SHIFT` macros and 1,074 `_MASK` macros, grouped under 299 register comments. These macros describe how to extract, compose, or update bitfields in register values whose offsets live in companion generated offset headers.

## Visible APIs and Register Surface

- Lines 4883-5094 cover the tail and continuation of `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` masks. The chunk starts inside `HVVM_MBOX_DW1`, showing VF2-VF15 transmit-acknowledge and receive-valid mask bits. It then defines `HVVM_MBOX_DW2` PF handshake bits, GPUIOV context sizing/location/offset fields, total frame-buffer available/consumed fields, scheduler-offset fields, per-VF0 through per-VF15 frame-buffer size/offset fields, and raw scheduler dword masks for UVD, VCE, and GFX scheduler data dwords 0-8.
- Lines 5097-6183 define the complete `nbio_nbif_bif_cfg_dev0_swds_bifcfgdecp` address block's shift/mask API under the `BIF_CFG_DEV0_SWDS0_*` prefix. This is a switch/downstream-port-like PCIe configuration-space view with standard PCI header fields, bridge bus/window fields, interrupt bridge control, power-management capability fields, PCIe capability fields, device/link/slot capability-control-status groups, MSI fields, subsystem ID capability fields, vendor-specific capabilities, virtual-channel capabilities/resources, device serial number, AER fields, header/TLP-prefix logs, secondary PCIe capability fields, per-lane equalization controls for lanes 0-15, and ACS capability/control fields.
- Lines 6185-6836 define the complete `nbio_nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` block under `BIF_CFG_DEV0_EPF0_VF0_0_*`. This virtual-function config-space view includes vendor/device IDs, command/status, class/header/BIST fields, six BARs, adapter/ROM/capability/interrupt fields, PCIe capability fields, device/link capability-control-status pairs, MSI and MSI-X fields, vendor-specific capability fields, AER status/mask/severity/logging fields, ATS capability/control fields, and ARI capability/control fields.
- Lines 6839-7316 begin the `nbio_nbif_bif_cfg_dev0_epf0_vf1_bifcfgdecp` block under `BIF_CFG_DEV0_EPF0_VF1_0_*`. The visible portion mirrors the VF0 layout from IDs through MSI/MSI-X, vendor-specific fields, the AER enhanced capability header, and complete uncorrectable error status masks. It ends inside the `PCIE_UNCORR_ERR_MASK` shift definitions after `CPL_ABORT_ERR_MASK__SHIFT`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated declaration order, separated by register-name comments and `addressBlock` comments.

The implicit use flow is compile-time constant selection. Driver code includes this header, reads or constructs a register value from an address/index macro in a matching offset header, then applies these `__SHIFT` and `_MASK` constants to isolate or update bitfields. Typical operations are `field = (value & FIELD_MASK) >> FIELD__SHIFT` and read-modify-write sequences that clear `FIELD_MASK` and OR in a shifted value.

## State and Data Model

- The chunk models hardware register bit layouts, not software-owned mutable state.
- Every macro has global preprocessor scope. Register identity is encoded into the macro name, while the final name component encodes the field and whether the constant is a shift or mask.
- GPUIOV state modeled here includes mailbox-valid/acknowledge state for PF/VF communication, context table sizing/location, total frame-buffer accounting, per-VF frame-buffer size/offset allocations, and scheduler payload dwords for UVD, VCE, and GFX scheduler contexts.
- `BIF_CFG_DEV0_SWDS0_*` models a PCIe downstream/switch configuration surface: bridge command/status, bus numbering, IO/memory/prefetch windows, device/link/slot control, MSI, VC resources, AER, link equalization, and ACS policy bits.
- `BIF_CFG_DEV0_EPF0_VF0_0_*` and `BIF_CFG_DEV0_EPF0_VF1_0_*` model SR-IOV virtual-function PCI config-space bit layouts. The VF0 block is complete in this chunk; the VF1 block is partial and continues beyond the requested range.
- PCI configuration fields of 8, 16, and 32 bits are represented as masks over the containing register value. Many fields are one-bit enables/statuses, while others are multi-bit encodings such as class codes, BAR address bits, max payload/request sizes, link speed/width, MSI vector counts, MSI-X table offsets, AER masks, and ARI function group fields.
- Full-register payload fields use a shift of `0x0` and mask `0xFFFFFFFFL`, for example GPUIOV scheduler dwords, scratch/vendor-specific fields, AER header logs, and TLP prefix logs.

## Dependencies

- Correct use depends on companion generated offset/address headers for NBIO 6.1. This file describes bit positions only; it does not provide register addresses.
- Consumers depend on AMDGPU/NBIO register access helpers that choose the correct access path for PCI config space, NBIF, endpoint-function, virtual-function, or downstream-port registers.
- The surrounding AMDGPU driver code supplies sequencing for mailbox handshakes, frame-buffer partitioning, scheduler context setup, PCIe link configuration, MSI/MSI-X programming, AER status handling, ATS/ARI programming, ACS policy, and lane equalization.
- PCI/PCIe architectural definitions are implicit dependencies. The names map closely to standard PCI command/status, PCIe capability, MSI/MSI-X, AER, VC, ACS, ATS, and ARI fields, but this generated header does not document access width, reset values, read/write permissions, write-one-to-clear behavior, or side effects.
- The file-level include guard, license, and adjacent generated blocks are outside the local semantic scope of this chunk.

## Risks and Invariants

- Boundary risk: line 4883 starts in the middle of `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`, so the matching register comment, shift definitions, and VF0-VF2 leading fields are in the previous chunk.
- Boundary risk: line 7316 ends in the middle of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`; remaining shift definitions, all mask definitions for that register, and later VF1 AER/capability groups are in the next chunk.
- Shift/mask constants must be used as pairs from the same field. Mixing a `VF0` shift with a `VF1` mask, or a SWDS0 field with an EPF0 VF field, can compile cleanly while targeting the wrong bits.
- Several field names imply side effects when written through their actual registers, especially mailbox acknowledge/valid bits, PCI command enables, MSI/MSI-X enables and masks, AER status bits, ATS/ARI controls, VC resource controls, ACS controls, and link/equalization controls. This header does not encode those semantics.
- Repetition is a key invariant. GPUIOV VF0-VF15 frame-buffer fields all use size at bits 15:0 and offset at bits 31:16. UVD/VCE/GFX scheduler dwords all expose full 32-bit payload masks. VF0 and VF1 config-space fields are highly parallel, with identical field positions in the visible shared groups.
- PCI capability fields intentionally pack multiple subfields into the same 16-bit or 32-bit register. Scripts should not treat adjacent masks sharing a register prefix as independent storage locations without preserving field widths and shifts.
- Numeric masks use `L` suffixes. Consumers or generators that reinterpret them in narrower signed types risk truncation or sign-related warnings for high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `HVVM_MBOX_DW1`, including its register comment and the initial VF/PF shift and mask fields that precede line 4883.
- The next chunk is needed to complete `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` and the rest of the VF1 config-space shift/mask definitions.
- Earlier and later chunks are needed to verify whether EPF0 VF2-VF15 blocks repeat the same VF0/VF1 field layout and to compare EPF1 GPUIOV fields against their offset/address definitions.
- Matching NBIO 6.1 offset headers are required to bind these bit layouts to register addresses or register indices.
- Runtime AMDGPU call sites are required to resolve access widths, sequencing, side effects, polling requirements, and which of these fields are actively used on supported ASICs.
