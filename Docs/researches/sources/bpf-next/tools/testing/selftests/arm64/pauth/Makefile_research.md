# Research: sources/bpf-next/tools/testing/selftests/arm64/pauth/Makefile

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/Makefile`
- Purpose/role: build logic for pointer-authentication selftests, with compiler-feature probing and per-target architecture selection.
- Key symbols/deps/risks: probes GCC support for `-march=armv8.3-a` and `-mbranch-protection=pac-ret`; builds `pac`, `exec_target`, `pac_corruptor.o`, and `helper.o`; deliberately targets `armv8.2-a` for final binaries to avoid mandatory PAC instruction emission in ordinary code paths. Study note: this Makefile is ABI-sensitive and part of test validity, not just build plumbing.
