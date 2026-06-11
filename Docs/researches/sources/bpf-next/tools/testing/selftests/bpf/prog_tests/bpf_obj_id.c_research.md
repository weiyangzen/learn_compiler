# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_obj_id.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_obj_id.c`
- Purpose: UAPI regression test for BPF prog/map/link ID enumeration and info retrieval.
- Important symbols: `serial_test_bpf_obj_id()`, arrays of `prog_infos`, `map_infos`, `link_infos`, and loops over `bpf_*_get_next_id()`.
- Dependencies/config: loads `./test_obj_id.bpf.o` as a raw tracepoint program, attaches it, writes to its array map, and inspects returned info fields including names, IDs, map IDs, load time, UID, xlated/jited instruction buffers, and raw-tracepoint target name.
- Integration role: exercises both per-FD info APIs and global ID iteration APIs, including negative cases like `id=0` and `nr_map_ids=1` with `map_ids=NULL`.
- Risks/study notes: time comparison uses `CLOCK_REALTIME` and `CLOCK_BOOTTIME` to reconstruct absolute load time with a tolerance window. Some memcmp-based checks are brittle if kernel info structs gain nonzero padding differences.
