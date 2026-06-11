# Research: sources/bpf-next/drivers/edac/imh_base.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/imh_base.c`
- Purpose: new Intel IMH-based server EDAC base for Diamond Rapids-class CPUs, built on top of `skx_common` infrastructure rather than a PCI probe driver.
- Key symbols: `struct local_reg` plus `DEFINE_LOCAL_REG` abstract “local package view” MMIO reads executed on a CPU in the target package; discovery code reads Ubox/PUNIT/SCA/HA registers to find MMIO bases, socket IDs, IMC bitmaps, TOLM/TOHM, and 2LM mode; `imh_get_dimm_config()` delegates DIMM parsing to `skx_get_dimm_info()`.
- Dependencies/integration: uses CPU topology, `smp_call_function_single()`, package-local `ioremap()`, `skx_register_mci()`, `skx_mce_check_error`, and ADXL helpers; module init performs platform gating (`ghes`, hypervisor, CPU match) and registers all controllers directly with EDAC.
- Risks/study notes: successful operation requires at least one online CPU per package for local-view reads; memory-controller discovery is split between north/south IMH and a bitmap-defined physical-to-logical mapping via `skx_set_mc_mapping()`; this file only covers DDR-path discovery even though the shared config structure also has HBM-related fields.
