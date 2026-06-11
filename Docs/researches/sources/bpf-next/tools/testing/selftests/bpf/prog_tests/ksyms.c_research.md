# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ksyms.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ksyms.c`
Purpose: validates basic kernel symbol relocation from both ordinary and per-CPU symbols plus BTF file size extraction. Important symbols are `kallsyms_find("bpf_link_fops")`, `kallsyms_find("__per_cpu_start")`, `btf_path = "/sys/kernel/btf/vmlinux"`, and BSS/data outputs like `out__bpf_link_fops` and `out__btf_size`. Dependencies: `test_ksyms.skel.h`, kallsyms availability, and `stat()` on vmlinux BTF. Risks/study notes: this is a small but direct relocation sanity test.
