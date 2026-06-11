# Research: sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_getcpu.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_getcpu.c`
Purpose: simple sample/smoke test for resolving and calling vDSO `getcpu`. Important flow: initialize parser from `AT_SYSINFO_EHDR`, resolve `name[4]`, call via `VDSO_CALL`, and print CPU/node. Integration role: minimal per-symbol presence check, useful when debugging parser or symbol mapping issues. Risks/study notes: no syscall cross-check here; a successful call only proves basic symbol resolution and invocation.
