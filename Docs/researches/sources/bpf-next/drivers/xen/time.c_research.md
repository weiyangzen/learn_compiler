# Research: sources/bpf-next/drivers/xen/time.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/time.c`
- Purpose: manages Xen vCPU runstate accounting and exposes stolen-time data to Linux paravirt timekeeping.
- Important symbols/configuration: per-CPU `xen_runstate` mirrors Xen-updated `vcpu_runstate_info`; `old_runstate_time` accumulates preserved values across suspend/resume; `xen_steal_clock` is installed via `static_call_update`.
- Dependencies/integration: relies on Xen VCPU hypercalls, per-CPU state, paravirt steal-time static keys, and careful memory-ordering when reading hypervisor-updated structures.
- Risks: correctness is dominated by race-free 64-bit snapshotting of shared state (`get64`, double-read of `state_entry_time`, barriers). Broken snapshot logic would skew scheduler accounting or stolen-time reporting.
- Study notes: `xen_manage_runstate_time()` is the suspend/resume hook: action `-1` snapshots deltas before suspend, action `0` accumulates them after resume. `xen_time_setup_guest()` enables Xen runstate update support and wires stolen-time callbacks into the generic kernel path.
