# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/telemetry.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/telemetry.c`
Implements the PMT telemetry endpoint namespace on top of generic Intel PMT device creation, tracks endpoints in `telem_array`, exposes registration/read APIs (`pmt_telem_register_endpoint()`, `pmt_telem_read()`, `pmt_telem_read32()`), and enriches endpoints with feature flags via `intel_pmt_get_features()`. Dependencies are `intel_vsec`, PMT discovery, xarray/kref, and lower-level helpers like `intel_pmt_dev_create()`/`pmt_telem_read_mmio()`; integration role is the runtime endpoint service layer for other kernel clients and `intel_pmt_get_regions_by_feature()`. Risks/study notes: `ep->present` is checked before/after reads but removal races are only partially signaled with `-EPIPE`; early-client overlap filtering is hardware-specific and silently skips regions.
