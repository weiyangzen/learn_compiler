# Research: sources/bpf-next/drivers/platform/x86/ayaneo-ec.c

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/ayaneo-ec.c`
- Purpose: platform EC driver for Ayaneo handhelds, exposing fan telemetry/control, battery charge behavior, and “magic module” controller state.
- Important symbols/config:
  - Register map constants (`AYANEO_PWM_*`, `AYANEO_FAN_REG`, `AYANEO_CHARGE_*`, `AYANEO_POWER_REG`, `AYANEO_MODULE_REG`) define the EC ABI.
  - `struct ayaneo_ec_quirk` gates feature subsets per DMI match.
  - `struct ayaneo_ec_platform_data` stores quirk selection, battery hook, lock, and hibernation-restore flags.
- Dependencies/integration:
  - Uses DMI matching, generic `ec_read/ec_write`, hwmon, power-supply extensions, ACPI battery hooks, sysfs groups, and PM freeze/restore.
  - Registers battery behavior as a `power_supply_ext` rather than custom per-battery sysfs.
- Integration role:
  - Normalizes vendor EC registers into standard `hwmon` and `power_supply` interfaces while adding a small custom sysfs group for controller modules.
- Risks:
  - EC semantics are raw register writes; invalid firmware assumptions could directly change charging or controller power state.
  - `restore_pwm` restoration is intentionally deferred until userspace writes PWM again after hibernation; that is safe but non-obvious.
  - `ayaneo_psy_prop_is_writeable()` always returns true, even though only one property is actually supported.
- Study notes:
  - Start with DMI quirk table, then hwmon ops, then battery extension, then PM freeze/restore logic.
  - The hibernation path is a key design detail: it deliberately forces fan auto mode before hibernation to reduce thermal risk if resume fails.
