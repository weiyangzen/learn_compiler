# Research: sources/bpf-next/drivers/reset/reset-eic7700.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-eic7700.c`
Purpose: ESWIN EIC7700 reset controller using a large static ID-to-register/bit map.

Important symbols/configuration: `eic7700_reset[]` is the core ABI table generated with `EIC7700_RESET(id, reg, bit)`; assert clears a bit, deassert sets a bit, and `.reset` adds a short 10–15 µs pulse delay. Probe also sets `CLEAR_BOOT_FLAG_BIT` then sleeps 50 ms so some CPU domains can be software-reset later.

Dependencies/integration: Platform driver maps MMIO, wraps it in a regmap with bounded register space, and exposes 1-cell OF reset IDs.

Risks/study notes: The reset count is `ARRAY_SIZE(eic7700_reset)`, so dt-bindings and table order must stay identical. The boot-flag side effect in probe is easy to miss but changes platform reset behavior globally.
