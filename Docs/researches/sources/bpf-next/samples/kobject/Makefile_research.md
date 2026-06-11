# Research: sources/bpf-next/samples/kobject/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kobject/Makefile`
- Purpose: builds two sysfs object-model samples.
- Key config: `CONFIG_SAMPLE_KOBJECT` selects `kobject-example.o` and `kset-example.o`.
- Integration: one file demonstrates a simple `kobject`; the other demonstrates `kset` + custom `ktype`.
