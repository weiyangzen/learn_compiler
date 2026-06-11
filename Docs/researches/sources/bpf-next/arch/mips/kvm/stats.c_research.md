# Research: sources/bpf-next/arch/mips/kvm/stats.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/stats.c`
- Purpose: COP0 access-profile string table and dump routine for optional debugging counters.
- Important symbols/config: `kvm_cop0_str[]`, `kvm_mips_dump_stats()`, gated by `CONFIG_KVM_MIPS_DEBUG_COP0_COUNTERS`.
- Dependencies/integration: reads per-vCPU `vcpu->arch.cop0.stat[i][j]`; called from VCPU destroy path in `mips.c`.
- Risks/study notes: low complexity; mainly useful to confirm which COP0 regs a guest exercises. Output format is fixed string-array indexed by register number.
