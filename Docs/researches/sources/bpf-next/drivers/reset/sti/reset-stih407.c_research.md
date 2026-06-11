# Research: sources/bpf-next/drivers/reset/sti/reset-stih407.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/sti/reset-stih407.c`
- Purpose: STiH407-specific syscfg reset/powerdown definitions, expressed as tables consumed by the generic `reset-syscfg` probe.
- Key symbols: macros like `STIH407_PDN_0`, `STIH407_SRST_CORE`, and large channel arrays for powerdown, softreset, and PicoPHY reset; each controller variant sets `wait_for_ack`/`active_low` policy.
- Dependencies/integration: uses DT binding reset IDs from `stih407-resets.h`, syscfg compatible strings naming the backing syscon blocks, and registers a platform driver at `arch_initcall`.
- Risks/study notes: the hardware model distinguishes powerdowns with ack polling from soft resets without ack; most behavior is table-driven, so review should focus on correct compatible/register/bit pairing.
