# Research: sources/bpf-next/drivers/firmware/arm_scmi/perf.c

Source group: `group-001289-2a5b3f2a34fd`
Grouped report: `Docs/researches/groups/group-001289-2a5b3f2a34fd_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/perf.c`
- Purpose: SCMI Performance protocol implementation for DVFS/performance domains, OPP discovery, fastchannels, and performance-related notifications.
- Important symbols/configuration: `struct scmi_perf_info` holds global protocol state; `struct perf_dom_info` caches per-domain capabilities, OPPs, rate limits, fastchannel pointers, and lookup indices (`opps_by_idx`, `opps_by_lvl`, `opps_by_freq`). Supported protocol version is `0x40000`. `MAX_OPPS` is fixed at 64. Notifications map event IDs through `evt_2_cmd[]`.
- Dependencies: SCMI core transfer/helper ops, `notify.h`, `protocols.h`, `dev_pm_opp`, xarray/hash tables, fastchannel helpers from the core, and SCMI tracepoints.
- Integration role: exports `scmi_perf_proto_ops` for consumers needing domain info, limits, level/frequency control, estimated power, OPP registration, and fast-switch capability. Registers PERF notification descriptors so listeners can receive limit/level change reports.
- Risks: initialization does not check the return values of `scmi_perf_domain_attributes_get()` or `scmi_perf_describe_levels_get()` inside the domain loop, so partial/invalid per-domain state can survive protocol init; level-indexing mode creates multiple parallel lookup spaces and any mismatch yields `-EIO`; `MAX_OPPS` is a hard cap enforced by the iterator path; duplicate OPPs are treated as firmware bugs and mostly skipped.
- Study notes: focus on the version split between pre-v4 and v4 `DESCRIBE_LEVELS`, because it changes whether `indicative_freq` and `level_index` exist. Also note the dual path for control operations: regular SCMI messages vs fastchannel MMIO/doorbell.
