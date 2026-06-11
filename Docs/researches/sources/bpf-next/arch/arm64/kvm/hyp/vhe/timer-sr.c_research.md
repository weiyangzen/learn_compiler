# Research: sources/bpf-next/arch/arm64/kvm/hyp/vhe/timer-sr.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/timer-sr.c`
- Purpose: minimal VHE timer state helper.
- Important symbol: `__kvm_timer_set_cntvoff()` writes `cntvoff_el2`.
- Integration role: exposes the EL2 timer offset write used elsewhere in the hyp timer code.
- Risks: trivial locally; any bug would be in the callers or architectural assumptions about `CNTVOFF_EL2`.
- Study notes: single-purpose register shim.
