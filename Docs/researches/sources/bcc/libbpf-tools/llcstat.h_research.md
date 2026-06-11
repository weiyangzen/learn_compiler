# Research: sources/bcc/libbpf-tools/llcstat.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/llcstat.h`
Shared key/value schema for LLC accounting. `struct llcstat_value_info` holds sampled reference/miss totals plus `comm`; `struct llcstat_key_info` distinguishes CPU, PID, and TID. The ABI is simple but important because BPF and user space both depend on exact struct packing for map iteration and output.
