# Research: sources/bpf-next/drivers/pinctrl/pinctrl-zynqmp.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-zynqmp.c`
- Purpose: firmware-driven Xilinx ZynqMP/Versal pinctrl driver that queries platform management firmware for pins, groups, functions, and pin configuration capabilities at runtime instead of hardcoding tables.
- Important symbols: `struct zynqmp_pinctrl`, `struct zynqmp_pctrl_group`, `struct zynqmp_pmux_function`; `zynqmp_pinctrl_prepare_pin_desc()` and `versal_pinctrl_prepare_pin_desc()` build pin descriptors; `zynqmp_pinctrl_prepare_function_info()` queries function/group topology; mux/config ops delegate to `zynqmp_pm_pinctrl_*` firmware calls.
- Configuration/data model: groups are discovered by querying per-pin group membership and per-function group IDs, then synthesized into names like `"eth0_0_grp"`. Extra single-pin groups are exposed by making `get_groups_count()` return `ngroups + npins`.
- Dependencies: Xilinx firmware interface (`xlnx-zynqmp.h`), query API `zynqmp_pm_query_data()`, family detection for ZynqMP vs Versal naming/numbering differences, generic pinconf DT map helpers.
- Integration role: thin Linux-side reflection layer over firmware-owned pinmux/pinconf state; Linux names and groups are derived from firmware metadata rather than register definitions.
- Risks: several limits are compile-time fixed (`MAX_GROUP_PIN`, `MAX_PIN_GROUPS`, response widths); firmware returning more data than expected would truncate behavior. `zynqmp_pinconf_cfg_set()` logs errors but returns `0` after the loop even if some config operations failed, which can hide partial failures. Group naming assumes stable firmware ordering.
- Study notes: important pattern is two-pass topology construction: first build groups from per-pin queries, then map those groups into per-function name lists and append single-pin groups for generic pinconf DT usage.
