# Research: sources/bpf-next/drivers/gpio/gpio-tps65218.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tps65218.c`
- Purpose: 3-line GPO driver for TPS65218 with PMIC-specific request-time setup and per-pin drive-mode policy.
- Important symbols/config: `request()` reconfigures sequencer and mux bits per offset, `set_config()` supports only the open-drain/push-pull cases allowed by hardware wiring.
- Dependencies/integration: uses parent TPS65218 helpers `tps65218_set_bits()` / `tps65218_clear_bits()` with protection level `TPS65218_PROTECT_L1`.
- Risks/study notes: important side effects happen in `request()`, not probe; callers that bypass normal request ownership assumptions may miss required PMIC reconfiguration.
