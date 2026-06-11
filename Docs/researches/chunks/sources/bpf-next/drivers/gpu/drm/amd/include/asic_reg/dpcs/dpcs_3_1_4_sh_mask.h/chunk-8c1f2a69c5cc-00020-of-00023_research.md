## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a bitfield-definition header for AMD DPCS 3.1.4 registers. It contains only preprocessor constants, pairing `__SHIFT` and `_MASK` macros for register fields. In this slice, the file covers three major register families: per-lane always-on digital blocks (`DPCSSYS_CR2_RAWAONLANE3_*`, `DPCSSYS_CR2_RAWAONLANEX_*`), shared supervisor/MPLL control (`DPCSSYS_CR2_SUPX_*`), and per-lane ASIC TX/RX control/power blocks (`DPCSSYS_CR2_LANEX_*`).

Important visible symbol groups:
- `RAWAONLANE3` / `RAWAONLANEX` RX adaptation and calibration fields: `DIG_RX_ADPT_*`, `DIG_FAST_FLAGS*`, `DIG_MPLL_DISABLE`, `DIG_RX_SIGDET_*`, `DIG_FW_*`, `DIG_TXRX_OVRD_IN`, `DIG_LANE_XCVR_MODE_*`. These expose adaptation values, fast-calibration toggles, signal-detect filtering, firmware calibration knobs, and lane mode overrides.
- `SUPX` shared clock/MPLL/analog control: `DIG_REFCLK_OVRD_IN`, `DIG_MPLLA_*`, `DIG_MPLLB_*`, `DIG_SUP_OVRD_*`, `DIG_RTUNE_*`, `DIG_ANA_*`, `DIG_*MPLL_PWR_CTL_*`, `DIG_CLK_RST_*`. These look like top-level PHY supervisor controls for reference clocking, spread-spectrum configuration, MPLL power sequencing/status, bandgap, RTUNE, and analog override/status paths.
- `LANEX` per-lane TX/RX and power-state control: `DIG_ASIC_TX_OVRD_IN_*`, `DIG_ASIC_RX_OVRD_IN_*`, `DIG_ASIC_*_ASIC_IN/OUT`, `DIG_TX_PWRCTL_TX_PSTATE_*`, `DIG_TX_PWRCTL_TX_PWRUP_TIME_*`, `DIG_TX_PWRCTL_DCC_*`, `DIG_TX_CLK_ALIGN_*`. These define the interface between driver-programmed lane state and the PHY’s per-lane TX/RX machinery.

Dependencies and integration role:
- This header depends on companion register-address headers and on call sites that use these masks/shifts to pack and unpack MMIO register values.
- It is part of the low-level hardware ABI between DRM/AMDGPU code and DPCS hardware: higher-level driver code should use these constants when programming PHY clocks, power states, RX adaptation, TX equalization, and calibration flow.
- No executable logic is present here; correctness comes entirely from exact constant values and stable naming.

Risks visible in this chunk:
- Reserved-bit handling is pervasive (`RESERVED_*` fields dominate many registers). Callers must preserve/avoid touching reserved bits or risk undefined hardware behavior.
- The `LANE3` and generic `LANEX` blocks are nearly mirrored; confusing those prefixes would cause writes to the wrong logical register family.
- Many control paths use separate `VAL` and `OVRD_EN` bits; setting a value without enabling override, or enabling override with stale value bits, is an easy integration bug.
- Power/clock state registers expose many timing and FSM-related fields; misuse can create sequencing bugs that are hard to debug.
- This chunk ends mid-symbol (`DPCSSYS_CR2_LANEX_DIG_TX_CLK_ALIGN_TX_C...`), so the visible view is incomplete.

Study notes:
- Read this file as a hardware field catalog, not as code flow. Group analysis by prefix: `RAWAONLANE*` for RX/adaptation, `SUPX` for shared PLL/refclock/analog control, `LANEX` for per-lane TX/RX state.
- The naming convention is consistent: register comment, then field `__SHIFT`, then field `_MASK`. That makes it straightforward to reconstruct each register layout.
- Good anchor registers for understanding the slice are `DIG_FAST_FLAGS*`, `DIG_REFCLK_OVRD_IN`, `DIG_MPLL*_PWR_CTL_*`, `DIG_RTUNE_*`, and `DIG_TX_PWRCTL_TX_PSTATE_*`, because they expose the main calibration, clocking, and power-state concepts.
