# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_ksym.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_ksym.c`
Kernel-symbol iterator that prints symbol metadata and computes “max size” by subtracting current from previous symbol value, using `last_sym_value` state across iterations. Role is `iter/ksym` coverage plus exported/module symbol formatting; study note is output depends on `iter->show_value` and module-position markers.
