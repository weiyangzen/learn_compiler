# Research: sources/bpf-next/arch/powerpc/platforms/ps3/repository.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/repository.c`
- Purpose: LV1 repository access layer for PS3 platform discovery and boot/runtime metadata. `read_node()` is the core primitive; most exported helpers encode repository node names with `make_first_field()`/`make_field()` and decode `v1`/`v2` into bus, device, interrupt, register, storage, memory, SPU, boot-data, BE, and LPM queries.
- Important symbols/config: `PS3_LPAR_ID_CURRENT` vs `PS3_LPAR_ID_PME` selects current partition vs platform-management partition; optional write support is behind `CONFIG_PS3_REPOSITORY_WRITE`; verbose dumps are behind `DEBUG`. `ps3_repository_find_*()` routines provide higher-level enumeration/search, often with hard-coded scan limits of 10 buses/devices/resources.
- Dependencies/integration: wraps LV1 calls such as `lv1_read_repository_node`, `lv1_get_logical_partition_id`, `lv1_create/write/delete_repository_node`; feeds other PS3 subsystems with bus/device topology, SPU resource ids, memory sizing, boot data, and timebase frequency inputs.
- Risks/study notes: many wrappers assign output values even when `read_node()` failed because locals default to 0; callers must honor return codes. Several search loops assume max 10 entries, so limits are ABI/policy-sensitive. `make_first_field()` packs ASCII into a `u64` and mixes in indices/vendor bits, so endianness/layout is worth checking against LV1 conventions.
