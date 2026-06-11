# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/libc-gcs.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/libc-gcs.c`
- Purpose: libc/pthread/harness-based GCS functional tests, including thread inheritance, ptrace access, mapping/pivoting alternate GCS regions, and error cases.
- Important symbols/config: `gcs_recurse()`, `gcs_test_thread()`, `ptrace_read_write`, `map_gcs` fixture variants across sizes/marker/token combinations, `stack_switch`, `stack_overflow`, invalid `map_shadow_stack` and `mprotect` tests.
- Dependencies: pthreads, ptrace, `gcs-util.h`, `kselftest_harness`, HWCAP_GCS.
- Integration role: richest GCS behavioral suite in the subset, covering runtime, mapping ABI, and debugger interaction.
- Risks/study notes: forces GCS on with raw syscall before entering harness because libc may not be GCS-aware; `stack_switch`/`stack_overflow` are especially valuable for understanding cap-token semantics and `GCSPR_EL0` pivot behavior.
