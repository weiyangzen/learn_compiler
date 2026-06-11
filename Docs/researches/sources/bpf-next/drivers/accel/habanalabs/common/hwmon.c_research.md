# Research: sources/bpf-next/drivers/accel/habanalabs/common/hwmon.c

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/hwmon.c`
- Purpose: bridges device firmware sensor reporting into Linux hwmon, including legacy/new enum compatibility, channel-table construction, and runtime read/write callbacks.
- Important symbols/config: compatibility helpers `fixup_flags_legacy_fw`, `adjust_hwmon_flags`, `fixup_attr_legacy_fw`; builder `hl_build_hwmon_channel_info()`; hwmon ops `hl_read`, `hl_write`, `hl_is_visible`; per-sensor firmware message helpers like `hl_get_temperature`, `hl_set_power`.
- Dependencies: hwmon core, `hdev->asic_funcs->send_cpu_message`, firmware sensor arrays (`struct cpucp_sensor`), and `asic_prop.fw_app_cpu_boot_dev_sts0` feature bit `CPU_BOOT_DEV_STS0_MAP_HWMON_EN`.
- Integration role: at init, the driver converts firmware sensor descriptors into `hwmon_channel_info[]` and registers a hwmon device named from `cpucp_info.card_name`. Runtime sysfs operations translate hwmon enums back into CPUCP opcodes.
- Risks: compatibility logic is subtle because both firmware and kernel enum layouts changed over time; wrong flag/attr fixups would expose broken sysfs attributes. Read helpers zero out returned values on failure after logging, which can hide transient errors from naive userspace polling.
- Study notes: this file is mostly ABI translation. Research the firmware/kernel enum mapping first, then the registration path in `hl_hwmon_init()`.
