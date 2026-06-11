# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-smp.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-smp.c`
- Purpose: minimal hyp-side copies of SMP/per-CPU topology data.
- Important symbols/config: `hyp_cpu_logical_map[]` caches boot-time online CPU MPIDRs; `cpu_logical_map()` validates index; `kvm_arm_hyp_percpu_base[]` and `__hyp_per_cpu_offset()` compute hyp percpu offsets from host-provided bases and `__per_cpu_start`.
- Dependencies/integration: used by PSCI relay and general percpu access logic.
- Risks/study notes: CPUs not online at KVM init are intentionally unsupported; bad `percpu_base` or logical map population would break secondary CPU bring-up and percpu address translation.
