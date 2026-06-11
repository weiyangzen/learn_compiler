## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Partial generated AMDGPU NBIO register field header. This chunk consists entirely of preprocessor constants defining bit shifts and masks for NBIO/PCIe configuration registers, not executable logic. The visible region covers the tail of `BIF_CFG_DEV2_RC1` definitions and a large `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block for `BIF_CFG_DEV0_EPF0_1`.

Important symbols are register-field macros following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The fields describe PCI/PCIe configuration-space capabilities and controls: vendor/device IDs, command/status, BARs, power management, PCIe device/link caps and controls, MSI/MSI-X, vendor-specific capabilities, VC resources, AER error status/mask/severity, ATS/PRI/PASID, multicast, LTR, ARI, SR-IOV, resizable BAR/VF BAR, PCIe 8GT/16GT equalization, lane margining, ACS, DLF, and GPUIOV vendor-specific state.

Dependencies are implicit: consumers must include this header alongside the corresponding address header that defines register offsets. Driver code can then compose masked register reads/writes using these constants. The `L` suffix on masks makes them long integer constants, matching the style of AMD ASIC register headers.

Integration role: this file is ABI/binary-tooling-relevant because it encodes hardware register layouts. Incorrect shifts or masks would cause the DRM AMDGPU driver to read or modify wrong bits in PCIe/NBIO configuration space, affecting link training, error reporting, virtualization, BAR sizing, interrupts, and power management.

Risks and caveats:

- The chunk begins mid-token with `efine`, so the first visible line is not self-contained.
- Definitions are highly repetitive across lanes `0..15`; copy-generation errors would be hard to spot manually.
- Many fields are enable/control bits for PCIe, ACS, ATS, PASID, SR-IOV, and GPUIOV. Misuse by callers can alter isolation, DMA translation, virtual function exposure, or interrupt behavior.
- Reserved fields such as `LINK_CAP_16GT__RESERVED_MASK 0xFFFFFFFFL` should not be treated as writable capability bits without hardware documentation.
- The header provides only constants; semantics such as read/write access, reset values, side effects, and ordering requirements are not visible here.

Study notes: read this as a hardware schema. Pair each `*_MASK` with its matching `*_SHIFT`; do not assume field width from names alone. Lane equalization and margining sections are template-like per-lane blocks, while capability-list macros map PCIe extended capability headers with `CAP_ID`, `CAP_VER`, and `NEXT_PTR`. For driver investigation, search call sites for the register prefix rather than individual field names, since these masks are usually consumed through helper macros for register updates.
