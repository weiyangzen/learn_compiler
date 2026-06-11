# Research: sources/bpf-next/drivers/platform/x86/oxpec.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/oxpec.c`
- Purpose: platform driver for OneXPlayer/AOKZOE/OrangePi handhelds. It exposes EC-backed fan control via `hwmon`, turbo/turbo-LED sysfs knobs, and battery charge-control extensions via `power_supply_ext`.
- Important symbols/configuration: `enum oxp_board` plus `dmi_table[]` select per-model EC layouts; EC register constants such as `OXP_SENSOR_*`, `OXP_TURBO_*`, `OXP_X1_CHARGE_*`; `oxp_psy_ext` adds `CHARGE_BEHAVIOUR` and `CHARGE_CONTROL_END_THRESHOLD`; `oxp_ec_chip_info` defines `fan` and `pwm` hwmon channels.
- Dependencies/integration: relies on ACPI EC access (`ec_read`, `ec_write`, global ACPI lock), DMI matching, `hwmon`, sysfs attribute groups, and ACPI battery hook registration. Init uses `platform_create_bundle()` only after DMI and CPU vendor checks pass.
- Risks: `read_from_ec()` returns early on `ec_read()` failure without releasing the ACPI global lock; the byte-assembly logic is non-obvious and register-order sensitive; many features branch on global `board`, so a bad DMI match exposes wrong EC registers; `oxp_psy_prop_is_writeable()` always returns true even for unsupported properties.
- Study notes: read the file as three feature blocks: EC helpers, user-facing controls (`tt_toggle`, `tt_led`, hwmon PWM), then battery extension support. The per-board scaling logic in `oxp_pwm_input_{read,write}()` is the main hardware-compatibility layer.
