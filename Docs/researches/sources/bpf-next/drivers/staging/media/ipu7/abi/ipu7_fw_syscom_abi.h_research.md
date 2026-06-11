# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_syscom_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_syscom_abi.h`
- Purpose: syscom queue ABI and helpers.
- Important symbols: `struct syscom_queue_params_config`, `struct syscom_config_s`, `struct syscom_queue_indices_s`, helpers `syscom_config_get_queue_configs()` and `_const()`.
- Dependencies: common ABI header.
- Integration role: boot config embeds `syscom_config_s`; runtime code uses the implied trailing array layout to describe queue memory to firmware.
- Risks: helper functions depend on a variable-length struct tail convention; all queue configs must be allocated contiguously after `syscom_config_s`.
- Study notes: this header is the bridge between boot-time queue memory allocation and runtime token ring handling.
