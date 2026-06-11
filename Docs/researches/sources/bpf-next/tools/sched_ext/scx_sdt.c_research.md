# Research: sources/bpf-next/tools/sched_ext/scx_sdt.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_sdt.c`
- Purpose: userspace loader/monitor for `sdt_ops`.
- Important symbols: `help_fmt`, `libbpf_print_fn`, restart loop via `UEI_ECODE_RESTART`, periodic reads from `skel->bss->stat_*` and `alloc_stats`.
- Dependencies: libbpf, `scx/common.h`, generated skeleton `scx_sdt.bpf.skel.h`, shared definitions from `scx_sdt.h`.
- Integration role: opens/loads/attaches the BPF struct_ops scheduler and prints scheduler/allocation counters once per second until signal or UEI exit.
- Risks: no explicit error-path handling around `SCX_OPS_OPEN/LOAD/ATTACH` in visible code; assumes BSS layout matches BPF globals exactly.
- Study notes: this is the consumer for the BPF-side BSS metrics; useful as the reference for which counters are intended to be externally observed.
