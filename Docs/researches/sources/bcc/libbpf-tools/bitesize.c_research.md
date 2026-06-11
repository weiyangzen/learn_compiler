# Research: sources/bcc/libbpf-tools/bitesize.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bitesize.c`
- Purpose/role: configures comm/device filters, loads the request-size histogram program, and prints per-process histograms periodically.
- Key points: disk selection is resolved through `partitions__get_by_name`; `print_log2_hists` iterates map keys by `hist_key.comm`, prints, and deletes entries after each interval. Risks/study notes: userspace copies `env.comm` into rodata with `strncpy`, so filter behavior is bounded by `TASK_COMM_LEN`, and map clearing makes each report interval-local.
