# Research: sources/bpf-next/drivers/iio/common/Makefile

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/Makefile`
Build aggregator for IIO common modules. It emits each common subdirectory unconditionally into `obj-y`, relying on subdirectory-local `obj-$(CONFIG_...)` for actual object selection. Integration role is purely structural. Study note: alphabetical ordering is documented and appears to be maintained.
