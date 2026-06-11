## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header. It defines `#define` constants for DPCS 4.2.2 register field shifts and masks, using the repeated naming form:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

The visible portion covers DPCSSYS CR2 support, MPLL, RTUNE, lane 0, and lane 1 register fields. Values are literal hex constants, mostly 16-bit masks with `L` suffixes.

Important symbol groups:

- `DPCSSYS_CR2_SUP_ANA_MPLLA_*` and `DPCSSYS_CR2_SUP_ANA_MPLLB_*`: analog MPLL A/B control, override, ATB measurement, PLL tuning, vref, clock bypass, standby, lock/calibration, and reserved fields.
- `DPCSSYS_CR2_SUP_DIG_MPLLA_*` / `MPLLB_*`: digital MPLL power-control status and override fields, including lock state, clock enable, DAC range/input, timers, calibration override, and spread-spectrum config.
- `DPCSSYS_CR2_SUP_DIG_CLK_RST_*`: bandgap/reference clock/reset timing and VPHUD controls.
- `DPCSSYS_CR2_SUP_DIG_RTUNE_*`: RTUNE debug/config/status/set-value counters for RX/TX calibration paths.
- `DPCSSYS_CR2_SUP_DIG_ANA_*`: digital-to-analog override outputs for MPLL, RTUNE, bandgap, PMIX, and analog status.
- `DPCSSYS_CR2_LANE0_*`: lane 0 TX-side ASIC override/input/output, TX power state, TX power-up timing, DCC/DAC controls, TX clock alignment, LBERT, RX stat counters/match controls, analog TX override/status/equalization fields.
- `DPCSSYS_CR2_LANE1_*`: lane 1 repeats much of lane 0 TX-side structure and additionally includes visible RX override, RX ASIC, RX equalization, RX CDR/VCO, OCLA, and RX power-control fields.

Dependencies are implicit: this header has no functions, includes, types, or executable logic in the visible chunk. It is intended to be consumed by AMD DRM driver code that performs MMIO/register read-modify-write operations using these masks and shifts. The paired masks and shifts provide ABI/hardware-interface constants; correctness depends on exact bit positions matching the ASIC register specification.

Integration role: this is low-level hardware description data. Callers likely combine fields with shifts and masks when programming DPCS PHY/MPLL/lane controls for display links, power sequencing, calibration, equalization, loopback, and diagnostics. The repeated MPLLA/MPLLB and lane0/lane1 blocks make it possible for higher-level driver logic to use generated register definitions instead of hard-coded bit numbers.

Risks:

- The chunk begins mid-definition (`SERVED_15_8_MASK`) and ends mid-register (`RX_PSTAT...`), so file-level guards, includes, provenance comments, and adjacent definitions are not visible.
- A typo-like field name appears in `ctr_upll_tunning`; since these are generated ABI-facing macros, spelling must remain stable if referenced elsewhere.
- Reserved fields are explicitly masked. Driver code should avoid writing reserved bits unless using documented reset values or read-modify-write paths.
- Many override-enable/data pairs exist; setting a data field without its corresponding `*_OVRD_EN` may have no effect, while enabling overrides may bypass normal PHY state machines.
- Lane 0 and lane 1 blocks are similar but not identical in the visible portion; copying constants across lanes would be error-prone.

Study notes:

- Treat this file as hardware register metadata, not business logic.
- Learn the naming convention first: prefix identifies the register, suffix identifies the bitfield, and `SHIFT`/`MASK` encode extraction/insertion.
- The visible registers are largely 16-bit field layouts, even though masks are written as 32-bit-style hex literals.
- For safe updates, use symbolic masks/shifts rather than numeric literals, and preserve generated formatting unless regenerating the whole header from the upstream source.
