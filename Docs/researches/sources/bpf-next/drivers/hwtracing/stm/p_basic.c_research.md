# Research: sources/bpf-next/drivers/hwtracing/stm/p_basic.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/p_basic.c`
- Default/basic STM framing protocol driver.
- Important symbols: `basic_write()` uses `stm_data_write()` then terminates with `STP_PACKET_FLAG`; protocol name is `"p_basic"`.
- Integration role: fallback framing used when no protocol suffix is specified in policy names; auto-requested by `stm_core_init()` when enabled.
- Study note: minimal wrapper over raw data packets, useful baseline before studying SyS-T.
