# Research: sources/bpf-next/drivers/md/dm-vdo/encodings.c

Source group: `group-002085-c31cc75318e0`
Grouped report: `Docs/researches/groups/group-002085-c31cc75318e0_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/encodings.c`
- Purpose: owns on-disk encoding/decoding, version validation, and layout/config serialization for VDO metadata: geometry blocks, super blocks, block-map pages/state, recovery journal state, slab depot state, layout partitions, and volume/component versions.
- Versioning/schema anchors: constants such as `GEOMETRY_BLOCK_HEADER_5_0`, `VDO_COMPONENT_DATA_41_0`, `VDO_VOLUME_VERSION_67_0`, and `SUPER_BLOCK_HEADER_12_0` define ABI expectations. `validate_version()` and `vdo_validate_header()` enforce exact IDs/versions/sizes and are the main compatibility gatekeepers.
- Geometry/superblock flow: `vdo_encode_volume_geometry()` / `vdo_parse_geometry_block()` manage geometry plus CRC; `vdo_encode_super_block()` / `vdo_decode_super_block()` handle the fixed superblock header/checksum; `vdo_decode_component_states()` and `vdo_encode_component_states()` serialize the nested component payloads.
- Layout/storage modeling: `vdo_initialize_layout()`, `make_partition()`, `allocate_partition()`, and `decode_layout()` define how block map, slab depot, recovery journal, and slab summary partitions occupy the data region. `vdo_get_partition()` / `vdo_get_known_partition()` are the accessor layer the target/admin code uses later.
- Slab/index sizing helpers: `vdo_configure_slab()`, `vdo_configure_slab_depot()`, and `vdo_compute_index_blocks()` convert high-level configuration into precise block counts and thresholds. `vdo_initialize_component_states()` and `vdo_initialize_volume_geometry()` use those helpers to format a fresh volume.
- Integration role: this file is foundational for `dm-vdo-target.c` load/format/grow flows and for any component that reads/writes persistent metadata. It also exposes helpers like `vdo_format_block_map_page()` and `vdo_validate_block_map_page()` for runtime block-map I/O validation.
- Risks: this is ABI-critical code. Any struct/header/version mismatch changes on-disk compatibility. Several size assertions depend on packed structure layouts and fixed offsets; careless field edits will silently corrupt metadata unless all version constants and header sizes are updated together.
- Study notes: start with `vdo_initialize_volume_geometry()`, `vdo_initialize_component_states()`, `vdo_encode_super_block()`, `vdo_decode_component_states()`, and `vdo_validate_component_states()`. For resize behavior, pair layout helpers here with grow logic in `dm-vdo-target.c`.
