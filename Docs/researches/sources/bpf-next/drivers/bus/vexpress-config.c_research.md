# Research: sources/bpf-next/drivers/bus/vexpress-config.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/bus/vexpress-config.c`
Purpose: Versatile Express configuration-bus bridge. It exposes sysreg-backed config functions as per-device `regmap`s and populates config-bus children hanging off the bridge.

Important symbols/configuration: `struct vexpress_syscfg` owns MMIO base and a list of active config functions; `struct vexpress_syscfg_func` stores one or more prebuilt `SYS_CFGCTRL_*` templates derived from DT topology and `arm,vexpress-sysreg,func`; `devm_regmap_init_vexpress_config()` is the public entry point child devices use to obtain a regmap through the bridge.

Dependencies: regmap core, OF topology properties (`arm,vexpress,site`, `position`, `dcc`, `arm,vexpress-sysreg,func`, `arm,vexpress,config-bridge`), platform MMIO mapping, and scheduling primitives for long-running config transactions.

Integration role: `vexpress_syscfg_probe()` establishes bridge ops in parent drvdata, detects the master site from hardware, optionally validates DT `arm,hbi`, then populates `arm,vexpress,config-bus` children that reference the current bridge parent. Regmap reads/writes become `vexpress_syscfg_exec()` transactions against `SYS_CFGDATA/CTRL/STAT`.

Risks: transactions are serialized by a global mutex, not per-device; execution can sleep or busy-wait depending on IRQ state; a stuck `SYS_CFGCTRL_START` or missing `COMPLETE` bit yields `-EBUSY`/`-ETIMEDOUT`; the `arm,vexpress-energy` compatibility quirk rewrites templates for legacy DT layouts. There is also list bookkeeping around `regmap_exit()` that must stay consistent with per-function allocations.

Study notes: the critical path is `devm_regmap_init_vexpress_config()` -> `vexpress_syscfg_regmap_init()` -> `regmap_init(..., reg_read/reg_write)`. The bridge is small, but it turns an odd bus protocol into a generic register API for child drivers.
