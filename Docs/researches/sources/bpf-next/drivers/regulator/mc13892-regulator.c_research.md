# Research: sources/bpf-next/drivers/regulator/mc13892-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mc13892-regulator.c`
- Purpose: Freescale MC13892 regulator driver, again on the MC13xxx core, with extra handling for buck “HI” range selection, VCAM mode switching, GPO/power-gate polarity, and silicon-revision-dependent auto mode setup.
- Important symbols/config: `MC13892_SWITCHERS*` defines buck selector and `HI` bit packing; `MC13892_SWxHI_SEL_OFFSET` maps high-range voltages onto table indices; `mc13892_sw_regulator_get_voltage_sel()` / `_set_voltage_sel()` translate between regulator framework selectors and split SWxVSEL/HI hardware encoding.
- Dependencies/integration: built from `mc13892_regulators[]` via `MC13xxx_*` macros; probe reads `MC13892_REVISION`, enables auto switcher mode for specific silicon (`0x45d0`), patches VCAM ops to add `set_mode/get_mode`, then registers DT/platform-selected regulators.
- Risks/study notes: like MC13783, power gates require shadow-state handling. The VCAM ops patch mutates a static/global descriptor at probe time, which is simple but not per-device isolated. The switcher selector path is the key study area because selectors above 1.375 V are represented by a lower raw selector plus the `HI` bit.
