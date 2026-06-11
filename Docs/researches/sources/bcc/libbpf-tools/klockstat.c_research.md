# Research: sources/bcc/libbpf-tools/klockstat.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/klockstat.c`
User-space reporting and attach-selection layer for lock statistics. It parses filters for PID/TID, caller prefix, specific lock symbol/address, sorting, interval/duration, reset behavior, and per-thread mode; resolves kallsyms for lock APIs and optionally a specific lock; chooses fentry or kprobe variants by toggling autoload on many skeleton programs; optionally loads BTF enum names to pretty-print rtnetlink message types. `print_stats()` reads `stat_map` and `stack_map`, filters by caller prefix using symbolized stack PCs, sorts twice (acquire and hold views), formats time units, and optionally deletes stats when `-R` is set. Dependencies include `ksyms`, `btf`, `ioctl_names.h`, and skeleton maps/programs. Risks/study notes: the tool assumes stack traces contain one of the known lock API symbols and uses that to skip lock wrapper frames; `parse_sorts()` mutates the input argument string in place; if nlmsg name resolution fails, output still works with numeric fallback.
