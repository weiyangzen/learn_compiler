# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_gotox.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_gotox.c`
- Purpose: validates indirect-jump / jump-table support using `BPF_MAP_TYPE_INSN_ARRAY`, including verifier offset rules and libbpf map dedup behavior.
- Important symbols: `check_one_switch()`, `check_two_switches()`, `check_big_jump_table()`, `check_one_map_two_jumps()`, `check_ldimm64_off_load()`, `check_ldimm64_off_gotox()`, `check_ldimm64_off_gotox_llvm()`. Core helpers are `create_jt_map()`, `prog_load()`, `allow_offsets()`, `reject_offsets()`.
- Dependencies/config: uses `bpf_gotox.skel.h`, raw program load/test-run syscalls, `BPF_MAP_TYPE_INSN_ARRAY`, and program/map info inspection to ensure only one insn-array map exists for shared jump tables.
- Integration role: mixes skeleton-backed behavioral tests with raw handcrafted instruction streams to probe verifier acceptance boundaries for map-value-based jump offsets.
- Risks/study notes: highly verifier-ABI sensitive. The negative-offset and alignment rules are encoded precisely; any verifier relaxation/tightening will move these expectations. `skel->data->skip` gates unsupported environments.
