# Research: sources/bpf-next/drivers/cxl/core/hdm.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/hdm.c`
- Owns HDM decoder discovery/programming and DPA resource accounting. It defines the global lock set `struct cxl_rwsem cxl_rwsem` and is the source of decoder enumeration for switch and endpoint ports.
- Key flows are `devm_cxl_setup_hdm()`, `devm_cxl_enumerate_decoders()`, `init_hdm_decoder()`, and the DPA helpers `cxl_dpa_setup()`, `devm_cxl_dpa_reserve()`, `cxl_dpa_alloc()`, `cxl_dpa_free()`. Passthrough and DVSEC-emulated decoders are special cases for missing HDM capability or legacy endpoint configurations.
- Integration spans hardware register parsing (`parse_hdm_decoder_caps()`), decoder object creation (`cxl_switch_decoder_alloc()`, `cxl_endpoint_decoder_alloc()`), endpoint DVSEC metadata from PCI-side code, and DPA/resource tracking used later by poison, tracing, and repair paths.
- Risks/study notes: allocation/commit/free ordering is strict (`port->hdm_end`, `port->commit_end`, decoder id ordering), so out-of-order teardown or programming is treated as busy/error rather than repaired automatically; the skip-accounting logic is subtle and partition-aware by design; committed endpoint decoders reserve DPA as part of enumeration, so discovery errors can leave partially described topology until devm unwind.
