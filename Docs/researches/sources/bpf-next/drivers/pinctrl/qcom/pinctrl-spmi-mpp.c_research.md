# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-spmi-mpp.c

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-spmi-mpp.c`
Purpose: Qualcomm SPMI PMIC MPP driver for multi-purpose pins that can operate in digital, analog, or current-sink modes, while also acting as GPIOs and IRQ sources.

Important symbols/configuration:
- `struct pmic_mpp_pad` tracks live mode, power source, AMUX routing, analog output level, pullup, sink drive strength, paired mode, and DTEST selection.
- `pmic_mpp_bindings[]` adds custom DT pinconf keys `qcom,amux-route`, `qcom,analog-level`, `qcom,dtest`, and `qcom,paired`.
- `pmic_mpp_write_mode_ctl()` centralizes encoding of mode + selector + output enable into `PMIC_MPP_REG_MODE_CTL`.
- `pmic_mpp_populate()` decodes subtype capabilities, mode, selector, pullup, AMUX, sink, and AOUT state from hardware.
- `pmic_mpp_of_match[]` is the supported PMIC/pin-count table.

Dependencies/integration:
- Built on pinctrl/pinmux/pinconf/gpiolib/regmap plus hierarchical GPIO IRQ support.
- Parent IRQ mapping is fixed to `child_hwirq + 0xc0`, unlike the GPIO driver’s `pid_base`-derived mapping.
- Probe pulls `"reg"` from DT, gets pin count from OF match `.data`, then registers both pinctrl and gpiochip views.

Risks:
- `pmic_mpp_populate()` decodes DTEST with `pad->dtest = sel + 1` when `sel >= PMIC_MPP_SELECTOR_DTEST_FIRST`; encode path uses `DTEST_FIRST + dtest - 1`, so decode is visibly inconsistent.
- `pmic_mpp_direction_output()` ignores its `val` argument; it sets output mode but does not update `pad->out_value`.
- `BUG_ON(npins > ARRAY_SIZE(pmic_mpp_groups))` makes bad match data fatal instead of gracefully failing probe.
- Similar to the GPIO driver, config updates are stateful/sticky; partial config writes can preserve earlier `input_enabled`, `paired`, or `dtest` choices unless explicitly changed.

Study notes:
- This driver’s “function” is coarse (`digital`, `analog`, `sink`); sub-modes like paired mode and DTEST are encoded as pinconf state rather than separate pinmux functions.
- Debug output is useful because it prints the effective mixed-mode state that is otherwise spread across several registers.
