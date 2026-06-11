# Research: sources/bpftool/src/common.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/common.c`
- Purpose: shared utility layer for the whole bpftool frontend: error/info printing, bpffs mounting/pinning, FD/object parsing, pinned-object table construction, map/prog lookup helpers, kernel-config reading, and small environment probes like RLIMIT handling.
- Important symbols/config: `p_err()` and `p_info()` centralize human vs JSON output; `known_to_need_rlimit()`/`set_max_rlimit()` implement bpftool’s own memlock-vs-memcg probe; `open_obj_pinned[_any]()`, `prog_parse_fd[s]()`, `map_parse_fd[s]()` are the main object-resolution entry points used by multiple commands.
- Dependencies/integration: relies heavily on libbpf object/query APIs, `/proc/self/fd*`, `/proc/mounts`, sysfs netdev metadata, zlib for compressed kernel config, and the global flags exported by `main.c` (`json_output`, `block_mount`, etc.).
- Risks/study notes: `do_build_table_cb()` always calls `bpf_prog_get_info_by_fd()` and reads a `bpf_prog_info` ID even after filtering for arbitrary `build_fn_type`, so pinned-path indexing looks correct only for program objects and is suspicious for links/maps; `get_fd_type()` infers type by `readlink()` string matching, which is pragmatic but not ABI-strong; `read_kernel_config()` hard-checks the auto-generated header format and skips silently on distro variations.
