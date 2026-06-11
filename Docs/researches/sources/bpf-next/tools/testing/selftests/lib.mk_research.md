# Research: sources/bpf-next/tools/testing/selftests/lib.mk

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/lib.mk`
- Purpose: common build/run/install framework for kernel selftests outside full kbuild.
- Key symbols/config: LLVM/clang target triple derivation, `CLANG_FLAGS`, `TOOLS_INCLUDES`, `KHDR_INCLUDES`, `TEST_GEN_PROGS`/`TEST_PROGS` families, `RUN_TESTS`, `INSTALL_RULE`, default pattern rules, and `headers` target.
- Dependencies: shell utilities (`rsync`, `readlink`, `printf`), kselftest runner scripts, kernel `usr/include` and `tools/include/uapi`.
- Integration role: central build ABI for many selftest directories; it decides compiler, cross target, include paths, generated outputs, out-of-tree behavior, and install semantics.
- Risks/study notes: subtle environment behavior lives here, especially `OUTPUT`, `ARCH`, `CROSS_COMPILE`, and `LLVM`. Tests that include newer UAPI must add `$(TOOLS_INCLUDES)` explicitly as noted in comments.
