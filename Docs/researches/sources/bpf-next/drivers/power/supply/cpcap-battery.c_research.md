# Research: sources/bpf-next/drivers/power/supply/cpcap-battery.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/cpcap-battery.c`
- Purpose: CPCAP PMIC battery driver using IIO voltage/current/temperature channels plus the PMIC coulomb counter to expose battery state and limited writable charging parameters.
- Important symbols/config: `struct cpcap_battery_config` presets for known battery IDs, `struct cpcap_coulomb_counter_data`, rolling `state[]` snapshots, `cc_lsb` scaling, and IRQ descriptors mapping named platform IRQs to actions such as low-battery warning or poweroff.
- Dependencies/integration: parent CPCAP regmap/vendor detection, IIO channels (`battdetb`, `battp`, `chg_isense`, `batti`), a fixed-name nvmem device for battery ID, a power-supply named `usb` for charger interaction, and platform IRQ resources.
- Behavior: probe detects battery type, registers the battery supply, enables low-battery interrupts, calibrates the coulomb counter, and thereafter derives current/power/capacity from latest/previous CC samples while learning “full” and “empty” anchor points opportunistically at runtime.
- Risks/study notes: `cpcap_battery_detect_battery_type()` is called before `ddata->dev` is assigned, so warning/info paths can dereference a NULL device pointer; capacity and charge reporting return `-ENODATA` until full/empty anchors have been observed; battery ID matching depends on a hard-coded nvmem device name; `external_power_changed` is effectively a no-op.
