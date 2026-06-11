# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_ptr.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_ptr.c`
- Purpose: tests map-pointer handling in a local skeleton (`.lskel`) setup, including ringbuf sizing and a cg_skb program run.
- Important symbols/config: opens `map_ptr_kern.lskel`, overrides `m_ringbuf.max_entries` with `getpagesize()`, writes `page_size` into `.bss`, and expects a nonzero program return from `cg_skb`.
- Dependencies/integration: depends on local-skeleton API shape (`skel->progs.cg_skb.prog_fd`) rather than regular skeleton interfaces.
- Risks/study notes: host side reveals almost nothing about the underlying pointer behavior; useful mainly as an example of mutating map definitions before local-skeleton load.
