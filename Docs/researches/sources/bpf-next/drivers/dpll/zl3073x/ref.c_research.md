# Research: sources/bpf-next/drivers/dpll/zl3073x/ref.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/ref.c`
Purpose: input-reference cached state management, frequency factorization, and mailbox-based config commit. Important symbols: `zl3073x_ref_freq_factorize()`, `zl3073x_ref_state_fetch()/update()/set()`, special handling for differential N pins sharing P-pin configuration, and dynamic choice between 32-bit and 48-bit phase-comp registers. Integration/risk: referenced by DPLL pin ops and monitoring work; correctness depends on frequency factorization rules and shared differential-pin semantics, which are easy places for hidden hardware-model bugs.
