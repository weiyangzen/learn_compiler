# Research: sources/bpf-next/drivers/cxl/core/atl.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/cxl/core/atl.c`
Implements AMD PRM-based address translation from endpoint DPA to SPA/HPA for CXL “normalized addressing” platforms, exposing `cxl_setup_prm_address_translation()` and a root hook `cxl_prm_setup_root()`. The main flow probes PRM support through `acpi_call_prm_handler()`, translates endpoint ranges via `prm_cxl_dpa_spa()`, infers interleave width/granularity from translated addresses, and marks decoders `LOCK` plus `NORMALIZED_ADDRESSING` because the kernel cannot safely reprogram them. Study note: this is intentionally conservative; only passthrough endpoint setup is accepted, complex translated topologies return `-ENXIO`, and the feature is discovery/validation rather than full endpoint-decoder management.
