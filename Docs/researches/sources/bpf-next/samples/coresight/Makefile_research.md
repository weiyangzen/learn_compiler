# Research: sources/bpf-next/samples/coresight/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/coresight/Makefile`
- Purpose: builds the CoreSight syscfg sample.
- Key config: `CONFIG_SAMPLE_CORESIGHT_SYSCFG` selects `coresight-cfg-sample.o`; `ccflags-y` adds CoreSight driver headers from `drivers/hwtracing/coresight`.
- Integration: this sample is tightly coupled to internal CoreSight config/syscfg interfaces, not standalone userspace code.
