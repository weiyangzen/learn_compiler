# Research: sources/bpf-next/drivers/clk/qcom/apcs-msm8996.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/apcs-msm8996.c`
Purpose: early APCS auxiliary clock setup for MSM8996, forcing a stable fixed-rate `sys_apcs_aux` clock used during CPU cluster PLL bring-up.

Important symbols/configuration:
- Register constants:
  - `APCS_AUX_OFFSET = 0x50`
  - `APCS_AUX_DIV_MASK = GENMASK(17, 16)`
  - divisor programmed to `APCS_AUX_DIV_2`
- Probe:
  - obtains parent regmap
  - programs the divider bits
  - waits `udelay(5)` for hardware-mandated stabilization
  - registers a fixed-rate clock `"sys_apcs_aux"` at 300 MHz
- Uses `postcore_initcall()` instead of standard module macro registration.

Dependencies/integration:
- Depends on parent-provided regmap.
- Exposes the auxiliary CPU-parent clock early enough for other CPU clock setup code to consume it.
- Intentionally avoids a more accurate parent/divider representation and instead publishes a fixed-rate clock for bootstrap simplicity.

Risks:
- Return value of `regmap_read()` is ignored; the code proceeds to `regmap_update_bits()` regardless.
- The fixed 300 MHz rate is an explicit modeling shortcut; if the underlying source changes in future silicon, consumers would still see 300 MHz.
- Early init ordering is deliberate; moving this driver later would risk CPU bootstrap regressions.

Study notes:
- This file is mainly about boot ordering and safe CPU bring-up, not general dynamic clock management.
- The comments explain the design tradeoff unusually clearly: correctness of early registration beats perfect parent modeling.
