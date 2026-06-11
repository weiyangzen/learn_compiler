# Research: sources/bpf-next/drivers/idle/Makefile

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/idle/Makefile`
- Purpose: build rules for the `drivers/idle` directory subset shown.
- Important configuration: adds `-DDISABLE_BRANCH_PROFILING` when `CONFIG_TRACE_BRANCH_PROFILING` is set because branch profiling is not `noinstr` safe.
- Integration role: builds `intel_idle.o` when `CONFIG_INTEL_IDLE=y/m`.
- Study notes: small but ABI-relevant in the sense that config and compiler flags change the built driver behavior.
