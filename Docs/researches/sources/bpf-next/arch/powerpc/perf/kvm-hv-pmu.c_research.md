# Research: sources/bpf-next/arch/powerpc/perf/kvm-hv-pmu.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/kvm-hv-pmu.c`
- Purpose: module PMU exposing host-wide nested-KVM-HV statistics as perf events.
- Important symbols/config: event ids `KVMPPC_EVENT_*`, global `l0_stats`, guest-state buffer machinery (`gsm_l0_stats`, `gsb_l0_stats`, `gsp_l0_stats`), and PMU name `kvm-hv`.
- Dependencies: depends on KVM PPC guest-state-buffer APIs (`kvmppc_gsm_*`, `kvmppc_gsb_*`, `kvmppc_gse_*`), nestedv2 detection, and perf software-context PMU support.
- Integration role: registers only when `kvmhv_is_nestedv2()` is true, polls L0 host stats on read/add/del, and exports simple `event=0xNN` sysfs aliases.
- Risks: single global stats buffer protected by a spinlock means all event reads serialize; values are polling-based, not interrupt-driven; hostwide protocol correctness depends on guest-state-buffer helpers not shown here.
- Study notes: the core flow is `kvmppc_pmu_event_update()` -> `kvmppc_update_l0_stats()` -> parse/update `l0_stats` -> delta into perf counters.
