# Research: sources/bpf-next/tools/bpf/bpftool/common.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/common.c`
- Purpose: shared utility layer for bpftool covering error/info output, rlimit handling, bpffs/tracefs mounting, pinned-object access, object-type parsing, kernel config reading, and assorted FD/name helpers.
- Important symbols/functions: `p_err()`/`p_info()` centralize human vs JSON diagnostics; `known_to_need_rlimit()` probes whether the kernel still requires `RLIMIT_MEMLOCK`; `open_obj_pinned*()`, `prog_parse_fd*()`, and `map_parse_fd*()` normalize object selection by id/name/tag/pinned path; `read_kernel_config()` parses `/boot/config-*` or `/proc/config.gz`.
- Dependencies: libbpf, zlib, mount/statfs/syscall interfaces, `/proc`/`/sys` file formats, and shared globals/options from `main.h`.
- Integration role: foundational plumbing used broadly across bpftool subcommands.
- Risks/study notes: behavior depends on ambient filesystem mounts and kernel procfs/sysfs formats; name/tag-based object lookup can match multiple objects and forces callers to handle ambiguity; mount helpers deliberately mutate mount propagation and may fail on containerized systems.
