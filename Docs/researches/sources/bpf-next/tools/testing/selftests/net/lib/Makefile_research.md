# Research: sources/bpf-next/tools/testing/selftests/net/lib/Makefile

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/Makefile`
Build manifest for the shared net selftest helper directory: sets common `CFLAGS`, exports kernel/user include roots, packages runtime files in `TEST_FILES`, builds helper binaries and BPF objects in `TEST_GEN_FILES`, and exposes Python/shell includes via `TEST_INCLUDES`. It depends on the selftests framework `../../lib.mk` and `../bpf.mk`, so it participates in both native helper and BPF object generation for tests elsewhere in `tools/testing/selftests/net`. Risks: relative include paths are brittle across tree layout changes, and `wildcard *.bpf.c` means any new BPF source here is auto-built. Study note: `ynl` specs and setup scripts are shipped as test assets, not compiled outputs.
