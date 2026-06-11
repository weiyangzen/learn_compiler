# Research: sources/bpf-next/drivers/macintosh/windfarm_pm121.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_pm121.c`
- Purpose: thermal control for `PowerMac12,1` iMac G5 iSight, with hardcoded Darwin-derived loop parameters plus model-specific correction/rubber-banding logic.
- Key symbols: `pm121_correct()`, `pm121_connect()`, `pm121_create_sys_fans()`, `pm121_create_cpu_fans()`, and loop parameter tables `pm121_sys_all_params`, `corrections`, `pm121_connections`.
- Dependencies/integration: uses Windfarm sensors/controls, SMU SDB partitions, and the generic PID helpers. Startup requests multiple helper modules and then registers as a `"windfarm"` platform client.
- Risks: `pm121_connection = &pm121_connections[pm121_mach_model - 2]` assumes only model IDs 2 or 3. `pm121_connect()` appears to fetch `controls[control_id]` instead of the reference control named by `ref_id`, which is suspicious relative to the comments/debug string. Remove path does not release acquired control/sensor refs or free loop state.
