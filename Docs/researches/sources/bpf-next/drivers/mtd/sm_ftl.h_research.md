# Research: sources/bpf-next/drivers/mtd/sm_ftl.h

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/sm_ftl.h`
Purpose: shared definitions for the SmartMedia/xD FTL implementation. Important symbols: `struct ftl_zone`, `struct sm_ftl`, `struct chs_entry`, `SM_FTL_PARTN_BITS`, debug macros, and forward declarations for erase/bad-block/media-check helpers. Integration role: captures FTL runtime state used across `sm_ftl.c`. Study note: `free_sectors` actually stores free blocks, so the field name is slightly misleading.
