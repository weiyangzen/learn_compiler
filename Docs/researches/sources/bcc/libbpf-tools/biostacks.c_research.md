# Research: sources/bcc/libbpf-tools/biostacks.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biostacks.c`
- Purpose/role: userspace front-end that selects tracepoint vs fentry hooks, resolves kernel symbols, waits for a duration/interrupt, then dumps histograms plus initiating stacks.
- Key points: `print_map` walks `obj->maps.hists`, maps `dev` to partition names, resolves kernel IPs with `ksyms__map_addr`, and prints a histogram per unique `rqinfo` key. Risks/study notes: default `env.duration = -1` effectively means “sleep until interrupted”, and the BPF side’s stack-key cardinality can make post-processing expensive.
