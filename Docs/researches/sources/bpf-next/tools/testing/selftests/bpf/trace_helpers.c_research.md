# Research: sources/bpf-next/tools/testing/selftests/bpf/trace_helpers.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/trace_helpers.c`
- Purpose: shared selftest utility layer for kernel symbol lookup, trace pipe reading, uprobe offset calculation, build-id extraction, and enumeration of traceable kernel/user symbols.
- Important symbols/config: global cached `ksyms` guarded by `ksyms_mutex`; `load_kallsyms*_local()`, `ksym_search*_local()`, `kallsyms_find()`, `get_uprobe_offset()`, `get_rel_offset()`, `read_build_id()`, `bpf_get_ksyms()`, `bpf_get_addrs()`. `TRACEFS_PIPE`/`DEBUGFS_PIPE` select tracing mount paths; `PROCMAP_QUERY` branch enables newer VMA ioctl path, with `/proc/self/maps` fallback.
- Dependencies/integration: uses `/proc/kallsyms`, tracing filesystem files, `/proc/self/maps`, `libelf`/`gelf`, libbpf internals (`libbpf_ensure_mem`, `libbpf_get_error`), and libbpf hashmap helpers. `bpf_get_ksyms()` cross-references `available_filter_functions` with sorted kallsyms and de-duplicates via hashmap before handing filtered names to tests.
- Risks: `ksym_cmp()` subtracts addresses and returns `int`, so extreme address deltas could truncate comparator results; `ksym_search_local()` dereferences `syms[start]` in the range-check path and assumes search bounds remain valid; parsing relies on kernel file formats and GNU build-id note layout. There is also architecture-specific PPC64 ABIv2 entry-point handling in `get_uprobe_offset()`, so probe offsets are ABI-sensitive.
- Study notes: good file to understand how selftests bridge user-space test runners with kernel tracing metadata and how LTO `.llvm.<hash>` suffixes are normalized for symbol matching.
