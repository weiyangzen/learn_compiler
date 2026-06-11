## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

Partial register bitfield mask/shift header for AMD NBIO 7.11.0 GPU hardware. This chunk defines C preprocessor constants for extracting and programming 32-bit register fields: each field generally has a `__SHIFT` and matching `_MASK`, grouped by register comments and `addressBlock` comments.

Important symbol groups visible:

- `GDC1_S2A_MISC_CNTL`: arbitration mode fields and 64-bit doorbell support disable bits for SDMA, CP, RLC, VPE, CSDMA.
- `BIF_BX2_*`: PCIe indirect index/data registers, BIOS/SBIOS scratch registers, interrupt controls, MMIO CAM remap tables, bus control, reset, mailbox, ring buffer, BACO power-state controls, HDP flush/remap, doorbell and framebuffer enable controls.
- `RCC_DWN_*`, `RCC_DWNP_*`, `RCC_EP_*`: downstream/root-complex and endpoint PCIe control fields for error reporting, hidden config decode, LTR, FLR behavior, DPA power allocation, requester ID, TX/RX policy, and interrupt status/enables.
- `BIF_BX_PF2_*`: PF-level virtualization/mailbox, BME status, doorbell self-ring aperture, HDP coherency flush/invalidate requests and done status, VMHV mailbox signaling.
- `GDC2_*`: second GDC block doorbell ranges, queue arbitration, ATDMA arbitration, doorbell fence enables.

Dependencies are intentionally minimal: this is a pure macro header with no types, functions, or includes visible in the chunk. It depends on consumers knowing the companion register address names, accessors, and AMDGPU bitfield helper conventions elsewhere. The visible `#endif` indicates this is the tail of a guarded generated-style header, but the guard name is outside the chunk.

Integration role: driver code can combine these masks and shifts with MMIO register reads/writes to configure PCIe/NBIO behavior, GPU doorbell apertures, HDP cache flush/invalidate signaling, mailbox communication, interrupt routing, power management/BACO transitions, and virtualization-related PF/VF state. The repeated `CP0..CP9`, `SDMA0/1`, and reserved engine bit layouts are especially relevant for engine-specific HDP flush completion polling.

Risks and caveats:

- Constants encode hardware ABI. A wrong mask or shift can silently corrupt unrelated register bits.
- Many masks use `L` suffix and full-width values such as `0x80000000L`; consumers should use unsigned-width-safe operations when shifting or composing values.
- Some register comments appear without fields in this chunk, such as `RCC_DWNP_DEV0_3_PCIE_LC_SPEED_CNTL`, `RCC_EP_DEV0_3_EP_PCIE_LC_SPEED_CNTL`, and `BIF_BX_PF2_BIF_ATOMIC_ERR_LOG`, so availability cannot be inferred here.
- The chunk begins mid-definition, so preceding `GDC1_S2A_MISC_CNTL` context and file-level guards/includes are not visible.
- Repeated structures across engines and functions make copy/paste errors plausible; generated provenance should be checked before manual edits.

Study notes: read this file as a hardware register map, not as executable logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; field width is implied by the mask. Address-block comments help map related registers to NBIF/BIF/GDC/RCC domains. The most operationally important patterns in this chunk are doorbell range/fence setup, HDP flush/invalidate request/done handshakes, PCIe error/interrupt control, and PF/VF mailbox signaling.
