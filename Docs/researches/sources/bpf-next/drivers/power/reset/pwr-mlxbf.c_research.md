# Research: sources/bpf-next/drivers/power/reset/pwr-mlxbf.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/pwr-mlxbf.c`
Purpose: Mellanox BlueField power-button/reboot-button event driver.

Important symbols/config: ACPI HID `MLNXBF24` means reboot-button semantics, `MLNXBF29` means shutdown-button semantics; IRQ handler schedules a work item that emits a reboot netlink event or directly calls `orderly_poweroff(true)`.

Dependencies/integration: ACPI companion/HID, GPIO-to-IRQ from ACPI, workqueue helper `devm_work_autocancel()`.

Risks/study notes: this does not directly force reset/poweroff hardware; it feeds higher-level policy (netlink or orderly shutdown), so behavior depends on the rest of the system.
