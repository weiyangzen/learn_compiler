# Research: sources/bpf-next/drivers/power/supply/macsmc-power.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/macsmc-power.c`
- Purpose: Apple Silicon SMC battery/AC driver exposing rich telemetry, charge-behavior controls, and critical-battery shutdown handling from Apple SMC keys.
- Important symbols/config: `macsmc_battery_get_status()` is a heuristic over many SMC keys (`CH0R`, `CHCE`, `CHCC`, `AC-i`, `BSFC`, `CHNC`, `CHSC`); battery and AC property lists are built dynamically based on key availability; charge behavior maps to legacy/modern inhibit-force-discharge keys (`CH0I`, `CH0C`, `CHTE`); `critical_work` can trigger `orderly_poweroff()` or `hw_protection_trigger()`.
- Dependencies/integration: depends on parent `apple_smc`, SMC key existence/read/write helpers, the SMC event notifier chain, and platform device `"macsmc-power"`; exposes up to two supplies: `"macsmc-battery"` and `"macsmc-ac"`.
- Risks/study notes: energy properties are approximations derived from a fixed nominal cell voltage constant because the SMC does not expose direct energy accumulators; probe resets several charger-control keys but ignores write failures; event decoding is explicitly heuristic/predicted rather than documented hardware ABI.
