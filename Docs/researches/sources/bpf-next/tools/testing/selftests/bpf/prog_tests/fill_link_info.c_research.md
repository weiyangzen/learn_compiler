# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fill_link_info.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fill_link_info.c`
Purpose: exercises `bpf_link_get_info_by_fd()` for `BPF_LINK_TYPE_PERF_EVENT`, `KPROBE_MULTI`, and `UPROBE_MULTI`, including positive and invalid-user-buffer paths. Key symbols are `verify_perf_link_info()`, `verify_kmulti_link_info()`, `verify_umulti_link_info()`, `PERF_EVENT_COOKIE`, `kmulti_syms/kmulti_cookies`, and the `.probes` semaphores used to resolve uprobe ref counters. Dependencies: libbpf attach helpers, `trace_helpers.h` kallsyms/ELF helpers, and `test_fill_link_info.skel.h`; it is an ABI-facing regression test for how the kernel fills variable-length link-info payloads. Risks/study notes: architecture-specific `entry_offset` adjustments (`CONFIG_X86_KERNEL_IBT`, PPC64), `kptr_restrict` can hide kprobe addresses, and the repeated “probe once, then supply user buffer and retry” pattern is the main contract under test.
