# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/security_bpf_map.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/security_bpf_map.c`
Purpose: hook `security_bpf_map` with fmod-ret to selectively deny writable access to one protected map. `prot_status_map` gates enforcement, `prot_map` is protected, `not_prot_map` is not, and `fentry_dummy1()` keeps both maps referenced. Study note: the logic is intentionally narrow and models permission decisions by map identity plus `FMODE_WRITE`.
