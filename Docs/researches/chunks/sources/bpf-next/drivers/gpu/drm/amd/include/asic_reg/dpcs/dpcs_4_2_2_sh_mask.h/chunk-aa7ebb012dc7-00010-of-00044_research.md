## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU DPCS 4.2.2 register bitfield mask header. It contains only C preprocessor constants: `__SHIFT` values and corresponding `_MASK` values for 16-bit hardware register fields under `DPCSSYS_CR0_SUPX_*`, `DPCSSYS_CR0_LANEX_*`, and related analog/digital PHY blocks. There are no functions, structs, includes, or executable logic visible.

Important symbol groups visible:

- `DPCSSYS_CR0_SUPX_DIG_RTUNE_*`: receiver/transmitter resistor tuning configuration, status, set values, timing counters, and calibration code fields.
- `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLA_*` / `MPLLB_*`: MPLL A/B analog override outputs, clock enables, resets, calibration, divider enables, PMIX controls, and charge pump/integrator fields.
- `DPCSSYS_CR0_SUPX_DIG_ANA_*`: RTUNE, bandgap, analog status, and reference/regulator override controls.
- `DPCSSYS_CR0_LANEX_DIG_ASIC_*`: lane-level ASIC-facing override and normal input/output fields for TX/RX request, ack, reset, data enable, pstate, rate, width, polarity, loopback, RX detect, and lane-master/clock-shift coordination.
- `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_*` and `RX_PWRCTL_*`: TX/RX pstate definitions and power-up timing fields. These encode power sequencing for analog reference generation, clocks, reset, serial/deserializer enable, RX detect, VCO/CDR/AFE enable, and fast-start paths.
- `DPCSSYS_CR0_LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields including startup/update timing, frequency tune start/steps, calibration done/status, counter final value, and too-fast/correct/up indicators.
- `DPCSSYS_CR0_LANEX_DIG_RX_CDR_*`: CDR phase/frequency detector controls, SSC counters, gain override values, DPLL frequency, and frequency bounds.
- `DPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration and status for CTLE/VGA/attenuator/DFE taps, threshold/mu settings, pattern matching, reset controls, slicer offsets, DAC selections, and CR bank address/data access.
- `DPCSSYS_CR0_LANEX_DIG_RX_STAT_*`: sampling/stat counter controls, match patterns/masks, sample counters, statistic counters, clock control, and stop controls.
- `DPCSSYS_CR0_LANEX_DIG_ANA_TX_*` / `ANA_RX_*`: analog TX/RX override outputs and low-level analog register fields for clocks, power, equalization, termination code, DCC DAC, calibration, slicers, scope, signal detect, MPHY/PWM, ATB measurement, and miscellaneous reserved/NC fields.

Dependencies are implicit: these macros are meant to be consumed by AMD DRM display/PHY programming code that performs masked MMIO register reads/writes. The header itself has no visible dependency on other headers in this chunk, but it depends semantically on matching register address definitions elsewhere and on the hardware register layout being exact.

Its integration role is ABI-like for hardware programming: the names and numeric masks encode the binary contract between driver code and the DPCS/DPCSSYS hardware registers. Mistakes here would not normally cause C type errors; they would silently program the wrong bit positions in GPU display PHY hardware.

Risks and sharp edges:

- The chunk starts and ends mid-file, so include guards, generated-file comments, register address macros, and later definitions are not visible.
- Many fields are reserved or `NC*`; driver code should avoid writing meaningful values into these unless paired with known hardware guidance.
- Some logical values span multiple registers, such as split timing/count fields and low/high bit fragments. Consumers must combine them carefully.
- Override-enable fields commonly sit adjacent to the value being overridden. Setting a value without its override enable, or enabling override with stale value bits, can produce ineffective or unsafe hardware state.
- The visible typo-like macro `SHIFT_MASTER_LANE_ORVD_EN` appears as written and may be part of the generated API; consumers must use the exact symbol name.
- All masks are 16-bit-shaped despite being written as `0x0000...L`; callers should preserve untouched bits when writing wider registers.

Study notes: treat this file as a register map, not hand-authored logic. The useful way to read it is by block prefix: `SUPX` covers shared/supervisor-level tuning and PLL/analog controls, while `LANEX` covers per-lane TX/RX digital, analog, power, calibration, adaptation, and status controls. For any register write using these macros, verify three things together: field width from the mask, shift amount, and whether a separate `*_OVRD_EN`, `*_CLK`, `*_RESET`, or self-clear-disable bit is required.
