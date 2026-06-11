# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_obj_pinning.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_obj_pinning.c`
- Purpose: validates pin/get semantics for BPF objects in both mounted bpffs and detached `fsmount`-style BPF FS contexts.
- Important symbols: `bpf_obj_pinning_detached()`, `validate_pin()`, `validate_get()`, `bpf_obj_pinning_mounted()`, and `enum path_kind` covering absolute path, cwd-relative path, and dirfd-relative path.
- Dependencies/config: raw mount syscalls (`fsopen`, `fsconfig`, `fsmount`), `bpf_obj_pin_opts` / `bpf_obj_get_opts` with `BPF_F_PATH_FD`, and simple array maps.
- Integration role: proves that pinning and retrieval can happen without exposing the BPF FS in the global filesystem namespace, and that libbpf path handling works across all three path modes.
- Risks/study notes: detached mount coverage is especially ABI-focused and requires newer mount APIs. Cleanup closes fds but does not expose the detached mount, which is the point of the test.
