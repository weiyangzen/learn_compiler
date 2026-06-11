## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DPCS 3.1.4 register bitfield header. It defines C preprocessor macros for register field shifts and masks, mainly for 16-bit control/status registers in DPCS CR1 lane and CR2 supervisor address blocks. There are no functions, types, includes, or executable logic visible here.

Important symbols are all `#define` constants following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible CR1 lane coverage includes transmitter power timing, DCC DAC controls, TX clock alignment, TX/RX LBERT controls, RX power states, RX power-up timing, RX VCO calibration, RX CDR controls, RX adaptation controls, RX statistic counters/match controls, analog TX/RX override/status controls, raw lane PCS/PMA interface overrides, FSM controls/status/fast flags, IRQ status/clear/mask registers, and ATE/test override paths. The chunk then transitions into `addressBlock: dpcssys_cr2_rdpcstxcrind`, beginning CR2 supervisor PLL/refclk definitions such as `DPCSSYS_CR2_SUP_DIG_REFCLK_OVRD_IN`, MPLLA/MPLLB divider and HDMI clock overrides, MPLLA override fields, SSC peak, and SSC step size fields.

Dependencies are implicit: driver code that programs AMD display PHY/DPCS hardware will include this header alongside address-register headers and use these masks/shifts with MMIO or indexed-register helpers. The macros are ABI/hardware-contract relevant because each mask encodes exact register layout. Many registers expose enable/override pairs, request/ack handshakes, calibration controls, status bits, interrupt clear bits, and reserved fields.

Integration role: this file is a low-level register description layer. It does not decide policy; it lets higher-level AMD DRM/display code construct, extract, and update bitfields without hard-coded numeric literals. The `CR1_LANEX`, `RAWLANEX`, `PMA_XF`, `PCS_XF`, `FSM`, and `IRQ_CTL` naming suggests it bridges display controller software to per-lane PHY/PCS/PMA control, calibration, diagnostics, and test-mode hardware.

Risks and cautions:

- Incorrect masks or shifts can silently corrupt adjacent hardware fields, especially where many single-bit override enables share one 16-bit register.
- Reserved masks are defined and visible, but callers generally should avoid writing reserved bits unless hardware documentation requires preserving them.
- Several fields are split across registers, such as SSC peak/step size and TX/RX EQ or VCO values; users must combine parts carefully.
- Interrupt clear registers look write-sensitive by name; using status masks interchangeably with clear masks could cause lost events.
- Override-enable fields often sit next to override-value fields, so programming order matters in callers even though this header cannot express sequencing.
- The chunk starts and ends mid-file, so include guards, license text, complete CR2 coverage, and possible adjacent address definitions are not visible.

Study notes: read these macros by register family rather than linearly. First map the register prefix, then identify whether the field is control, status, override value, override enable, request/ack, calibration timing, or reserved. For bitfield writes, the usual pattern is mask old value, shift the new value by `__SHIFT`, apply `MASK`, then preserve unrelated bits. For debugging hardware bring-up, the most important visible groups are RX/TX power-state timing, VCO/CDR calibration status, adaptation status, FSM status, and IRQ mask/status/clear fields.
