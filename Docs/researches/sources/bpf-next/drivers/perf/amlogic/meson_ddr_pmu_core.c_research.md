# Research: sources/bpf-next/drivers/perf/amlogic/meson_ddr_pmu_core.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/amlogic/meson_ddr_pmu_core.c`
Purpose: generic perf PMU framework for Amlogic DDR bandwidth monitoring, abstracted over a `dmc_hw_info` backend.

Important symbols/configuration: `struct ddr_pmu` contains the perf PMU, `dmc_info`, accumulated counters, CPU-hotplug node/state, and enable flag; event semantics use `attr.config` for counter ID and `config1/config2` as AXI-port bitmaps, capped by `MAX_AXI_PORTS_OF_CHANNEL=4`; `meson_ddr_perf_event_update()` merges previously accumulated IRQ-driven counts (`pmu->counters`) with current hardware snapshot; sysfs exposes `events/`, per-event `.unit`/`.scale`, `format/`, `cpumask`, and `identifier`. `meson_ddr_pmu_create()` sets up IRQ handling, CPU hotplug migration, event attribute tables, and perf registration.

Dependencies: SoC-specific API from `<soc/amlogic/meson_ddr_pmu.h>`: `struct dmc_info`, `struct dmc_hw_info`, counter IDs, channel counts, format attributes, and backend methods like `enable/disable/get_counters/set_axi_filter/irq_handler`.

Integration role: reusable core used by G12-family backends; it owns perf-facing policy while delegating register details to `hw_info`.

Risks: `ddr_perf_events_attrs` and `ddr_perf_format_attr_group.attrs` are global statics mutated at runtime, so multiple heterogeneous PMU instances would share sysfs attribute backing; per-event accumulation model depends on periodic/one-shot interrupt rearming in the backend; event counts are written directly to `event->count` rather than maintaining conventional delta/prev_count state.

Study notes: read alongside the platform header and `meson_g12_ddr_pmu.c`; the core assumes a small number of aggregate counters rather than generic programmable PMU slots.
