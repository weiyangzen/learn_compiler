# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_p9_perf.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_p9_perf.c`
- Purpose: POWER9/POWER10 PMU context switching between host and guest.
- Important symbols: `freeze_pmu()` normalizes PMU state into a safe frozen configuration; `switch_pmu_to_guest()` saves host PMU registers then restores guest PMU state if the guest VPA or `HFSCR_PM` says PMCs are in use; `switch_pmu_to_host()` performs the reverse.
- Dependencies: PMU SPRs (`PMC*`, `MMCR*`, `SIAR/SDAR/SIER*`), `lppaca->pmcregs_in_use`, pseries host hooks, `nesting_enabled()` from the header, and `vcpu->arch.hfscr_permitted`.
- Integration role: called from the POWER9 entry path immediately around guest execution so performance counters are isolated while avoiding unnecessary loads/stores when the guest says PMU state is unused.
- Risks: nested guests and old L1s rely on the `CONFIG_KVM_BOOK3S_HV_NESTED_PMU_WORKAROUND`; incorrect `pmcregs_in_use` mirroring can leak PMU state or lose counts. Architecture 3.1 adds extra MMCR/SIER state that must stay paired.
- Study notes: `HFSCR_PM` is used both as facility permission and as a demand-fault hint to lazily enable/save PMU registers.
