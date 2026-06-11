# Research: sources/bpf-next/drivers/clk/qcom/clk-spmi-pmic-div.c

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-spmi-pmic-div.c`
Purpose: small PMIC SPMI divider-clock driver. It exposes one or more divider outputs backed by PMIC registers and models the hardware-specific enable/disable timing delays around divider changes.

Important symbols/configuration:
- `struct clkdiv` holds `regmap`, per-divider base offset, spinlock, `clk_hw`, and cached CXO period in ns.
- Hardware registers: `REG_DIV_CTL1` stores a 3-bit encoded divider factor; `REG_EN_CTL` bit 7 enables output.
- `div_factor_to_div()` / `div_to_div_factor()` implement the hardware’s encoded power-of-two divider scheme.
- `__spmi_pmic_clkdiv_set_enable_state()` performs the register write then waits `ndelay()` based on divider and CXO period; disable and enable have different formulas.
- `clk_spmi_pmic_div_set_rate()` disables the clock if currently enabled, updates divider bits, then re-enables with the new factor.

Dependencies/integration:
- Depends on parent-device `regmap`, parent `xo` clock rate, DT properties `reg` and `qcom,num-clkdivs`, and common clock framework registration.
- `spmi_pmic_div_clk_hw_get()` intentionally exposes indices starting at 1, matching DT ABI rather than C array numbering.
- Probe allocates a counted flexible array `struct spmi_pmic_div_clk_cc` and registers one clock per 0x100 stride from the base.

Risks:
- `regmap_read()` return codes are ignored in helper paths like `is_spmi_pmic_clkdiv_enabled()` and `spmi_pmic_clkdiv_set_enable_state()`.
- Divider selection rounds to powers of two only; requested rates may be approximated significantly.
- Clock names are generated into a stack buffer and reused through `init.name`; this relies on `devm_clk_hw_register()` consuming/copying name metadata during registration.

Study notes:
- This file is narrower than the RPM drivers: no SoC tables, just a reusable PMIC primitive.
- The most hardware-specific behavior is the timed enable/disable sequencing based on the parent XO period.
