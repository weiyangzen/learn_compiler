## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a register-field definition header for AMD NBIO 2.3 PCIe/BIF configuration space. It contributes only preprocessor constants: `__SHIFT` and `__MASK` macros for bitfield extraction/insertion. The chunk starts mid-definition, so the first token is incomplete and should be treated as a chunk-boundary artifact.

Purpose and structure:
- Encodes hardware ABI for `BIF_CFG_DEV0_EPF0_*` and later `BIF_CFG_DEV0_EPF1_*` registers.
- Uses a consistent naming scheme: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`.
- Comments mark logical register groups and address blocks, including a transition into `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`.

Important visible symbol groups:
- `EPF0` PCIe capability and extended-capability fields:
  - DPA/DLF/LTR/ARI/ACS/ATS/PASID/PRI/Page Request/Multicast/SR-IOV/TPH capability headers and controls.
  - Link-management fields such as `PCIE_LINK_CNTL3`, `LINK_STATUS_16GT`, and per-lane equalization control for lanes `0..15`, including 16GT variants.
  - Lane margining capability/status/control for lanes `0..15`.
  - VF resize BAR capability/control blocks `VF_RESIZE_BAR1..6`.
- `EPF0` GPU virtualization vendor-specific area:
  - `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` macros expose SR-IOV shadow state, interrupt enable/status bits, PF FLR trigger, hypervisor/VM mailbox words, context layout, total framebuffer accounting, scheduler offsets, per-VF framebuffer partitions (`VF0_FB` through `VF30_FB`), and scheduler DWORD payloads for UVD/VCE/GFX/UVD1.
- `EPF1` conventional and PCIe config-space fields:
  - Standard PCI header fields: vendor/device IDs, command/status, class/revision, BARs, subsystem IDs, ROM, interrupt line/pin.
  - Power management, MSI/MSI-X, PCIe device/link/device2/link2 controls and status.
  - Extended capabilities for VSEC, VC, device serial number, AER, BAR resize, and power budgeting.

Dependencies and integration role:
- This header is data-only and depends on consumers elsewhere to read/write registers and apply these masks.
- It likely pairs with companion offset/address headers and shared bitfield helpers, but none are visible here.
- Integration-wise, these constants are the contract between AMDGPU/NBIO driver code and the hardware register layout; any code handling PCIe capability emulation, SR-IOV, AER, equalization, or mailboxing will rely on these exact values.

Risks and maintenance concerns:
- High ABI sensitivity: a wrong mask/shift silently corrupts register programming.
- Heavy repetition across lanes and VFs increases copy/paste risk; errors are hard to spot manually.
- The GPUIOV block is especially fragile because it mixes PF/VF state, interrupts, mailbox handshakes, and framebuffer partitioning.
- Because this is a partial chunk, absence of nearby guards, generation markers, or companion definitions means provenance cannot be confirmed from the prompt alone.

Study notes:
- Treat this as generated hardware-spec output, not handwritten business logic.
- Read it by capability family rather than linearly: PCIe core, equalization, virtualization, then EPF1 config/AER.
- For debugging consumers, the useful pattern is: locate register name, then map field via `SHIFT`/`MASK`; lane/VF-indexed blocks are mechanically regular and can often be audited by comparing neighboring entries.
- The chunk boundary matters: the opening incomplete `__SHIFT` line is not reliable context for analysis.
