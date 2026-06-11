# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_veristat.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_veristat.c`
- Purpose: validates `veristat` CLI support for setting global variables in BPF objects and for reporting errors on bad paths.
- Key symbols: `struct fixture` tracks temp files and chosen `veristat` binary path; `__CHECK_STR` asserts substrings in captured output; tests cover direct `-G` assignments, `@file` input, range errors, unsupported pointer arrays, bad indexes, and missing indexes.
- Execution path: `init_fixture()` locates `./veristat` or `../veristat`, creates temp files, then each subtest shells out via `SYS`/`SYS_FAIL`, reads stdout/stderr from the temp file, and looks for exact textual evidence.
- Dependencies/integration: external binary `veristat`, built object `set_global_vars.bpf.o`, temp-file I/O, and shell execution through harness macros.
- Risks/study notes: assertions are string-based, so output wording is part of the tested interface; `init_fixture()` prints failure if binary is missing but still returns a fixture.
