# Research: sources/bpf-next/drivers/soc/samsung/exynos-regulator-coupler.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos-regulator-coupler.c`
Purpose: Exynos-specific regulator coupler that balances voltages across coupled rails while preserving current voltage when consumers have not yet imposed constraints.

Important symbols/configuration: `regulator_get_optimal_voltage()` derives target bounds from all coupled regulators, uses current voltages when consumers provide no minimum, enforces `max_spread`, and reports whether a regulator is already “done”. `exynos_coupler_balance_voltage()` repeatedly picks the coupled regulator with the largest delta to its optimal voltage and steps it toward balance. Registration happens only on `samsung,exynos5800`.

Dependencies/integration: Regulator core internals (`coupling_desc`, `regulator_check_consumers`, `regulator_set_voltage_rdev`).

Risks/study notes: This is a policy override of generic regulator-core coupling logic; it assumes kernel-internal regulator APIs and coupling semantics. The iterative algorithm depends on all coupled rdev mutexes being held by the caller.
