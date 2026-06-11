# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-quirk.c

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-quirk.c`
- Sensor-specific deviation layer. It defines hardcoded register sequences and limit overrides for known modules that do not behave well with pure standard CCS/SMIA handling.
- Important helpers/symbols: `ccs_write_addr_8s()` writes arrays of byte registers; exported quirk descriptors are `smiapp_jt8ew9_quirk`, `smiapp_imx125es_quirk`, `smiapp_jt8ev1_quirk`, and `smiapp_tcm8500md_quirk`.
- Quirk behaviors include capability patching (`jt8ew9_limits`, `jt8ev1_limits`, `tcm8500md_limits`), post-power-on magic register programming, pre-stream and post-stream workarounds, and PLL topology adjustment (`jt8ev1_init`).
- Integration role: `ccs_identify_module()` picks a quirk from `ccs_module_idents`, then the core driver invokes the relevant callbacks through `ccs_call_quirk(...)`.
- Dependencies: uses `ccs_replace_limit()`, `ccs_write_addr()`, `ccs.h`, and generated limit IDs from `ccs-limits.h`.
- Risks/study notes: most tables are opaque vendor magic with minimal rationale; several paths are clock-frequency specific, so unsupported `ext_clk` values degrade to warnings rather than a full validated configuration.
