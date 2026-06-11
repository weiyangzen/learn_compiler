# Research: sources/bpf-next/drivers/regulator/fixed.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/fixed.c`
- Purpose: generic fixed-regulator platform driver supporting plain fixed rails, clock-gated rails, performance-state-backed rails, optional enable GPIOs, and optional under-voltage IRQ reporting.
- Important symbols: `struct fixed_voltage_data` holds runtime descriptor plus optional clock/performance-state bookkeeping; three ops tables cover no-op, clock-enabled, and genpd-performance-state-enabled flavors; `of_get_fixed_voltage_config()` extracts config from DT.
- Configuration: OF compatibles distinguish behavior: `"regulator-fixed"`, `"regulator-fixed-clock"`, and `"regulator-fixed-domain"`; DT may provide fixed voltage via standard regulator constraints, startup/off-on delays, `vin-supply`, enable GPIO, and an optional IRQ.
- Dependencies: regulator core, GPIO consumer API, clock framework, generic PM domains/OPP, OF regulator parsing, threaded IRQs.
- Integration role: probe builds a runtime `regulator_desc` from platform data or DT, acquires optional GPIO/clock/domain backing, registers the fixed provider, and optionally requests an under-voltage IRQ that reports `REGULATOR_EVENT_UNDER_VOLTAGE`.
- Risks/study notes: fixed voltage is rejected if DT min/max constraints differ; enable GPIO lifecycle is intentionally not devm-managed because the regulator core takes ownership; `enable_counter` is software-maintained for clock/domain-backed variants.
