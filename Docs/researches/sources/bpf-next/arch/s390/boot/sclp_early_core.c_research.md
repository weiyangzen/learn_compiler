# Research: sources/bpf-next/arch/s390/boot/sclp_early_core.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/sclp_early_core.c`
- Purpose: adapts the generic early SCLP implementation for decompressor needs by supplying a page-aligned, <2GB SCCB buffer.
- Important symbols: includes shared `drivers/s390/char/sclp_early_core.c`; local static buffer `__sclp_early_sccb[EXT_SCCB_READ_SCP]`; `sclp_early_setup_buffer()` calls `sclp_early_set_buffer()`.
- Dependencies/integration: required before early SCLP info reads/console output in `startup.c`.
- Risks/study notes: buffer placement constraint is explicit because SCLP firmware interface has addressing/alignment requirements.
