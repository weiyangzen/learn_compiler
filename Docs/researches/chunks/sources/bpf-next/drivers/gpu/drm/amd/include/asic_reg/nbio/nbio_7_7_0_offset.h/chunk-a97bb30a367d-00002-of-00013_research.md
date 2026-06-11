## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

Partial chunk of an AMDGPU NBIO 7.7.0 register-offset header. It is data-only C preprocessor content: `#define` symbols map hardware register/config-space names to numeric offsets, with `*_BASE_IDX` macros selecting register address spaces/apertures.

Important visible symbol groups:
- `cfgBIFPLR3_*`, `cfgBIFPLR4_*`, `cfgBIFPLR5_*`: repeated PCIe bridge/root-port config-space layouts. They cover PCI header fields, MSI/SSID, PCIe capabilities, AER, ACS, L1 PM, DPC, ESM, DLF, 16GT/32GT link capability/control/status, per-lane equalization and margining, CCIX/ESM fields.
- `regBIF_BX_PF0_*`, `regBIF_BX0_*`: NBIF/BIF indirect MMIO, RSMU, scratch registers, interrupt controls, MMIO CAM remap registers, doorbells, HDP coherency flush/invalidate controls, mailbox buffers, BACO, LUTs, ring-buffer registers, and pad controls.
- `regRCC_*`: RCC strap, endpoint/downstream PCIe, reset, GPUIOV, host/peer bus numbering, requester ID, link, LTR, and configuration aperture controls.
- `regRCC_DEV0_EPF0_0_GFXMSIX_*`: MSI-X vector table and PBA offsets.
- `regGDC0_*`: GDC/NBIF doorbell and clock/power-gating related registers under a visible `0x1400000` address block.
- `regBIF_CFG_DEV{0,1,2}_RC0_*`: root-complex PCI config views at successive visible base addresses, using word-style offsets and many aliases for subfields packed into the same dword.

Dependencies and integration role: this header has no functions or types; it is meant to be included by AMDGPU driver code and register-access helpers that combine these offsets with base-index selection. The values form a hardware/software contract for NBIO, PCIe, doorbell, MSI/MSI-X, virtualization, and error-reporting paths.

Risks:
- Duplicate offsets are intentional aliases for fields sharing one register word, for example MSI address/data fields, command/status, capability/control/status pairs, and lane fields packed multiple lanes per dword in `regBIF_CFG_*`.
- `cfgBIFPLR*` offsets and `regBIF_CFG_*` offsets use different naming/addressing conventions; mixing them would target the wrong register.
- `*_BASE_IDX` is semantically important. Losing or changing it can route access through the wrong aperture.
- The chunk starts and ends mid-file, so include guards, earlier BIFPLR definitions, and later `DEV2` symbols are not visible.

Study notes: treat this as generated register-map source, not hand-authored logic. When tracing use sites, search exact macro names and also the block prefix, since repeated layouts differ mainly by instance number. For binary/tooling work, preserve numeric values and aliases exactly; apparent redundancy is part of the hardware layout.
