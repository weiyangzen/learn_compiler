## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield mask header. It contains only C preprocessor constants: `*_SHIFT` values giving bit positions and `*_MASK` values giving the corresponding register bit masks, mostly for 16-bit PHY/display-controller registers.

Important symbol families visible here:

- `DPCSSYS_CR2_RAWAONLANE3_*`: lane 3 raw always-on lane fields for RX/TX DCC calibration, signal-detect override/input, firmware config, lane transceiver mode, MPLL background control, and TX/RX DCC bypass controls.
- `DPCSSYS_CR2_RAWAONLANEX_*`: lane-generic equivalents for AFE/DFE adaptation, phase adjust, MPLL tune/disable, fast calibration flags, signal detect, RX/TX DCC, lane calibration status, and override/status registers.
- `DPCSSYS_CR2_SUPX_DIG_*`: supervisor/common digital registers covering ID codes, reference clock overrides, MPLLA/MPLLB divider/HDMI clocks, MPLL override/configuration, spread-spectrum clocking, fractional-N fields, charge pump settings, ASIC input mirrors, power/timing controls, RTUNE configuration/status, and analog override outputs.
- `DPCSSYS_CR2_SUPX_ANA_*`: analog supervisor/MPLL register fields for prescaler, RTUNE, bandgap, vrefgen, MPLLAB control, PLL lock/control, PMIX, and analog status.
- `DPCSSYS_CR2_LANEX_DIG_ASIC_*`: lane-generic ASIC TX/RX override and input/status bitfields, including TX/RX request/ack, pstate, rate, width, inversion, reset, DCC bypass, equalization, CDR, alignment, termination, and loopback controls.

There are no functions, structs, includes, or runtime logic in the visible chunk. Dependencies are implicit: driver code must pair these masks/shifts with matching register address definitions from related AMD DCN ASIC register headers and use them through register access helpers elsewhere. The naming convention encodes register block, register name, field name, and whether the macro is a shift or mask.

Integration role: this header is ABI/binary-tooling-relevant because it defines exact hardware bit layouts. Consumers use these constants to compose, extract, or modify hardware register fields without hard-coded literals. Many fields are paired override-value/override-enable bits, so programming sequences likely depend on writing both the desired value and its enable bit.

Risks:

- A wrong shift/mask silently writes or reads the wrong hardware bit, affecting PHY bring-up, link training, PLL behavior, signal detection, calibration, or power sequencing.
- Reserved masks are explicitly named; callers should avoid setting reserved fields unless hardware documentation requires it.
- Several A/B duplicated MPLL register groups must stay symmetric except where hardware intentionally differs.
- The chunk starts and ends mid-file, so include guards, address definitions, generated provenance, and trailing symbols are not visible here.

Study notes:

- Most registers are 16-bit wide, with masks ending in `L`.
- Common patterns are `DATA` full-width fields (`0xFFFFL`), low-bit enable flags, and packed multi-bit tuning fields.
- `FAST_FLAGS` and `FAST_FLAGS_2` expose many calibration-skip/fast-path controls; these are high-risk tuning knobs.
- `MPLL[A|B]` families describe duplicated PLL control surfaces: override inputs, ASIC inputs, SSC peak/stepsize, CP controls, power-control status/timers, and analog override outputs.
- `LANEX` symbols are lane-generic, while `LANE3` symbols are lane-specific; callers must choose the correct address/register namespace outside this chunk.
