# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_map_in_map.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_map_in_map.c`
Purpose: tests BTF-described map-in-map behavior for lookup/update routing and inner-map compatibility checks.

Important symbols/configuration: `test_lookup_update()` loads `test_btf_map_in_map.skel.h`, swaps different inner map FDs into several outer maps, mutates `skel->bss->input`, then verifies expected values landed in selected inner maps. `test_diff_size()` checks which outer maps reject incompatible inner sizes.

Dependencies/integration: depends on the generated skeleton and kernel map-in-map support. `bpf_map_id()` inspects map metadata with `bpf_map_get_info_by_fd()`.

Risks: uses `usleep(1)` as a synchronization nudge after writing BSS inputs, so timing assumptions are implicit. Test semantics depend heavily on the unseen BPF side.

Study notes: visible C side mainly validates control-plane map replacement and compatibility; actual data-path behavior lives in the skeleton program.
