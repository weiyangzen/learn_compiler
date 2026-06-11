# Research: sources/binutils-gdb/gdb/memattr.c

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/memattr.c`
- Purpose: manages memory-region attributes in GDB, including user-defined regions, target-provided maps, CLI commands (`mem`, `info mem`, `enable/disable/delete mem`), and lookup for access policy decisions.
- Important symbols: `user_mem_region_list`, `target_mem_region_list`, active `mem_region_list`, `target_mem_regions_valid`, `inaccessible_by_default`; helpers `require_user_regions`, `require_target_regions`, `create_user_mem_region`, `lookup_mem_region`, `invalidate_target_mem_regions`.
- Core logic: target memory maps are fetched lazily via `target_memory_map()`; any modifying command switches from target-controlled to user-controlled regions, optionally copying the target list first; `lookup_mem_region` returns a real matching region or synthesizes a gap region with either default RAM-like attributes or `mem_attrib::unknown()`.
- CLI behavior: `mem auto` reverts to target-controlled mode; `mem LOW HIGH ...` parses mode/width/cache attributes with alignment checks; enable/disable/delete commands operate by region number and invalidate target dcache.
- Dependencies: target memory-map and cache APIs, CLI command/setshow helpers, `parse_and_eval_address`, `number_or_range_parser`, current inferior arch for display formatting.
- Integration role: provides the policy layer used by memory accesses and memory-map-aware features, bridging target XML maps and user overrides.
- Risks: `lookup_mem_region` linearly scans the active list; overlap checking is local to insertion point and relies on list ordering; `mem_delete` appears to call `erase(it)` after `remove_if`, which erases a single element rather than the whole tail range and may leave stale matches if multiple existed.
- Study notes: understand the dual-source model first: target-supplied map until user edits, then persistent manual copy.
