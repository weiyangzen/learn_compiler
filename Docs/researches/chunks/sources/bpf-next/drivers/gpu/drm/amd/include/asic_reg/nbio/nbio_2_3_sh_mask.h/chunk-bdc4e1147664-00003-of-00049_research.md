## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMD NBIO 2.3 register bitfield header. It defines `#define` constants for register field shifts and masks, mainly for PCIe configuration-space and NBIO/BIF registers under `BIF_CFG_DEV0_EPF0_0_*`, then begins the next address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` with `BIF_CFG_DEV0_EPF1_0_*`.

Important symbol families visible:

- PCIe device/link capability and control fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, plus EPF1 `COMMAND`, `STATUS`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`.
- Interrupt capability registers: MSI/MSI-X fields such as `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO/HI`, `MSI_MASK`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- PCIe extended capabilities: vendor-specific, virtual channel, device serial number, AER, resize BAR, power budget, DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16GT PHY, margining, VF resize BAR.
- Repeated per-lane definitions for lanes 0-15: equalization control, 16GT equalization presets, and margining control/status.
- GPU virtualization-specific VSEC fields: `*_GPUIOV_*`, including SR-IOV shadow state, interrupt enable/status, reset control, HVVM mailbox registers, framebuffer allocation per VF0-VF30, scheduler DWORD arrays for UVD/VCE/GFX/UVD1, and P2P-over-XGMI enable flags.

Dependencies are implicit: no includes or functions are visible in this chunk. These macros are intended to be consumed by AMDGPU/NBIO register access code and likely paired with separate address/offset headers. The naming encodes hardware address blocks and fields; callers combine `*_MASK` and `*_SHIFT` with MMIO/PCI config reads or writes.

Integration role: this is hardware ABI documentation in C-preprocessor form. It gives driver code stable symbolic names for extracting, setting, clearing, and testing bitfields without hard-coded literals. It is especially relevant for PCIe capability handling, GPU virtualization, SR-IOV setup, error reporting, link training/equalization, BAR sizing, and power-management configuration.

Risks and gotchas:

- The chunk starts and ends mid-file, so include guards, generated metadata, earlier `EPF0` fields, later `EPF1` fields, and register offsets are not visible.
- These are raw constants with no type safety; callers must choose the correct access width and preserve unrelated bits during read-modify-write.
- Many masks are 16-bit-looking while others are full 32-bit; using the wrong register width can silently corrupt adjacent fields.
- Repeated lane/VF macros are copy-paste/generated patterns, so small naming or mask errors would be hard to spot manually.
- Reserved fields are exposed in some places; driver code should avoid writing reserved bits unless hardware documentation explicitly requires it.
- Some fields control sensitive behavior such as FLR, SR-IOV enablement, ACS/ATS/PASID/PRI, AER masks/severity, and GPUIOV mailbox/interrupt state. Misprogramming these can affect isolation, virtualization, link stability, or error recovery.

Study notes: read each macro name as `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. To extract a value, mask first and shift down; to write a field, shift up and mask before merging into the register value. The `EPF0` section is much richer and includes GPU IOV/VF resources, while the visible `EPF1` section restarts from standard PCI header fields and basic PCIe capability definitions.
