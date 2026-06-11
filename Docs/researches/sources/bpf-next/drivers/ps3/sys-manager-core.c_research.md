# Research: sources/bpf-next/drivers/ps3/sys-manager-core.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ps3/sys-manager-core.c`
Purpose: tiny late-binding core for PS3 system-manager power control.

Important symbols/configuration: static `ps3_sys_manager_ops` stores callbacks; `ps3_sys_manager_register_ops()` copies the provider’s ops; `ps3_sys_manager_power_off()`, `restart()`, and `halt()` are exported control entry points.

Dependencies: depends on `struct ps3_sys_manager_ops` and PS3 LV1 pause support from `asm/lv1call.h`/`asm/ps3.h`.

Integration role: lets a loadable sys-manager implementation register platform-specific restart/poweroff hooks while generic callers use stable exported functions.

Risks: no unregister/reset path; callbacks are copied wholesale and assumed valid after registration; halt is an infinite loop after disabling IRQs, so any failed power-off/restart callback becomes terminal.

Study notes: this is an indirection shim, not a full driver. The key design point is static late binding via exported ops.
