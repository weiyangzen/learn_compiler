# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h/chunk-4e62a1b211a7-00001-of-00002_research.md` |
| 2 | 262144-470469 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h/chunk-4e62a1b211a7-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4e62a1b211a7-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`

**Purpose:** Hardware register offset header for AMD NBIO 7.4 PCIe/NBIF configuration spaces. The visible chunk is a generated-style list of `#define` constants mapping symbolic register names to byte offsets within several PCI configuration address blocks.

**Important symbols/configuration:**  
The file has an include guard `_nbio_7_4_OFFSET_HEADER` and no visible includes. It defines offsets for address blocks with base address `0x0`, including `cfgPSWUSCFG0_*`, physical endpoint/function blocks `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*`, switch/downstream block `cfgBIF_CFG_DEV0_SWDS0_*`, and virtual-function blocks `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through part of `VF15`. Covered register groups include standard PCI IDs/status/command, BARs, MSI/MSI-X, PCIe capabilities, AER, ACS/ATS/PASID/ARI/SR-IOV, 16GT PHY/link controls, lane equalization/margining, resize BAR, and AMD GPU IOV vendor-specific mailbox/framebuffer/scheduler registers.

**Dependencies:**  
This is pure preprocessor data: no types, functions, or direct source dependencies are visible. Consumers must supply the actual register access mechanism, address block selection, width handling, and bitfield definitions.

**Integration role:**  
These constants likely serve as ABI-sensitive hardware offsets for AMDGPU/NBIO code paths that read or write PCIe/NBIF configuration registers. The macro names encode the functional block and register identity, while the numeric value encodes the offset used by low-level MMIO/config-space helpers.

**Risks:**  
Offsets are untyped and do not encode register width, access permissions, or side effects. Several aliases intentionally share offsets, such as MSI 32-bit/64-bit layouts (`MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, `MSI_MASK_64` and `MSI_PENDING` at `0x00b0`), which can be misused if the active capability format is not known. The file is macro-heavy and globally named, so collisions or stale generated data would be hard to detect at compile time. The provided chunk ends mid-file after a bare `#`, so the closing include guard and remaining VF15+ content are not visible here.

**Study notes:**  
Read this as a hardware map, not executable logic. The repeated VF blocks are structurally similar and useful for comparing physical-function versus virtual-function exposure: VFs show a smaller capability set than PFs and omit many PF-only controls. For debugging register access, verify the selected address block first, then match the symbolic offset and expected access width before interpreting any value.

### Chunk 2: `chunk-4e62a1b211a7-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header for NBIO 7.4. It contains preprocessor constants mapping NBIO/BIF/RCC/SYSHUB/GDC/PCIe-related MMIO and config-space register names to numeric offsets, plus companion `_BASE_IDX` constants selecting the register aperture/index block.

Important visible symbols include generic indirect access registers such as `mmMM_INDEX`, `mmMM_DATA`, `mmMM_INDEX_HI`, `mmPCIE_INDEX`, `mmPCIE_DATA`, and `mmSYSHUB_INDEX/DATA`; BIOS scratch registers `mmBIOS_SCRATCH_0` through `mmBIOS_SCRATCH_15`; interrupt controls like `mmBIF_RLC_INTR_CNTL`, `mmBIF_VCE_INTR_CNTL`, `mmBIF_UVD_INTR_CNTL`, `mmBIF_INTR_CNTL`, `mmINTERRUPT_CNTL`, and `mmMAILBOX_INT_CNTL`; PCIe endpoint/downstream controls such as `mmEP_PCIE_CNTL`, `mmEP_PCIE_BUS_CNTL`, `mmEP_PCIE_LC_SPEED_CNTL`, `mmDN_PCIE_CNTL`, and `mmPCIE_ERR_CNTL`; and virtualization/mailbox/doorbell constants such as `mmRCC_IOV_FUNC_IDENTIFIER`, `mmBIF_DOORBELL_CNTL`, `mmDOORBELL_SELFRING_GPA_APER_*`, `mmMAILBOX_MSGBUF_*`, and `mmBIF_VMHV_MAILBOX`.

The file also enumerates repeated VF-specific register aliases for `VF0` through `VF15`. Each VF block repeats the same pattern: `MM_INDEX/MM_DATA/MM_INDEX_HI`, RCC error/config/doorbell/function identifier registers, BIF status/HDP flush/mailbox registers, and MSI-X table/PBA offsets (`GFXMSIX_VECT0..2_*`, `GFXMSIX_PBA`). The values are mostly identical across VF aliases, while the macro names encode the VF number for call-site clarity.

Dependencies are purely preprocessor-level: this header exports constants and does not include functions, types, or other headers in the visible chunk. It depends on inclusion context to use the `mm*` and `cfg*` names with AMDGPU register access helpers elsewhere. One guard is visible around `mmRCC_IOV_FUNC_IDENTIFIER`, suggesting this macro may be defined by another included register header and this file avoids redefinition.

Integration role: this header is ABI/binary-tooling-relevant because these offsets are the contract between driver code and GPU hardware register layout. Consumers likely use these macros to form MMIO register accesses, PCIe capability/config accesses, SR-IOV virtual function register operations, mailbox communication, interrupt setup, HDP flushes, doorbell apertures, and MSI-X programming for NBIO 7.4 hardware.

Risks: many offsets are duplicated intentionally across related aliases, so automated deduplication or renaming would be unsafe. `_BASE_IDX` values are as important as offsets; using the right offset with the wrong base index can target the wrong aperture. The chunk begins with `define cfgBIF...` without a leading `#`, which may be a chunk-boundary artifact or source issue; it should be verified in the full file before treating it as valid C preprocessor syntax. Register names marked `RESERVED` should not be assumed safe for general use without matching hardware documentation.

Study notes: read this as data, not logic. The address-block comments are the best guide to grouping: `SYSPFVFDEC`, `SYSDEC`, `BIFDEC1`, `BIFPFVFDEC1`, `BIFDEC2`, and `GDCDEC` indicate which hardware decoder/aperture owns the following offsets. For call-site analysis, search for a macro name rather than an offset value, because the same numeric offset can appear under multiple aliases and virtual-function namespaces.
