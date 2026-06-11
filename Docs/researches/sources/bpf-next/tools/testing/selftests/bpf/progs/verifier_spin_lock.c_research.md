# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_spin_lock.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_spin_lock.c`
Purpose: verifies spin-lock rules on map values: proper lock/unlock pairing, no direct lock-field access, no helper calls or `LD_ABS` under lock, lock identity across states, and loop allowance in locked regions. Important symbols: `map_spin_lock`, `struct val { int cnt; struct bpf_spin_lock l; }`, inline-asm failure cases, and one C test using `bpf_for` under lock. Dependencies/integration: built around `bpf_map_lookup_elem`, `bpf_spin_lock`, `bpf_spin_unlock`, and verifier state matching with `BPF_F_TEST_STATE_FREQ`. Risks/study notes: most failures are about control-flow discipline rather than data access; pay special attention to “different lock” identity tracking and why helpers are broadly banned inside locked regions.
