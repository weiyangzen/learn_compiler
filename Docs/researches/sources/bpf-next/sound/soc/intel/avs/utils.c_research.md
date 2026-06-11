# Research: sources/bpf-next/sound/soc/intel/avs/utils.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/utils.c`
- Purpose: manages firmware module metadata/instance ID allocation and firmware blob caching.
- Important symbols: module lookup helpers (`avs_get_module_entry`, `avs_get_module_id`), IDA lifecycle (`avs_module_ida_alloc`, `avs_module_id_alloc/free`), module-info refresh (`avs_module_info_init/free`), and firmware caching (`avs_request_firmware`, `avs_release_*`).
- Dependencies: module info payload structs from `messages.h`, IDA APIs, firmware APIs, mutex/list management, and `avs_ipc_get_modules_info()`.
- Integration role: shared resource-management layer used by module creation/probe code and firmware loading paths.
- Risks/study notes: module-info refresh can reuse existing IDA arrays when not purging, keyed purely by module table order/count; callers must respect `modres_mutex` assumptions noted on helpers; firmware cache intentionally keeps blobs resident across runtime PM cycles.
