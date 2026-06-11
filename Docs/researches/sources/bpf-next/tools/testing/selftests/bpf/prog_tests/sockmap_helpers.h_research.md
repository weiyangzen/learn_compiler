# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_helpers.h

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_helpers.h`
- Purpose: sockmap-specific helper header layered on top of `socket_helpers.h`.
- Important symbols/configuration: convenience wrappers `xbpf_map_*`, `xbpf_prog_attach/detach2`, pthread wrappers, and `add_to_sockmap()` for inserting two sockets at keys `0` and `1`.
- Dependencies: libbpf map/program APIs, pthreads, and failure-reporting macros from `socket_helpers.h`.
- Integration role: keeps sockmap tests terse and consistent, especially around BPF map/program operations that should abort the current test on failure.
- Risks: wrappers are macro-heavy and return raw syscall/libbpf results, so calling code still needs to handle semantics carefully.
- Study notes: `u32(v)`/`u64(v)` literal helpers are used to create temporary typed keys/values inline without local variables.
