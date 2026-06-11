## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 6.1 BIF/PCIe configuration space. It defines `#define` constants only: field `__SHIFT` values and corresponding `_MASK` values for selected PCI/PCIe registers on `DEV0_EPF0` virtual functions.

Important visible symbol families:

- `BIF_CFG_DEV0_EPF0_VF4_1_*`: tail of VF4 definitions, covering PCIe device/link capability/control/status, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI fields.
- `BIF_CFG_DEV0_EPF0_VF5_1_*` and `BIF_CFG_DEV0_EPF0_VF6_1_*`: full repeated blocks visible from standard PCI config header fields through PCIe extended capabilities.
- `BIF_CFG_DEV0_EPF0_VF7_1_*`: starts another repeated VF block and is cut off at `PCIE_ATS_ENH_CAP_LIST`.
- Field categories include conventional PCI IDs/status/command/BARs, PCIe capability and link registers, MSI/MSI-X layout, AER uncorrectable/correctable status/mask/severity/header logs, ATS controls, and ARI controls.

There are no functions, types, includes, or runtime logic in this chunk. Its dependencies are implicit: consumers need the companion register address definitions and AMDGPU register access helpers elsewhere. This file supplies the bit encodings used when callers extract, set, clear, or compose register values.

Integration-wise, this header is ABI/hardware-contract material. The constants describe exact bit positions for NBIO PCIe config register fields and are meant to be included by low-level AMDGPU code that programs SR-IOV virtual-function PCIe behavior, error reporting, link state, interrupts, ATS, and ARI.

Risks and cautions:

- The chunk starts mid-definition and ends truncated, so it is only a partial view of the file.
- The repeated VF blocks are nearly identical; copy/paste or generator drift would be hard to spot manually.
- Many masks are 16-bit PCI config fields while others are 32-bit extended capability fields; using the wrong register width would corrupt adjacent fields.
- Reserved fields are explicitly masked in several places and should not be repurposed without hardware documentation.
- Manual edits are high risk because these constants must match silicon/register specs exactly.

Study notes: treat each macro pair as `value = (reg & MASK) >> SHIFT`; when writing, clear with `~MASK` and shift the new field value by `SHIFT`. The VF number is encoded in the macro prefix, while the field layout remains stable across VF5/VF6 and mostly VF7 in the visible portion.
