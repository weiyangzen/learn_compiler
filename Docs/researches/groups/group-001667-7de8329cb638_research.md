## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo.c`
- Purpose: full i915 SDVO encoder driver for legacy Intel display hardware. It handles SDVO register programming, the SDVO I2C command protocol, connector creation/detection, mode validation, TV/LVDS quirks, HDMI audio/infoframes, and DDC proxying.
- Important symbols/configuration:
  - Core state structs: `intel_sdvo`, `intel_sdvo_connector`, `intel_sdvo_connector_state`, `intel_sdvo_ddc`.
  - Output classification macros: `IS_TV`, `IS_TMDS`, `IS_LVDS`, `IS_DIGITAL`, `HAS_DDC`, plus output masks.
  - Command path: `intel_sdvo_write_cmd()`, `intel_sdvo_read_response()`, `intel_sdvo_get_value()/set_value()`, `intel_sdvo_read_byte()`.
  - Timing conversion: `intel_sdvo_get_dtd_from_mode()`, `intel_sdvo_get_mode_from_dtd()`, preferred-input helpers.
  - Modeset hooks: `intel_sdvo_compute_config()`, `intel_sdvo_pre_enable()`, `intel_enable_sdvo()`, `intel_disable_sdvo()`, `intel_sdvo_get_config()`.
  - Discovery/init: `intel_sdvo_get_capabilities()`, `intel_sdvo_output_setup()`, `intel_sdvo_*_init()` for DVI/TV/VGA/LVDS, `intel_sdvo_init()`.
- Dependencies: Linux I2C core; DRM EDID/ELD/infoframe helpers; many i915 subsystems (`intel_panel`, `intel_audio`, `intel_hdmi`, `intel_hotplug`, `intel_de`, `intel_link_bw`, connector/encoder atomic helpers).
- Integration role: this is the bridge between generic DRM atomic state and the SDVO device’s private command ABI. It translates connector state into SDVO commands, sets port registers, exposes properties, and reconstructs hardware state during readout/verification.
- Risks:
  - Very sequencing-sensitive hardware protocol: comments explicitly require some writes to be “immediately preceding” I2C transfers, double-register writes, and polling retries with mixed `udelay/msleep`.
  - Many platform quirks and magic workarounds (`HAS_PCH_SPLIT`, IBX/CPT/945/G33/Pineview branches), so regression risk is high when refactoring.
  - Several paths intentionally ignore failures or use best-effort behavior, eg preferred-input fetches cast to `(void)`, output/input timing programming logs but continues, hotplug re-enable is one-shot.
  - Packed command layouts and bit copies (`memcpy` between integers and protocol structs) are ABI-sensitive.
  - Device-global state like target input/output and control-bus switch means concurrent/incorrect command ordering could break reads.
- Study notes:
  - Read this in layers: low-level I2C protocol, DTD/mode translation, connector/property handling, then atomic enable/disable flow.
  - TV handling is materially different: custom mode tables, enhancement properties, fixed PLL values, and slower response expectations.
  - HDMI-on-SDVO is bolted onto the legacy path via encode/colorimetry/audio/infoframe commands rather than native HDMI register blocks.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo.h`
- Purpose: public declaration surface for SDVO support inside i915 display code.
- Important symbols/configuration:
  - `intel_sdvo_port_enabled()`: register-level enabled-state query.
  - `intel_sdvo_init()`: port/encoder initialization entry point.
  - `#ifdef I915` stub behavior: when not building full i915 support, both APIs become inline no-op `false` returns.
- Dependencies: `linux/types.h`, `i915_reg_defs.h`, forward declarations for `intel_display`, `pipe`, and `port`.
- Integration role: isolates callers from SDVO implementation details and lets common display code compile with or without full SDVO support.
- Risks:
  - Stubbed `false` behavior can silently disable SDVO features in non-`I915` builds if callers do not distinguish “unsupported” from “not present.”
- Study notes:
  - This is intentionally tiny; the real ABI surface is only two functions.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo_regs.h`
- Purpose: SDVO protocol/register ABI definition header. It describes SDVO output flags, command opcodes, I2C register numbers, status codes, and packed request/response structs shared with the SDVO device firmware.
- Important symbols/configuration:
  - Output flags: `SDVO_OUTPUT_*`.
  - Capability/timing structs: `intel_sdvo_caps`, `intel_sdvo_dtd`, `intel_sdvo_pixel_clock_range`, `intel_sdvo_preferred_input_timing_args`.
  - I2C protocol registers: `SDVO_I2C_ARG_*`, `SDVO_I2C_OPCODE`, `SDVO_I2C_CMD_STATUS`, `SDVO_I2C_RETURN_*`.
  - Command space: device caps, active outputs, target input/output, timing ops, TV format/enhancement ops, power ops, HDMI/audio/HBUF ops.
  - HDMI/ELD/infoframe related flags: `SDVO_CMD_SET_ENCODE`, `SDVO_CMD_SET_AUDIO_STAT`, `SDVO_HBUF_INDEX_*`, `SDVO_HBUF_TX_*`.
- Dependencies: Linux fixed-width types and compiler packing annotations.
- Integration role: this is the binary contract that `intel_sdvo.c` serializes over I2C; field sizes and values must match hardware documentation exactly.
- Risks:
  - Heavy use of packed C bitfields for hardware protocol data can be brittle across endianness/compiler-layout assumptions.
  - Numerous magic numeric opcodes and fixed-size comments mean accidental renumbering or structure drift would be catastrophic.
  - There are visible naming inconsistencies/typos like `SDVO_DTD_SDVO_FLAS`, which make searchability and audit harder.
- Study notes:
  - Treat this as ABI, not ordinary internal structs.
  - The header reveals why the C file uses many `BUILD_BUG_ON()` checks before issuing commands.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.c`
- Purpose: computes Synopsys PHY HDMI PLL programming at runtime when a precomputed MPLLB table is unavailable or when a C10 PLL state is needed.
- Important symbols/configuration:
  - Internal result carrier: `struct pll_output_params`.
  - Math helpers: `interp()` and `get_ana_cp_int_prop()`.
  - Main algorithm: `compute_hdmi_tmds_pll()`.
  - Public entry points: `intel_snps_hdmi_pll_compute_mpllb()` and `intel_snps_hdmi_pll_compute_c10pll()`.
  - Platform-specific calibration data is embedded as curve tables for DG2 and C10 (`curve_freq_hz`, `curve_0/1/2`).
- Dependencies: Linux math helpers (`int_sqrt`, rounding/division macros), register field macros from SNPS/C10 PHY headers, and display state structs.
- Integration role: supplies synthesized PLL register values for HDMI modes, complementing the large static tables in `intel_snps_phy.c`.
- Risks:
  - Algorithm depends on dense hardware-tuned constants and scaling factors (`CURVE*_MULTIPLIER`, hardcoded reference clocks, curve tables); correctness is hard to validate by inspection.
  - Mixed-width arithmetic, repeated manual scaling, and use of `do_div` make overflow/precision mistakes plausible if future ranges change.
  - Inputs like `ref_range`, `ana_cp_*_gs`, and `prescaler_divider` are passed through but only used as hardware-specific constants.
- Study notes:
  - `pixel_clock` is converted into TMDS/data-rate space, then into VCO, divider, fractional-N, and charge-pump settings.
  - The two public functions share one algorithm but map results into different register layouts (`intel_mpllb_state` vs `intel_c10pll_state`).

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.h`
- Purpose: declaration header for runtime Synopsys HDMI PLL calculators.
- Important symbols/configuration:
  - `intel_snps_hdmi_pll_compute_mpllb()`
  - `intel_snps_hdmi_pll_compute_c10pll()`
- Dependencies: `linux/types.h` plus forward declarations of `intel_mpllb_state` and `intel_c10pll_state`.
- Integration role: lets other SNPS PHY code request calculated HDMI PLL states without exposing algorithm internals.
- Risks:
  - Very small API surface; correctness depends entirely on callers providing the expected pixel-clock units and destination state types.
- Study notes:
  - This header marks the algorithmic path as separate from the static-table path in `intel_snps_phy.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy.c`
- Purpose: i915 support for Synopsys PHYs, centered on PHY calibration, signal-level programming, and MPLLB PLL state selection/programming/readout for DP/eDP/HDMI.
- Important symbols/configuration:
  - PHY utility hooks: `intel_snps_phy_wait_for_calibration()`, `intel_snps_phy_update_psr_power_state()`, `intel_snps_phy_set_signal_levels()`.
  - Large precomputed PLL tables:
    - DP: `dg2_dp_*`
    - eDP: `dg2_edp_*`
    - HDMI: `dg2_hdmi_*`
  - Table selection and fallback: `intel_mpllb_tables_get()`, `intel_mpllb_calc_state()`.
  - Hardware sequencing: `intel_mpllb_enable()`, `intel_mpllb_disable()`.
  - Readback/verification: `intel_mpllb_calc_port_clock()`, `intel_mpllb_readout_hw_state()`, `intel_mpllb_state_verify()`.
- Dependencies: MMIO helpers (`intel_de_*`), DDI buffer translation, DRM logging, SNPS PHY register definitions, and HDMI PLL runtime calculator from `intel_snps_hdmi_pll.c`.
- Integration role: this is the SNPS-PHY-specific clock/control layer under encoder modesets. It either looks up exact register recipes or computes them, writes them to hardware in the documented order, and verifies the result on DG2.
- Risks:
  - The file is dominated by magic precomputed tables; maintenance risk is primarily data integrity rather than control-flow bugs.
  - `intel_mpllb_calc_state()` does exact `port_clock` matching against tables, so unsupported clocks fail unless HDMI fallback is available.
  - `intel_mpllb_calc_port_clock()` has a visible hardcoded `if (0)` branch for refclk selection; as written it always assumes 100 MHz refclk, which is safe only for the visible path.
  - Enable/disable sequencing is hardware-order dependent and partially relies on firmware/CDCLK cooperation for voltage changes.
- Study notes:
  - The doc comment at top explains the architecture: SNPS PHY uses a dedicated per-port MPLLB instead of the shared DPLL framework.
  - For HDMI, this file prefers static “known-good” table entries and only falls back to the calculator for missing frequencies.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy.h`
- Purpose: exported interface for SNPS PHY support and MPLLB management.
- Important symbols/configuration:
  - Calibration and PSR hooks: `intel_snps_phy_wait_for_calibration()`, `intel_snps_phy_update_psr_power_state()`.
  - PLL lifecycle: `intel_mpllb_calc_state()`, `intel_mpllb_enable()`, `intel_mpllb_disable()`, `intel_mpllb_readout_hw_state()`, `intel_mpllb_calc_port_clock()`.
  - Signal/verification helpers: `intel_snps_phy_set_signal_levels()`, `intel_mpllb_state_verify()`.
- Dependencies: forward declarations for encoder/CRTC/display/MPLLB state types.
- Integration role: defines the callable surface between generic display modeset code and SNPS-specific PHY/PLL handling.
- Risks:
  - API is low-level and sequencing-sensitive; callers need to choose the right moment in the modeset sequence.
- Study notes:
  - This header cleanly separates “PHY programming” from “HDMI PLL math,” which lives in the separate HDMI PLL header.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy_regs.h`
- Purpose: MMIO register and bitfield definitions for Synopsys PHY MPLLB/TX controls.
- Important symbols/configuration:
  - Base/register address builders: `_SNPS_PHY_*`, `_MMIO_SNPS`, `_MMIO_SNPS_LN`.
  - PLL registers: `SNPS_PHY_MPLLB_CP`, `DIV`, `FRACN1`, `FRACN2`, `SSCEN`, `SSCSTEP`, `DIV2`, `REF_CONTROL`.
  - TX controls: `SNPS_PHY_TX_REQ`, `SNPS_PHY_TX_EQ`.
  - Bitfield macros define the software-visible encoding used throughout `intel_snps_phy.c` and `intel_snps_hdmi_pll.c`.
- Dependencies: `intel_display_reg_defs.h` for MMIO/register-field helpers.
- Integration role: serves as the hardware register ABI for SNPS PHY programming and readback.
- Risks:
  - Address macros are nontrivial; errors in base-offset math would corrupt unrelated MMIO.
  - All higher-level PLL tables and algorithms assume these field widths/shifts exactly match hardware.
- Study notes:
  - This header is the glue between computed/table PLL state structs and actual MMIO writes.
  - `SNPS_PHY_TX_EQ_*` fields explain how signal-level tables are packed per lane.
