# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_storage_omem_uncharge.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_storage_omem_uncharge.c`
- Purpose: regression test for socket local storage memory-accounting uncharge on socket destruction.
- Important symbols/configuration: opens `sk_storage_omem_uncharge` skeleton, updates `sk_storage` twice for one socket, attaches probes, then closes the socket and asserts `cookie_found == 2` and `omem == 0` in BSS.
- Dependencies: libbpf skeleton APIs, `SO_COOKIE`, `bpf_map_update_elem`, and `test_progs.h` assertion helpers.
- Integration role: validates that local-storage updates and later socket teardown do not leave outstanding memory charge.
- Risks: very narrow test surface; it assumes the attached BPF side records both updates and final omem state correctly, but the BPF implementation is not visible here.
- Study notes: the comment explicitly says no netns is needed because the socket is standalone and unbound, so the test isolates storage/accounting rather than networking.
