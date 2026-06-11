# Research: sources/bpf-next/drivers/cpuidle/cpuidle-mvebu-v7.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-mvebu-v7.c`
Purpose: Armada 370/38x/XP cpuidle driver family with per-SoC state tables and a platform-supplied suspend callback. Important symbols: `MVEBU_V7_FLAG_DEEP_IDLE`, `mvebu_v7_cpu_suspend`, `mvebu_v7_enter_idle()`, and the three static `cpuidle_driver` tables selected through `platform_device_id.driver_data`. Integration/risk: probe depends on `pdev->id_entry` and platform data; state selection is table-driven, so misbinding the platform ID to the wrong driver changes allowed deep-idle behavior. Study note: this is a concise pattern for one probe function serving several SoC-specific idle tables.
