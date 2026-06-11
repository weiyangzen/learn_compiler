# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vcap.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vcap.c`
- Purpose: Implements Ocelot VCAP TCAM programming for ingress/egress ACL blocks (`VCAP_IS1`, `VCAP_IS2`, `VCAP_ES0`), including entry packing, action packing, counter access, rule ordering, and policer/mirror auxiliary resource management.
- Important symbols/configuration: `struct vcap_data` is the software cache for key/mask/action/counter words; `vcap_cmd()` and `vcap_row_cmd()` drive hardware cache <-> TCAM transfers; `vcap_data_offset_get()` computes per-subword offsets based on type-group granularity; `is1_entry_set()`, `is2_entry_set()`, `es0_entry_set()` encode filter structs into block-specific layouts; `ocelot_vcap_filter_add/del/replace/stats_update()` manage ordered rule lists and hardware relocation.
- Dependencies: Relies on `struct vcap_props` metadata from SoC tables, register access helpers like `ocelot_target_{read,write,_rix}`, policer helpers from `ocelot_police.h`, mirror helpers, kernel list/refcount APIs, and protocol/key enums from `<soc/mscc/ocelot_vcap.h>`.
- Integration role: This is the core translation layer between higher-level flower/offload filters and actual switch ACL hardware. `ocelot_vcap_init()` also discovers hardware VCAP geometry at runtime and initializes all blocks.
- Risks: Bit packing is manual and hardware-specific; `GENMASK(width, 0)` in action type encode/decode looks easy to off-by-one if `width` is “bit count” rather than max bit index; IPv6 matching is partial/repacked into IPv4-shaped storage for IS2; delete/add operations rewrite neighboring entries, so counter preservation depends on `vcap_entry_get()`/`vcap_entry_set()` sequencing.
- Study notes: Follow the path `filter -> block list order -> index -> row read/modify/write`. The comments in `ocelot_vcap_detect_constants()` explain the crucial distinction between TCAM row layout and cache register layout.
