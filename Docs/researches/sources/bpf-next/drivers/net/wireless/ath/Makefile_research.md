# Research: sources/bpf-next/drivers/net/wireless/ath/Makefile

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/Makefile`
- Purpose: build map for the Atheros wireless subtree.
- Important symbols/config: `obj-*` lines connect config symbols to subdirectories and `ath.o`; `ath-objs` defines the shared core object list (`main.o`, `regd.o`, `hw.o`, `key.o`, DFS detectors). `ATH_DEBUG` and `ATH_TRACEPOINTS` append optional objects.
- Dependencies/integration: common ath code is a shared library-like object consumed by multiple Atheros drivers; subdrivers live in separate directories and are built independently from their own Kconfig symbols.
- Risks/study notes: `CFLAGS_trace.o := -I$(src)` is a special include-path adjustment for tracing headers; when tracing problems arise, this Makefile line is relevant.
