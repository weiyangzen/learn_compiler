# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik.c

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik.c`
- Purpose: top-level Common Islands (CIK) ASIC support for early init, reset, register accessors, clock/programming helpers, PCIe policy, allowed debug register reads, codec capability reporting, and IP-block composition.
- Important symbols/configuration: `cik_query_video_codecs` advertises encode/decode capabilities by ASIC; indirect register accessors `cik_pcie_rreg/wreg`, `cik_smc_rreg/wreg`, `cik_uvd_ctx_rreg/wreg`, `cik_didt_rreg/wreg` install backend hooks into `adev->reg.*`; large `*_golden_*` arrays hold mask/value register programming sequences consumed by `cik_init_golden_registers`; `cik_asic_funcs` publishes the ASIC vtable; `cik_set_ip_blocks` assembles the per-chip IP block stack and chooses DCE/DC/VKMS display implementations.
- Dependencies: broad cross-subsystem coupling to GMC, GFX, IH, SDMA, DCE/DC display, UVD/VCE video, SMU/DPM, PCIe helpers, AtomBIOS clock divider helpers, and kernel PCI APIs.
- Integration role: this is the architectural glue for CIK devices. `cik_common_early_init` sets function pointers and capability flags; `cik_common_hw_init` applies common hardware programming; reset and BIOS-read helpers are called during device bring-up, recovery, and diagnostics.
- Risks: many behaviors are chip- and revision-specific, with hardcoded tables and device IDs; reset selection falls back between BACO and PCI config reset, so misdetected support could strand hardware; `cik_read_register` intentionally restricts readable registers, meaning tooling must stay within this whitelist; PCIe Gen2/Gen3 and ASPM programming directly manipulate link state and can be platform-sensitive.
- Study notes: break the file into domains: accessor hooks, golden-register programming, reset/recovery, clock helpers, PCIe policy, and IP-block assembly. The most integration-critical outputs are `adev->asic_funcs`, `adev->cg_flags/pg_flags`, and the ordered calls in `cik_set_ip_blocks`.
