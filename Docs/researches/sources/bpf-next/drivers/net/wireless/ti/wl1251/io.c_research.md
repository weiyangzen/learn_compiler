# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/io.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/io.c`
- Purpose: translates logical wl1251 memory/register accesses into bus-visible addresses and programs the hardware partition window.
- Important symbols/config: `wl1251_io_reg_table[]` maps abstract `ACX_REG_*` indices to concrete offsets; `wl1251_translate_reg_addr()` handles chip-specific register indirection; `wl1251_set_partition()` defines virtual mem/register windows and writes a `wl1251_partition_set` to `HW_ACCESS_PART0_SIZE_ADDR`.
- Dependencies/integration: uses bus hooks in `wl->if_ops`, constants from `reg.h`/`io.h`, and shared address fields in `struct wl1251`. All higher-level command/RX/TX code routes through these helpers.
- Risks/study notes: address translation assumes caller passes either a table index or a full hardware address; misuse can silently remap. Partition overlap is truncated rather than rejected, so bad callers may proceed with clipped windows.
