# Research: sources/bcc/libbpf-tools/tcpsynbl.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpsynbl.c`
User-space controller for SYN backlog histograms. It parses family/timestamp/interval/count options, enables exactly the desired v4/v6 and fentry/kprobe program variants, then periodically prints and clears the histogram map. Study note: `disable_all_progs()` plus `set_autoload_prog()` is the core attach-selection pattern here.
