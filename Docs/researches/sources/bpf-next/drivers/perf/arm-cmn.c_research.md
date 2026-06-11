# Research: sources/bpf-next/drivers/perf/arm-cmn.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm-cmn.c`
- Purpose: perf PMU driver for Arm CMN/CI interconnect fabrics (CMN-600/650/700, CI-700, CMN-S3). It discovers the mesh topology from MMIO discovery tables, exposes event/format sysfs ABI, allocates DTM/DTC resources, and integrates with perf uncore PMU APIs.
- Important symbols/configuration: `struct arm_cmn`, `arm_cmn_node`, `arm_cmn_dtm`, `arm_cmn_dtc`, `arm_cmn_hw_event`; event config bitfields (`CMN_CONFIG_*`, watchpoint config in `config1/config2`); model/part/revision enums; topology helpers like `arm_cmn_node_to_xp()`, `arm_cmn_discover()`, `arm_cmn_init_dtcs()`.
- Dependencies/integration: uses platform/OF/ACPI discovery, perf core callbacks (`event_init/add/del/start/stop/read`, txn hooks), CPU hotplug migration, debugfs map dump, and direct MMIO accessors. Sysfs event visibility is runtime-filtered by discovered node types, revision, active ports, and VC counts.
- Risks/constraints: substantial model- and revision-specific behavior; special PMU offsets for CMN-S3; watchpoint allocation/combining rules are easy to break; group validation depends on shared DTM/DTC occupancy/filter state; discovery rejects isolation-enabled systems to avoid lockups and ignores external nodes/bogus child pointers. CMN-600 multi-DTC behavior and mixed node aliases (`RND` -> `RNI`, `CCLA_RNI` split) are subtle.
- Study notes: key control path is `probe -> discover -> init_dtcs -> init_irqs -> perf_pmu_register`; event scheduling is split between local DTM counters feeding global DTC counters; overflow accounting combines DTM snapshots with DTC high bits; sysfs event tables are large generated attribute arrays, so understanding `arm_cmn_filter_sel()` and `arm_cmn_event_attr_is_visible()` is essential before editing event ABI.
