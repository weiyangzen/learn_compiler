# Research: sources/bpf-next/net/openvswitch/meter.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/meter.h`
- Purpose: defines meter data structures, limits, and external APIs.
- Important symbols: `struct dp_meter_band`, `struct dp_meter`, `struct dp_meter_instance`, `struct dp_meter_table`, constants `DP_MAX_BANDS`, `DP_METER_ARRAY_SIZE_MIN`, `DP_METER_NUM_MAX`.
- Dependencies: includes `flow.h` for shared stats type and forward-declares `struct datapath`.
- Integration role: shared state contract between meter control plane and packet execution path.
- Risks: `dp_meter_instance` is an open-addressed-style array without collision chains, so correctness depends on control-plane ID allocation discipline visible elsewhere. `dp_meter` uses bitfields for `kbps` and `keep_stats`.
- Study notes: band stats and meter stats reuse `struct ovs_flow_stats`, so semantics align with ordinary flow counters.
