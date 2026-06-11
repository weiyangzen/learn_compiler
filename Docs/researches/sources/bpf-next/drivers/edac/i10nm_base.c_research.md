# Research: sources/bpf-next/drivers/edac/i10nm_base.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/i10nm_base.c`
- Purpose: Intel 10nm server EDAC backend for Icelake Xeon D/X, Sapphire/Emerald Rapids, and Granite Rapids class CPUs, including optional HBM and retry-read-error-log support.
- Important symbols: many PCI/MMIO accessor macros; per-platform `res_config` instances (`i10nm_cfg0`, `i10nm_cfg1`, `spr_cfg`, `gnr_cfg`); retry-read-error-log tables `*_reg_rrl_*`; decode path `i10nm_mc_decode_available()`/`i10nm_mc_decode()`; MMIO discovery via `i10nm_get_imc_num()`, `i10nm_get_ddr_munits()`, `i10nm_get_hbm_munits()`; module params `decoding_via_mca`, `retry_rd_err_log`.
- Dependencies: `skx_common.h` infrastructure for shared Intel server EDAC plumbing, x86 CPU ID matching, MCA/MCE interfaces, PCI config space discovery, EDAC core.
- Integration role: discovers per-socket IMCs, maps IMC MMIO, registers one `mem_ctl_info` per present IMC, hooks MCE decode callbacks, and optionally reads/controls retry-read-error-log registers for extra context.
- Risks: this file is highly stateful and platform-conditional; global `res_cfg`, `i10nm_edac_list`, `mem_cfg_2lm`, and module params drive many branches. Resource discovery failures often abort the whole driver after partial setup, relying on `skx_remove()` to clean up. MCA decode is explicitly disabled for 2LM and DDRT cases.
- Study notes: the Granite Rapids path is special: runtime-discovered DDR IMC count can rewrite `cfg->ddr_imc_num`, then fully rebuild the socket/bus mapping. That is a key control-flow quirk.
