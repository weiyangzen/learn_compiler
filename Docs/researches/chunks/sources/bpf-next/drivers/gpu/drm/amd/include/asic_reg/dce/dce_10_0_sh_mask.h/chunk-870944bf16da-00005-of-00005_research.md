## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`

This chunk is the tail of an ASIC-specific register bitfield header for AMD DCE 10.0 display hardware. It contains only `#define` macros naming bit `MASK` and `SHIFT` values for MMIO registers; there is no executable logic here. Its purpose is to let driver code perform register packing/unpacking without hardcoding literals.

Important visible symbol groups:
- `DISP_INTERRUPT_STATUS_CONTINUE5` through `CONTINUE9`: chained display interrupt-status bitfields for CRTC vertical/event interrupts, DP fast-training/stream-disable events, HPD/AUX events, and multiple perfmon sources. The `...CONTINUE6/7/8/9_MASK` bits indicate register-bank continuation.
- `DCO_*`: display-controller-object power, clock, reset, stereo-sync, debug, and power-management controls. Notable areas are `DCO_MEM_PWR_STATUS/CTRL`, `DCO_CLK_CNTL`, `DCO_CLK_RAMP_CNTL`, `DCO_SOFT_RESET`, and `DIG_SOFT_RESET`.
- `DPDBG_*`: DisplayPort debug enable/config and overflow interrupt status.
- `DC_I2C_*`: the main display I2C/DDC engine interface, covering arbitration, interrupt control, SW/HW status, DDC1-6 and VGA setup/speed/status, EDID detect, read-request interrupts, transactions, and data staging.
- `GENERIC_I2C_*`: a second, more generic I2C block with similar control/status/transaction/data/pin-debug fields.
- `XDMA_*`: XDMA client/master/slave, clock-gating, power, perf, tiling, PCIe/memory client config, urgent/NACK status, channel/cache/surface programming, and debug registers.

Dependencies and integration role:
- This header is meant to be included by low-level AMDGPU/DRM register programming code that already knows the register addresses and uses MMIO read/modify/write helpers.
- The naming scheme implies pairing with separate register-offset headers and shared macros/helpers for field extraction/composition.
- Repetition across `DC_I2C_DDC1..6` and `XDMA_*` blocks suggests generated hardware-description output rather than hand-maintained logic.

Risks:
- This is ASIC-generation-specific data; using it with the wrong DCE/IP block would silently program wrong bits.
- Many fields are multi-bit enums, not booleans (`*_PRESCALE`, `*_STATE`, `*_COUNT`, tiling/config fields), so callers must mask and shift correctly.
- Interrupt/status fields often mix status, mask, and ack bits in one register family; incorrect write semantics could lose events.
- Because this is only a partial file view, register addresses and any comments describing legal enum values are not visible here.

Study notes:
- Read by prefix: `DISP_INTERRUPT_STATUS_*`, `DCO_*`, `DC_I2C_*`, `GENERIC_I2C_*`, `XDMA_*`; each prefix maps to one hardware block.
- The `MASK`/`SHIFT` pairing is consistent enough to generate helper expressions like `(value & MASK) >> SHIFT` and `(field << SHIFT) & MASK`.
- The DDC blocks are nearly templated copies per channel; compare one channel carefully, then generalize.
- `XDMA_*` is the densest part of this chunk and appears relevant to surface movement, cache/pitch/tiling, urgent control, and PCIe/memory error handling.
