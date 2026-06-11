# Research: sources/bpf-next/include/linux/intel_pmt_features.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel_pmt_features.h`
Purpose: capability and feature taxonomy for Intel Platform Monitoring Technology.  
Important symbols: many `PMT_CAP_*` bit definitions, `enum pmt_feature_id`, `enum feature_layout`, `struct pmt_cap`, arrays of exported capability descriptors, and `pmt_feature_id_is_valid()`.  
Dependencies/integration: shared by VSEC/PMT auxiliary drivers and telemetry/crashlog/tracing clients to interpret feature discovery data.  
Risks/study notes: some bit positions are reused across feature classes with different meanings, so interpretation is feature-ID-specific, not globally uniform.
