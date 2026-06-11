## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

Partial generated-style AMDGPU NBIO 4.3.0 register bitfield header. This chunk defines C preprocessor `#define` constants for hardware register field shifts and masks, not executable logic. The visible region starts mid-file around PCIe MSI-X vector definitions and ends truncated in an atomic error-log block.

Purpose: provide the AMD DRM driver with bit positions for NBIO/NBIF PCIe-facing registers. Consumers combine these `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros with register offsets from companion headers to read, modify, or program hardware registers.

Important symbol groups:
- `PCIEMSIX_VECT232` through `PCIEMSIX_VECT255`: MSI-X table fields for address low/high, message data, and per-vector mask bit. Low address masks use `0xFFFFFFFC` with shift `2`, reflecting aligned MSI-X message addresses.
- `PCIEMSIX_PBA_0` through `_7`: full-width MSI-X pending bit array masks.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP*`: root/port strap fields for PCIe identity, ARI/ACS/AER, payload/link capabilities, ECN/ECRC, latency, power budget, Gen2-Gen5 capability, lane equalization, routing, DOE, and reset timing.
- `RCC_STRAP1_RCC_BIF_STRAP*`: global BIF straps for generation disable/kill flags, ROM/VGA/AP settings, error-ignore behavior, link reset behavior, DLF, PHY 16GT/32GT, power-break timing, and VLink timers.
- `RCC_STRAP1_RCC_DEV0_EPF{0,1}_STRAP*` and `RCC_DEV0_EPF{2,3}_STRAP*`: endpoint function strap fields covering device/vendor/subsystem IDs, function enable, MSI/MSI-X, SR-IOV, ATS/PASID/page request, resize BAR, ACS/AER, FLR, PME, interrupt pin, class code, and VF-related capabilities.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`: hard/soft reset control fields for endpoint, downstream port, private/config, sticky reset, strap reload, S5, and core reset paths.
- `DEV0_PF*_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, `DEV0_PF*_D3HOTD0_RST_CTRL`: function-level reset and D3hot-to-D0 reset control/masking.
- `BIF_*_INTR_STS` and `BIF_*_INTR_MASK`: status/mask fields for link reset, FLR, D3hot/D0, power, and PF D-state interrupts.
- `BIFC_MISC_CTRL*`, `OUTSTANDING_VC_ALLOC`, `BIFC_DMA_ATTR_OVERRIDE_*`, `BIFC_GSI_CNTL`, `BIFC_SDP_CNTL_*`: NBIF transaction, arbitration, DMA attribute, GSI/SMN/SDP, error handling, and power-management control fields.
- `BIFC_PERF_CNTL_*` and `BIFC_PERF_CNT_*`: performance counter enable/reset/select and low 32-bit counter value fields.
- `BIF_ATOMIC_ERR_LOG_DEV0_F*`: atomic-operation unsupported-request/error log bits and corresponding clear bits; the final visible block is cut off.

Dependencies and integration: this header depends only on the C preprocessor. It is intended to be included by AMDGPU NBIO/BIF driver code that already knows the register address and access method. The `addressBlock:` comments partition generated register blocks and are useful for tooling that maps masks back to hardware register specifications.

Risks: the file is an ABI-like hardware contract, so even a one-bit mask or shift error can misprogram PCIe capabilities, reset behavior, interrupt routing, or DMA semantics. Many names contain apparent misspellings such as `OVERIDE`, `PRECODEING`, `MODIFID`, and `STSTUS`; these are likely generated/hardware names and should not be “cleaned up” casually because downstream code may reference them exactly. Several registers are comment-only placeholders in this chunk, indicating unavailable or intentionally omitted field definitions. Values like `0x80000000L` are common in kernel register headers but require normal unsigned-aware bitwise handling.

Study notes: read each macro pair as `field = (reg & MASK) >> SHIFT`, and write fields by clearing `MASK` then OR-ing `(value << SHIFT) & MASK`. The visible chunk is most useful for understanding NBIO PCIe feature exposure, SR-IOV/PASID/ATS configuration, MSI/MSI-X plumbing, reset sequencing, D-state/FLR handling, and low-level DMA/SMN/GSI control.
