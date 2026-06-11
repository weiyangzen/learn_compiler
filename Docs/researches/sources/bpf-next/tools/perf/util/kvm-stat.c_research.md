# Research: sources/bpf-next/tools/perf/util/kvm-stat.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat.c`
Generic KVM stat glue that routes per-architecture behavior through tables and helper functions. Key responsibilities are identifying KVM entry/exit events from `e_machine`, extracting exit keys, decoding keys through `exit_reasons_table`, and selecting architecture-specific tracepoint arrays, event-op tables, skip lists, and default-event behavior. Dependencies are `evsel` field extraction, `dwarf-regs` for `EM_*` values, and all architecture backends. Integration role is the central dispatch layer shared by higher-level KVM stat/report code. Risk is primarily unsupported-architecture handling and hard-coded tracepoint field-name contracts.
