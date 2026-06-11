# Research: sources/bpf-next/drivers/s390/char/sclp_mem.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_mem.c`
- Purpose: firmware-backed memory hotplug/deconfigure support using SCLP storage assignment commands and a `/sys/firmware/memory/memoryN/` object model.
- Important symbols: storage command words, `struct memory_increment`, `struct sclp_mem`, `sclp_assign_storage()/unassign_storage()/attach_storage()`, `sclp_mem_change_state()`, sysfs attrs `config` and `memmap_on_memory`, and boot-time inventory `sclp_setup_memory()`.
- Dependencies/integration: uses `sclp_sync_request_timeout()`, memory hotplug core (`__add_memory`, `__remove_memory`, `find_memory_block`, `memory_block_size_bytes`), storage-key init, and global facility data in `sclp`.
- Risks: state spans firmware-assigned increments, sysfs config flags, and Linux memory-block state; add/remove paths must hold device-hotplug locking and coordinate with CMMA/KASAN/memmap-on-memory details; attach logic may deconfigure assigned storage on newly attached storage IDs.
- Study notes: standby increments are merged/aligned to memory-block boundaries before sysfs objects are created; configured memory is mirrored into sysfs at init using `for_each_memory_block()`.
