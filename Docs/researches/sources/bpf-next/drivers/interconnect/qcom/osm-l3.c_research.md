# Research: sources/bpf-next/drivers/interconnect/qcom/osm-l3.c

Source group: `group-002040-3a4f47bf067a`
Grouped report: `Docs/researches/groups/group-002040-3a4f47bf067a_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/osm-l3.c`
- Purpose: active interconnect provider for Qualcomm OSM/EPSS L3 paths; unlike the table-only NoC files, this driver reads hardware LUTs and writes a performance-state register based on requested peak bandwidth.
- Important symbols: `qcom_osm_l3_icc_provider` stores MMIO base, parsed LUT frequencies, and the embedded `icc_provider`; `qcom_osm_l3_desc` captures per-compatible register layout; `qcom_osm_l3_set()` converts `dst->peak_bw` to B/s, divides by node bus width, scans `lut_tables`, and writes the selected state.
- Configuration details: supports OSM and EPSS variants via descriptor data (`lut_row_size`, `reg_freq_lut`, `reg_perf_state`). Probe requires `"xo"` and `"alternate"` clocks, checks `REG_ENABLE`, parses up to `LUT_MAX_ENTRIES`, and stops when two consecutive frequencies match.
- Dependencies/integration: uses generic interconnect provider APIs (`icc_provider_init`, `icc_node_create_dyn`, `icc_link_nodes`, `icc_provider_register`) rather than `icc-rpm.h`. Device selection is by `osm_l3_of_match`, with some compatibles sharing the same descriptor.
- Risks: the created link is hardcoded with `MASTER_OSM_L3_APPS` and `SLAVE_OSM_L3`, so EPSS compatibles rely on compatible index layout in the DT binding. `hw_rate`/`xo_rate` are `static` inside probe, so multiple instances share those cached variables. The provider only reacts to peak bandwidth, not average bandwidth.
- Study notes: this is the only file here with real runtime logic and dynamic node creation; it is useful for understanding how non-RPM Qualcomm interconnect providers plug directly into the ICC core.
