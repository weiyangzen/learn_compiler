# Research: sources/bcc/tests/cc/test_map_in_map.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_map_in_map.cc`
- Purpose: validates map-in-map features for hash-of-maps and array-of-maps, including custom key types and inner-map compatibility checks.
- Important symbols/config: BPF macros `BPF_HASH_OF_MAPS`, `BPF_ARRAY_OF_MAPS`; host API `get_map_in_map_table`, inner-map `get_fd()`, live validation via `attach_kprobe(getuid)`.
- Dependencies: kernel `>=4.11`, `BPF.h`, Catch2, syscall probing.
- Integration role: checks that host-side outer-map updates enforce inner-map type compatibility and that eBPF programs can dereference returned inner maps and mutate them.
- Risks/study notes: compatibility failures are asserted with `res.code() == -1`, so exact status-code contract matters; behavior depends on kernel support for map-in-map and kprobe attach privileges.
