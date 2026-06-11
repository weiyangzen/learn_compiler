# Research: sources/bpf-next/drivers/hwtracing/ptt/Makefile

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/ptt/Makefile`
- Build glue for the HiSilicon PTT driver.
- Important configuration: `obj-$(CONFIG_HISI_PTT) += hisi_ptt.o`.
- Study note: single-object module, so all behavior resides in `hisi_ptt.c`.
