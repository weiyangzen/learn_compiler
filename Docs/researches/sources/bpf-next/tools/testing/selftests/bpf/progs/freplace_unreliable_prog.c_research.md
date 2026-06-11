# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_unreliable_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_unreliable_prog.c`
Purpose: negative freplace BTF-signature test for an unreliable kprobe target. Important symbol is `replace_btf_unreliable_kprobe()` intentionally using `bpf_user_pt_regs_t *ctx` against a mismatched target signature; integration is BTF attach-type validation.
