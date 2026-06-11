# Research: sources/bpf-next/io_uring/openclose.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/openclose.h`
- Purpose: declaration surface for open/close/pipe/fixed-fd-install helpers.
- Important symbols: prep/issue pairs such as `io_openat_prep()` / `io_openat()`, `io_openat2_*`, `io_close_*`, `io_pipe_*`, and `io_install_fixed_fd_*`; `__io_close_fixed()` is exposed for reuse.
- Dependencies/integration: includes `bpf_filter.h` because `io_openat_bpf_populate()` exports open metadata into the BPF request context.
- Risks/study notes: header shows this module spans both normal fd operations and registered/fixed-file management, so callers need to distinguish plain `fd` vs `file_index` semantics correctly.
