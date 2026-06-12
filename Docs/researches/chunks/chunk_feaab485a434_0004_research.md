# Chunk Research: chunk_feaab485a434_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 7382-9812

## Scope

This chunk is part of AMDGPU NBIO 7.7.0's generated offset header. It contains only C preprocessor constants and address-block comments; there are no functions, structs, enums, conditionals, storage definitions, or direct MMIO accesses.

The range starts inside the existing `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block, at the `DEV0_EPF0` PCIe multicast capability registers. It then covers complete config-space offset blocks for `DEV0_EPF1` through `DEV0_EPF7`, and ends at the first visible part of the next block, `DEV1_EPF0`, after `regBIF_CFG_DEV1_EPF0_0_CAP_PTR`.

Visible chunk content:

- 2,431 source lines.
- 2,399 `#define` lines.
- 1,200 register-offset macros and 1,199 matching `_BASE_IDX` macros.
- 16 comment lines, all address-block/base-address comments for blocks that begin inside the chunk.

## APIs And Data Defined

The public API surface is a generated macro namespace for NBIO PCI/BIF configuration-space register offsets. Each visible register normally has:

- `regBIF_CFG_...` defining a DWORD register offset.
- `regBIF_CFG_..._BASE_IDX` defining the register aperture/base index, consistently `5` throughout this chunk.

The chunk defines or continues these macro groups:

- `DEV0_EPF0`, lines 7382-7761: tail of endpoint/function 0. This begins at PCIe multicast capability/control/address/receive/block registers, then exposes LTR, ARI, SR-IOV, data link feature, 16 GT/s PHY, lane equalization, margining, VF resizable BAR, and a large GPU IOV vendor-specific region. The GPU IOV region includes SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox words, context/FB/region fields, P2P-over-XGMI enable, per-VF frame-buffer registers, and scheduler-specific words for GFX, MMHUB, IH, VCE, UVD, VCN, jpeg, video, and UVD scheduler variants.
- `DEV0_EPF1`, lines 7764-8277, base address `0x10141000`: complete endpoint/function 1 block. It includes standard PCI config header registers, vendor/PMI/MSI/MSI-X capabilities, PCIe capability and link/device controls, vendor-specific capability, AER, BAR capability/control registers, power budget, DPA, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data link feature, 16 GT/s PHY, lane equalization, margining, and VF resizable BAR registers.
- `DEV0_EPF2` through `DEV0_EPF7`, lines 8280-9765, base addresses `0x10142000` through `0x10147000`: six complete sibling endpoint/function blocks. These are smaller than `EPF1` and share a repeated layout: standard PCI config header, vendor/PMI/MSI/MSI-X, vendor-specific enhanced capability, AER, BAR, power budget, DPA, ACS, PASID, and ARI registers.
- `DEV1_EPF0`, lines 9768-9812, base address `0x10148000`: the start of the next device/function block. The visible portion includes standard PCI config header fields through `CAP_PTR`; the `_BASE_IDX` companion for `CAP_PTR` is just outside the chunk at line 9813.

Many symbolic register names intentionally alias the same DWORD offset because they represent different fields inside the same PCI config dword. Examples visible in the range include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `REVISION_ID`/`PROG_INTERFACE`/`SUB_CLASS`/`BASE_CLASS`, `MSI_CAP_LIST`/`MSI_MSG_CNTL`, capability/control or status/control pairs, and per-lane grouped equalization or DPA allocation registers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which mirrors PCI config-space register layout and generated address-block sequencing.

Consumer control flow lives in AMDGPU code that includes this offset header, selects a register macro, combines it with the matching `*_BASE_IDX`, and performs register reads or writes through the driver's MMIO/register-access helpers. Any semantic branching, polling, link training, SR-IOV setup, error handling, or BAR programming is outside this header.

## State And Side Effects

The header stores no state and has no side effects at preprocessing time beyond defining macro names. The constants describe hardware state locations:

- PCI config identity and command/status fields.
- BAR and ROM base-address registers.
- Power management, MSI/MSI-X, PCIe link/device, AER, ACS, ATS, PASID, ARI, SR-IOV, LTR, and multicast capability spaces.
- DEV0 EPF0/EPF1-specific high-speed link, lane equalization, margining, VF BAR resize, and GPU IOV/vendor-specific regions.

Actual state changes occur only when consumers write the corresponding registers. Because these offsets describe PCIe configuration and virtualization control surfaces, writes by consumers may affect enumeration, interrupt routing, virtual function exposure, BAR sizing, link behavior, power state, error reporting, or GPU IOV scheduling.

## Dependencies

This chunk depends on the surrounding generated header structure:

- The include guard `_nbio_7_7_0_OFFSET_HEADER` is declared near the top of the file, outside this chunk.
- Address-block comments and base addresses provide the hardware-aperture context for each macro group.
- Field shifts and masks are not defined here; users normally pair this offset header with the matching NBIO 7.7.0 shift/mask header for bit-level operations.
- Register-access helper macros in AMDGPU/NBIO code are expected to know how to interpret `BASE_IDX == 5`.

The chunk is also structurally dependent on adjacent chunks:

- Lines before 7382 contain the beginning of the `DEV0_EPF0` block, including standard header and earlier PCIe capabilities.
- Lines after 9812 continue `DEV1_EPF0`, starting with `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX`.

## Risks And Invariants

Important invariants visible in this chunk:

- Every visible `_BASE_IDX` value is `5`.
- Complete blocks generally advance by `0x400` in register-offset space between adjacent `DEV0_EPF*` instances: `EPF1` starts at `0x10400`, `EPF2` at `0x10800`, through `EPF7` at `0x11c00`; `DEV1_EPF0` starts at `0x12000`.
- Register names with the same offset are not duplicate mistakes by themselves; they usually identify different bitfields or PCI config subfields within one dword.
- The chunk has one expected boundary asymmetry: `regBIF_CFG_DEV1_EPF0_0_CAP_PTR` is visible at line 9812, while its `_BASE_IDX` macro is in the following chunk.

Risks for maintainers or generators:

- Manual edits can silently break token-pasting consumers because these macros are namespaced by exact generated identifiers.
- Treating same-offset symbols as duplicate definitions to remove would corrupt field-level naming for packed PCI config dwords.
- Moving a register without its `_BASE_IDX` companion can break call sites that require both offset and base index.
- Misinterpreting `reg...` offsets as byte offsets instead of the generated register-index convention can lead to incorrect MMIO/config-space access.
- The chunk exposes sensitive PCIe/SR-IOV/GPU IOV control registers; incorrect writes in consumer code could alter VF provisioning, BAR layout, interrupt delivery, or link/error reporting behavior.

## Unresolved Cross-Chunk References

- The `DEV0_EPF0` address-block header, base address, standard PCI config header, and early capability definitions are before line 7382.
- The `DEV0_EPF0` ATS/PASID definitions immediately before the chunk explain why line 7382 begins with multicast capability registers rather than a new block.
- The full `DEV1_EPF0` block continues after line 9812, including the missing `CAP_PTR_BASE_IDX` pair and the remainder of its PCI capability definitions.
- Semantic register field meanings require the matching shift/mask header and the AMDGPU NBIO register-access code that consumes these generated offsets.
