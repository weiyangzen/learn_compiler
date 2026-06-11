# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/find_vma.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/find_vma.c`
Purpose: positive `bpf_find_vma()` callback test from raw tracepoint and perf_event contexts. Key symbols are globals `target_pid`, `d_iname`, `found_vm_exec`, `addr`, `find_zero_ret`, `find_addr_ret`, callback `check_vma()`, and programs `handle_getpid()`/`handle_pe()`; dependencies are task/VMA BTF, `bpf_probe_read_kernel_str()`, and NMI behavior, with study notes on expected `-ENOENT` vs `-EBUSY`.
