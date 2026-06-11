# Research: sources/bpf-next/drivers/regulator/tps65218-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65218-regulator.c`
Purpose: TPS65218 PMIC regulator driver covering voltage rails and current-source LS2/LS3 outputs, with protected writes, GO-bit voltage updates for DCDC1/2, suspend strobe control, and silicon-revision-specific shutdown behavior. Important pieces are `tps65218_pmic_set_voltage_sel()`, `tps65218_pmic_set_suspend_disable()`, current-limit handlers for `ls3_currents[]`, and the mixed descriptor table for voltage/current regulators. Dependencies/integration: platform child of TPS65218 MFD, parent helper functions for protected register access, regulator core with linear-range and current-limit support. Risks/study notes: DCDC3 on revision `2.1` is intentionally kept enabled on suspend-disable to avoid reboot-on-poweroff; `strobes[]` are read from `bypass_reg` even for regulators where those fields are zeroed.
