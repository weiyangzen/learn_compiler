# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bench_sockmap_prog.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bench_sockmap_prog.c`
Sockmap benchmark programs for parser/verdict and sk_msg paths, driven by globals `process_byte`, `verdict_dir`, `dropped`, and `pkt_size`, plus `sock_map_rx`/`sock_map_tx`. Integration role is exercising redirect/pass fast paths for stream and sk_msg hooks; risk is deliberate dependence on user-configured globals and hard-coded key `1`.
