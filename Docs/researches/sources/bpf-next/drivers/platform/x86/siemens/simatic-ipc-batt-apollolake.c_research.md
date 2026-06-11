# Research: sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-apollolake.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-apollolake.c`
- Purpose: Apollo Lake-specific adapter for Siemens CMOS battery monitoring.
- Important symbols/configuration: `simatic_ipc_batt_gpio_table_127e` maps three GPIO lines across `apollolake-pinctrl.0/.1`; probe/remove simply delegate to the common `simatic_ipc_batt_{probe,remove}()`.
- Dependencies/integration: requires the common battery core and Apollo Lake pinctrl provider; `MODULE_SOFTDEP` reflects that.
- Risks: hardcoded GPIO indices mean this is only valid for the targeted hardware family.
- Study notes: this file is intentionally thin; almost all behavior lives in `simatic-ipc-batt.c`.
