# Research: sources/bpf-next/arch/powerpc/include/asm/lppaca.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/lppaca.h`
Definitions for the PAPR logical partition per-processor area and SLB shadow buffer on Book3S systems. `struct lppaca` documents shared hypervisor/OS fields such as yield state, dispatch timing, register-in-use flags, and DTL index; helpers include `lppaca_of(cpu)` and `lppaca_shared_proc()` on pSeries. Integration role is PPC64 hypervisor ABI/state-sharing for pSeries/KVM-like environments. Risk/study note: the structure size/alignment/non-crossing constraints are externally imposed ABI requirements, so field/layout changes are extremely sensitive.
