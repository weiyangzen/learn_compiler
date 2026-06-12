# Chunk Research: chunk_db51888f73e0_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 48801-51472

## Scope

This chunk is generated AMD NBIO 2.3 register field metadata. It contains C preprocessor `#define` constants for bit shifts and masks, not executable code. The public surface is the macro namespace used by AMDGPU register access helpers to encode and decode NBIO PCI configuration and MSI-X table fields.

The chunk begins at the tail of the `BIF_CFG_DEV0_EPF0_VF28` virtual-function register block, covers complete `VF29` and `VF30` PCI configuration mask blocks, then starts the `nbio_nbif0_pciemsix_0_usb_MSIXTDEC` MSI-X table. It ends inside the `PCIEMSIX_VECT104_MSG_DATA` group.

## APIs and Macro Surface

- Lines 48801-48821 finish the `BIF_CFG_DEV0_EPF0_VF28_PCIE_ARI_*` groups: ARI enhanced capability list, ARI capability, and ARI control fields. These expose `CAP_ID`, `CAP_VER`, `NEXT_PTR`, ARI MFVC/ACS function group capability/enables, next function number, and function group fields.
- Lines 48824-49517 define the full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf29_bifcfgdecp` field masks for VF29. The block includes standard PCI config header fields, six BAR registers, subsystem/adapter ID, ROM base, capability pointer, interrupt/min-grant/max-latency fields, PCIe capability fields, MSI/MSI-X capability fields, vendor-specific enhanced capability fields, AER fields, ATS fields, and ARI fields.
- Lines 49520-50213 define the same complete surface for `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp`. The VF30 names and bit layouts mirror VF29 with the `BIF_CFG_DEV0_EPF0_VF30_` prefix.
- Lines 50216-51472 enter `addressBlock: nbio_nbif0_pciemsix_0_usb_MSIXTDEC`. MSI-X vector entries `PCIEMSIX_VECT0` through `PCIEMSIX_VECT103` are complete; each vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` groups. `PCIEMSIX_VECT104` is only partially present in this chunk.
- MSI-X vector field shape is uniform: low message address uses `MSG_ADDR_LO` at shift `0x2` with mask `0xFFFFFFFCL`, high address and message data are full 32-bit fields with mask `0xFFFFFFFFL`, and control exposes `MASK_BIT` at bit 0 with mask `0x00000001L`.

## Control Flow and Data Flow

There is no runtime control flow, function dispatch, or local data flow in this chunk. The effective flow is compile-time token expansion:

1. Driver code names a register and field through AMDGPU register helper macros.
2. Token concatenation resolves that request to symbols in this header, such as `BIF_CFG_DEV0_EPF0_VF30_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_VF30_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
3. The caller combines mask and shift constants with register values read from, or written to, MMIO/config-space registers.

The VF29 and VF30 blocks are generated repetitions. Any behavioral difference between those virtual functions is expected to come from companion address definitions or hardware routing, not from different mask layouts in this chunk.

## State Represented

The macros describe hardware-visible PCIe/NBIO state:

- PCI command/status state: I/O, memory, bus master, SERR, interrupt disable, readiness, capability list, parity, abort, and system-error flags.
- PCI identity and layout state: vendor/device ID, revision/class code, header/BIST, BARs, ROM base, subsystem IDs, capability pointers, and interrupt routing bytes.
- PCIe endpoint capability/control state: max payload/read request sizing, FLR capability/initiation, error-reporting enables/status, relaxed/no-snoop/extended-tag controls, link speed/width, ASPM, clock power management, common clocking, bandwidth notification, and second-generation device/link capability controls.
- MSI and MSI-X capability state: MSI enable/count, 64-bit address capability, per-vector masking capability, message address/data/mask/pending fields, MSI-X table/PBA descriptors, function mask, and MSI-X enable bits.
- Enhanced capability state: vendor-specific headers/data, AER uncorrected/corrected error status/mask/severity, AER control and header/TLP prefix logs, ATS capability/control, and ARI capability/control.
- USB MSI-X table state: per-vector destination address, message data payload, and vector mask bit for vectors visible in this chunk.

## Dependencies

This header section depends on companion NBIO 2.3 register address definitions and the AMDGPU register helper macros that consume `__SHIFT` and `_MASK` pairs. By itself it does not identify register offsets or perform reads/writes.

The bit meanings follow PCI/PCIe architectural capability layouts plus AMD-generated NBIO naming. Consumers must include this file through the correct ASIC-specific include path so the `BIF_CFG_DEV0_EPF0_VF*` and `PCIEMSIX_VECT*` names line up with matching address macros.

## Risks

- Boundary incompleteness: the chunk starts after most VF28 fields and only includes VF28 ARI tail definitions. A per-file summary must merge this with the previous chunk to avoid treating VF28 as ARI-only.
- End boundary incompleteness: line 51472 stops at `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA__SHIFT`; the matching `MSG_DATA_MASK` and vector 104 control fields are in the following lines/chunk.
- Generated repetition risk: VF29 and VF30 are large near-identical generated blocks. A single prefix or field typo would compile only if unused, or could silently target the wrong field if copied into driver logic.
- Register helper assumptions: callers generally require both `__SHIFT` and `_MASK` symbols for a field. Missing one half of a pair breaks token-concatenating helpers at compile time.
- Hardware semantic risk: masks such as `INITIATE_FLR`, AER status bits, MSI/MSI-X enable/function-mask bits, and vector mask bits have side effects when written through real hardware registers. Incorrect use can disrupt PCIe function reset, interrupt delivery, or error handling.
- Integer-width risk: many masks use `L` suffixes and include full-width values such as `0xFFFFFFFFL`. Consumers should keep register values in unsigned 32-bit types to avoid sign or width surprises on nonstandard compilation contexts.

## Unresolved Cross-Chunk References

- Earlier `BIF_CFG_DEV0_EPF0_VF28` config, PCIe, MSI/MSI-X, AER, ATS, and non-ARI fields are outside this chunk.
- Later `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA_MASK`, `PCIEMSIX_VECT104_CONTROL`, and subsequent MSI-X vector entries continue after line 51472.
- Address macros for every field named here are outside this `_sh_mask` slice and must be resolved in the matching NBIO 2.3 register offset/header files.
- Actual read/write call sites and helper macro definitions are outside this chunk, so register access ordering, locking, and runtime validation cannot be determined from these lines alone.
