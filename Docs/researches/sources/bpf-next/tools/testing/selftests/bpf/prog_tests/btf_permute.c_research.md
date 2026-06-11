# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_permute.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_permute.c`
Purpose: validates `btf__permute()` for both base and split BTFs, including success cases and invalid mappings.

Important symbols/configuration: `permute_base_check()` and `permute_split_check()` encode expected post-permutation layouts. `test_permute_base()` permutes a 6-type base BTF with a full ID map including index 0. `test_permute_split()` permutes only split-local IDs, using `start_id = btf__type_cnt(base_btf)`.

Dependencies/integration: pure libbpf BTF constructor/manipulation test via `btf_helpers.h`.

Risks: exact type-ID and serialization assertions make this brittle to implementation changes. Negative cases codify API rules: no remapping of ID 0 in split context, map size must match scope, no duplicate targets, no mapping into base-ID space from split.

Study notes: this file is the clearest statement of the permutation API contract for split BTFs.
