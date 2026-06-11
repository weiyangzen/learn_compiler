## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.2.0. It defines `#define` constants for register field shifts and masks, mostly PCIe configuration-space capability fields for `BIF_CFG_DEV0_EPF1_0` and then the start of `BIF_CFG_DEV0_EPF2_0`.

Important symbols are exclusively preprocessor macros following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible `EPF1` region covers many PCIe extended capabilities: VC resources, device serial number, AER uncorrectable/correctable error status/mask/severity, header/TLP prefix logs, resizable BAR controls, power budget, DPA, secondary PCIe link controls, per-lane 8GT and 16GT equalization, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, PCIe 16GT PHY, lane margining, VF resizable BARs, and AMD vendor-specific GPUIOV registers.

The GPUIOV portion is especially virtualization-relevant. It defines SR-IOV shadow fields, interrupt enable/status bits for GFX/UVD/UVD1/VCE command completion and hang recovery paths, HVVM mailbox fields, PF/VF transmit-ack and receive-valid bitmaps, context sizing/location, total frame-buffer accounting, scheduler offsets, P2P-over-XGMI enablement, and per-VF framebuffer size/offset fields for VF0 through VF30.

The visible `EPF2` region restarts with standard PCI/PCIe config header fields: vendor/device ID, command/status, revision/class, BARs, subsystem IDs, capability pointers, PM capability/control, PCIe capability/device/link capability/control/status, MSI/MSI-X fields, and related masks. The chunk ends mid-definition at `BIF_CFG_DEV...`, so the `EPF2` MSIX PBA section is incomplete in this view.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code that performs register reads/writes and uses these masks/shifts to extract or compose bitfields. It does not define functions, structs, enums, include directives, or runtime logic in the visible chunk.

Integration role: this file is ABI/hardware-interface glue. The macro names encode the hardware register map and are likely paired with address headers elsewhere. Driver code can use the `_MASK` constants for clearing/testing fields and `_SHIFT` constants for positioning values without hard-coding bit numbers.

Risks and study notes:

- The chunk begins in the middle of a macro name (`EV0_EPF1...`), so surrounding context is unavailable.
- The file is highly repetitive and probably generated; manual edits are risky because one wrong mask or shift silently corrupts hardware programming.
- Some fields share names like `*_MASK_MASK` because the register field itself is named `MASK`; this is intentional but easy to misread.
- Many constants use `L` suffixes and 32-bit-wide masks such as `0xFFFFFFFFL`; consumers should use compatible unsigned-width types when combining them.
- Per-lane and per-VF blocks are patterned but not identical in semantic prefix, so bulk refactors or search/replace should preserve exact register names.
- This chunk alone does not show register addresses, access methods, or call sites, so behavior cannot be inferred beyond bitfield layout definitions.
