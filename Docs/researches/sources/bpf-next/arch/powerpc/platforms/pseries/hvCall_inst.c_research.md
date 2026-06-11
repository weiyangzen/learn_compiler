# Research: sources/bpf-next/arch/powerpc/platforms/pseries/hvCall_inst.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/hvCall_inst.c`
- Purpose: hypervisor-call instrumentation consumer for the tracepoints emitted by `hvCall.S`, exposing per-CPU per-opcode counts and timing in debugfs.
- Important symbols/config: `struct hcall_stats` tracks counts, TB time, PURR time, and per-call start snapshots. `probe_hcall_entry()`/`probe_hcall_exit()` update per-CPU arrays indexed by `opcode / 4`.
- Dependencies/integration: registers with `trace_hcall_entry/exit`; only active when firmware advertises `FW_FEATURE_LPAR`. Creates `debugfs/hcall_inst/cpuN` files backed by a seq-file view.
- Risks/study notes: PURR accounting is conditional on `CPU_FTR_PURR`; unsupported CPUs still expose call count/TB totals. No teardown path is shown because this is platform initcall code, not a loadable module.
