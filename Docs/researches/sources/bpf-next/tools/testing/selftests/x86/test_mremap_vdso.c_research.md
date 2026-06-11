# Research: sources/bpf-next/tools/testing/selftests/x86/test_mremap_vdso.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/test_mremap_vdso.c`
Purpose: 32-bit selftest that attempts to `mremap()` the vDSO mapping and reports whether kernel policy permits it. Important symbols/config: `PAGE_SIZE`, `try_to_remap()`, `/proc/self/smaps` parser `vdso_sealed()`, `AT_SYSINFO_EHDR`, and kselftest plan/report helpers. Dependencies/integration: fork-based isolation avoids post-remap libc fallout; on i386 child exits via raw `int $0x80` to avoid broken libc state. Risks/study notes: logic skips sealed vDSO mappings and retries larger sizes on `EINVAL`, so the effective kernel contract under study is “partial move may fail, but whole-object move might work”.
