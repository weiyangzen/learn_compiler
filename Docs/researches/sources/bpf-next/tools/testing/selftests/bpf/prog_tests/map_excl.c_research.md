# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_excl.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_excl.c`
- Purpose: validates exclusive-map access restrictions tied to a designated BPF program.
- Important symbols/config: `bpf_map__set_exclusive_program()` marks `excl_map`; allowed test autoloads only `should_have_access`, denied test autoloads only `should_not_have_access` and expects `-EACCES`.
- Dependencies/integration: uses `map_excl.skel.h` and skeleton autoload toggling to shape which program references the map at load time.
- Risks/study notes: concise verifier/load-time policy test; useful when studying program-to-map access scoping, but all semantics are enforced during load, not runtime.
