# Research: sources/bpf-next/drivers/power/supply/pm8916_bms_vm.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/pm8916_bms_vm.c`
- Purpose: minimalist Qualcomm PM8916 VM-BMS battery driver focused on battery voltage and cached open-circuit voltage rather than full fuel-gauge math.
- Important symbols: `struct pm8916_bms_vm_battery`, FIFO/OCV register definitions, `PM8916_BMS_VM_FIFO_COUNT` fixed at 2 due to a hardware quirk, and suspend/resume mode constants for forcing S3.
- Configuration and dependencies: requires parent `regmap`, a `reg` base address property, a named `fifo` IRQ, and `power_supply_get_battery_info()` so health thresholds can use design min/max voltage.
- Integration role: probe validates peripheral type, programs sample intervals and FIFO size, enables the block, snapshots OCV, registers a battery supply, then updates `vbat_now` from FIFO IRQs.
- Power-supply surface: only `STATUS`, `VOLTAGE_NOW`, `VOLTAGE_OCV`, and `HEALTH` are exposed; status is derived from `power_supply_am_i_supplied()` rather than a charger register.
- Risks and study notes: resume reads cached OCV into `tmp` and updates `last_ocv` before checking `ret`, so failed reads can still refresh stale data; OCV is deliberately invalidated after 180 seconds, so userspace must treat it as boot/suspend-derived data.
