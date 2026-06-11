## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 4.2.0 display PHY/control registers. It contains only C preprocessor constants: field `__SHIFT` offsets and `MASK` values for 16-bit register fields, mostly under `DPCSSYS_CR3_*`.

Important symbol families visible here:

- `DPCSSYS_CR3_RAWAONLANEX_*`: lane raw/AON receive calibration and adaptation fields, including DFE bypass/error offsets, RX IQ phase, MPLL coarse tune, power-up done, RX adaptation values for ATT/VGA/CTLE/DFE taps, fast calibration flags, signal detect, VREF, DCC calibration, firmware config, and lane transceiver mode override/input.
- `DPCSSYS_CR3_SUPX_DIG_*`: supervisor digital controls for ID code, reference clock overrides, MPLLA/MPLLB HDMI/div clock overrides, PLL enable/multiplier/SSC/fractional-N/charge pump settings, ASIC input mirrors, power-control state/status, lock/power timers, RTUNE configuration/status, and analog override outputs.
- `DPCSSYS_CR3_SUPX_ANA_*`: analog supervisor/MPLL register fields for prescaler, RTUNE, bandgap, MPLLA/MPLLB miscellaneous controls, ATB measurement paths, PLL control fields, and reserved analog controls.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: per-lane TX/RX ASIC override/input/output fields for loopback, request/ack, power state, rate, width, polarity invert, reset, data enable, TX cursors, RX EQ/DFE/CTLE settings, CDR/VCO load values, termination, PWM, lane-master synchronization, and OCLA controls.
- `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_*`: TX power-state programming for `P0`, `P0S`, `P1`, `P2`, plus TX power-up timing registers.

There are no functions, structs, includes, or executable logic in the visible chunk. The dependency surface is macro-based: other AMD DRM driver code can include this header and use these constants to compose register values with shifts/masks. The naming convention pairs each register field with a shift and mask, allowing call sites to isolate or set fields without hard-coded bit positions.

Integration role: this file is part of low-level AMD display hardware programming. It likely works alongside address-definition headers and register access helpers elsewhere in the AMD DRM tree. The constants here are ABI/binary-tooling relevant in the sense that they encode exact hardware register layouts; wrong values can produce incorrect MMIO programming even though this header itself emits no binary code unless referenced.

Risks:

- The chunk begins mid-token (`_DFE_BYPASS_EVEN_VDAC_OFST__data_MASK`) and ends mid-register (`#define DPCSSYS...`), so file completeness and surrounding guards cannot be assessed from this view.
- Several fields are marked `RESERVED`; consumers must preserve reserved bits unless hardware docs say otherwise.
- Many override fields have paired value/en bits. Setting a value bit without the corresponding override-enable bit, or vice versa, can silently do nothing or force unintended hardware state.
- Similar MPLLA/MPLLB and TX/RX register families are easy to confuse because masks are often identical but symbols target different PLLs or datapaths.
- Some visible names contain likely generated spelling quirks, such as `TRESH`, `SIGDEF`, `ORVD`, and `fiter`; downstream code must use the exact macro names.

Study notes:

- Treat this as generated hardware-description data, not handwritten logic.
- Read macro names from left to right: block/register first, field after `__`, then either `__SHIFT` or `_MASK`.
- Most registers are 16-bit wide, reflected by masks ending within `0x0000FFFFL`.
- Pay attention to multi-register split fields such as SSC peak/stepsize, fractional-N quotient/remainder/denominator, and RX reference/VCO load values.
- For debugging register writes, compare composed values against both field masks and reserved masks; this header gives the bit layout but not valid semantic ranges beyond bit width.
