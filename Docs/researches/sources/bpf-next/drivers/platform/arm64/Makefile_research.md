# Research: sources/bpf-next/drivers/platform/arm64/Makefile

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/arm64/Makefile`
Kbuild file for the arm64 EC-like drivers: each object is compiled behind its matching config symbol (`acer-aspire1-ec.o`, `huawei-gaokun-ec.o`, `lenovo-yoga-c630.o`, `lenovo-thinkpad-t14s.o`). Its only role is mapping Kconfig decisions to object lists.
