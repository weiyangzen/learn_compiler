## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h` (chunk 3/5)

This chunk is a generated-style bitfield mask header for AMD DCE 10.0 display hardware. It contains only `#define` macros of the form `REG__FIELD_MASK` and `REG__FIELD__SHIFT`, used to pack/unpack MMIO register fields. No executable logic appears here; the value is in the register layout contract.

Visible macro families cluster by subsystem:
- `DMCU_PERFMON_INTERRUPT_*`: per-block performance-monitor interrupt routing to uC, XIRQ, and host for `DCI`, `DCO`, `DCCG`, `DCFE0..5`, `WB`, `DCRX`, `DCFEV`, including per-counter and `*_COUNTER_OFF_*` bits.
- `DMCU_DPRX_*`: DisplayPort receiver interrupt status, clear, uC enable, and XIRQ selection for stream/PHY/AUX events such as `MSA_RECEIVED`, `VBID...TOGGLED`, `VERTICAL_INT*`, symbol/training/deskw FIFO errors, and AUX message timeouts.
- `DP_*` / `AUX_*`: DisplayPort link, pixel format, MSA, secondary packet, MST/MSE, PHY test/CRC/training, AUX SW/LS/GTC-sync control/status/data, and debug registers.
- `DVO_*`, `FBC_*`, `FMT_*`, `LB_*`, `LBV_*`, `MVP_*`, `SCL_*`, `SCLV_*`, `COL_MAN_*`, `UNP_*`, `VGA_*`, `PLL_*`: masks for output formatting, frame-buffer compression, line-buffer/scaler blocks, color management/gamma CSC, graphics surface setup, legacy VGA registers, and PLL control.

Important patterns/configuration:
- Every field has paired `MASK` and `SHIFT`; consumers are expected to apply `(value & MASK) >> SHIFT` and `(field << SHIFT) & MASK`.
- Interrupt-related registers usually appear in triples/quads: `STATUS`/`CLEAR`, `TO_UC_EN`, `XIRQ_IRQ_SEL`, and `TO_HOST_EN`.
- Several fields reuse the same bit position for status and clear/ack semantics, e.g. `..._OCCURRED_MASK` and `..._CLEAR_MASK`; callers must know whether the register is read-only status or write-1-to-clear.
- The header mixes modern display-pipeline blocks with VGA-era CRTC/SEQ/GRA/ATTR definitions, so the file spans both new and legacy display programming surfaces.

Dependencies and integration role:
- These macros are not standalone; they are meant to be consumed by code that already knows the target register address and performs MMIO reads/writes.
- Integration is likely register-programming code for the AMD DRM display engine, especially DP/AUX bring-up, interrupt routing, scaler/color pipeline programming, surface programming, and legacy VGA compatibility paths.
- Because this is a mask-only header, semantic meaning often depends on companion register-address definitions and hardware programming sequences not visible in the chunk.

Risks:
- High risk of misuse from confusing similarly named families such as `*_TO_UC_EN_*`, `*_XIRQ_IRQ_SEL*`, and `*_TO_HOST_EN_*`.
- Variant lock-in: names are explicitly `dce_10_0`; using them against another ASIC revision could silently program wrong bits.
- Generated headers are grep-heavy and repetitive; wrong register-family selection is an easy maintenance error.
- Some macros indicate overlapping operational states, pending bits, and ack bits; ordering bugs in caller code would not be detectable from this header alone.

Study notes:
- Read by subsystem, not linearly: DP/AUX, then FMT/LB/SCL/COL_MAN, then `UNP_GRPH_*`, then VGA/PLL.
- Treat `*_UPDATE_PENDING`, `*_UPDATE_TAKEN`, `*_LOCK` fields as atomic-update handshake points in display programming.
- For DP/AUX, map each register family to a lifecycle: status, enable, route, debug.
- For legacy VGA blocks, the naming mirrors classic VGA register groups (`SEQ`, `CRTC`, `GRA`, `ATTR`), which helps cross-reference old VGA programming docs.
