# Research: sources/bpf-next/tools/testing/selftests/arm64/Makefile

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/Makefile`
Purpose: top-level arm64 selftest dispatcher. Important configuration is architecture detection, `ARM64_SUBTARGETS` selection only on arm64/aarch64, common include paths, and recursive `all/install/run_tests/emit_tests/clean` targets. Integration role: builds only relevant arm64 subtrees and stays quiet on non-arm64 hosts. Study note: `top_srcdir` and exported `CFLAGS` are set explicitly so nested kselftests can find shared headers even out of tree.
