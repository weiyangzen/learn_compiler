# Research: sources/bpf-next/drivers/md/dm-vdo/types.h

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/types.h`
- Purpose: foundational type/enum/struct header for dm-vdo. It defines core scalar aliases, persisted enums, configuration structs, async completion objects, and the `vio` I/O wrapper.
- Key symbols/configuration: persistent/stateful enums (`vdo_state`, `journal_operation`, `partition_id`, `vdo_metadata_type`, `block_mapping_state`); config structs (`slab_config`, `thread_count_config`, `device_config`); async primitives (`vdo_completion`, `vdo_action_fn`, completion priorities); I/O primitive `struct vio`.
- Dependencies/integration: includes Linux bio/block/DM headers and `funnel-queue.h`; nearly every file in this subset depends on it, and `slab-depot.c` relies on both the persisted enums and the completion/vio execution model.
- Risks/study notes: several comments explicitly mark persisted or memcmp’d layouts, so field order and enum values are ABI/on-disk sensitive. Small integer typedefs like `thread_id_t`, `zone_count_t`, and `slab_count_t` bound scale assumptions throughout the subsystem.
