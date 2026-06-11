# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/discovery.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/discovery.c`
Discovers Intel PMT feature tables from `intel_vsec` auxiliary resources, builds per-feature sysfs `kobject`s, and populates a global `pmt_feature_list` used by `intel_pmt_get_features()`. Key pieces are `feature_discovery_table`, `feature_table`, `pmt_feature_get_disc_table()`, `pmt_feature_get_feature_table()`, and the layout-driven sysfs types (`LAYOUT_RMID/WATCHER/COMMAND/CAPS_ONLY` via `feature_layout[]`/`pmt_feature_names[]` from `features.c`); integration is discovery driver probe plus exported feature lookup for telemetry consumers. Risks/study notes: malformed firmware data is mostly skipped, but duplicate detection references `disc_tbl->id` before validating it; resource sizing is checked, but attribute decoding relies on packed in-memory struct layout matching MMIO content.
