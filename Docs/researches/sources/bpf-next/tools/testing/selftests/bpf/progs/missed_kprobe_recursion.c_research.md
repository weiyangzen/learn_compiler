# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/missed_kprobe_recursion.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/missed_kprobe_recursion.c`
Purpose: larger recursion matrix for missed-kprobe handling. It mixes classic kprobe, `kprobe.multi`, and `kprobe.session` attachments on `bpf_kfunc_common_test`, while another probe path triggers that function. Study note: this expands the recursion test across all major kprobe attach styles.
