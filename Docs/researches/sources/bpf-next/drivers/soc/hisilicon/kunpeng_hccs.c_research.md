# Research: sources/bpf-next/drivers/soc/hisilicon/kunpeng_hccs.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/hisilicon/kunpeng_hccs.c`
- Purpose: large ACPI/PCC management driver for Kunpeng HCCS topology discovery, live link/CRC queries, and optional lane power-management controls exposed via sysfs/kobjects.
- Important symbols/config: PCC transport stack around `hccs_pcc_cmd_send()` and version-specific behavior in `hisi04b1_verspec_data` vs `hisi04b2_verspec_data`; topology discovery via `hccs_get_hw_info()`; sysfs trees per chip/die/port; PM control through `dec_lane_of_type`/`inc_lane_of_type`.
- Dependencies/integration: depends on ACPI `_CRS` generic-register resources to obtain PCC channel id, PCC mailbox transport, firmware command protocol described in `kunpeng_hccs.h`, and kobject-based sysfs directories rooted under the device.
- Risks/study notes: concurrency is serialized with `hdev->lock` around firmware commands. Firmware protocol handling validates response lengths and `next_id` progression, which is critical because multi-BD enumeration loops can otherwise spin forever. The sysfs topology is manually managed with many failure paths; study the create/remove symmetry if extending it.
