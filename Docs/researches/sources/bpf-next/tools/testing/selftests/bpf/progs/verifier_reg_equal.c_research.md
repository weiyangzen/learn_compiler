# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_reg_equal.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_reg_equal.c`
Purpose: two focused tests for subregister equality propagation when copying `w` regs from `r` regs. Important symbols: `subreg_equality_1/2`, both driven by `bpf_ktime_get_ns`, differing only in whether upper 32 bits are known zero before `w3 = w2`. Dependencies/integration: depends on verifier tracking of scalar IDs/ranges across 32-bit copies in socket programs. Risks/study notes: these are regression probes for a subtle verifier rule, so the main thing to study is why range propagation is legal only when the parent 64-bit reg is known to have zeroed high bits.
