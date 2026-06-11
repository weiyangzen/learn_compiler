# Research: sources/bpf-next/drivers/mfd/altera-sysmgr.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/altera-sysmgr.c`
- Purpose: platform sysmgr/syscon-style driver exposing an Altera/Intel SoCFPGA System Manager regmap, including a special secure-monitor-backed mode for Stratix 10.
- Important symbols: `struct altr_sysmgr`, exported `altr_sysmgr_regmap_lookup_by_phandle()`, SMC-backed `s10_protected_reg_{read,write}()`, shared `altr_sysmgr_regmap_cfg`.
- Dependencies/config: platform MMIO resources, `arm_smccc_smc()` for `altr,sys-mgr-s10`, device lookup by OF node, core init via `core_initcall`.
- Integration role: probe builds a regmap either over MMIO or secure monitor calls, stores it in driver data, and later other drivers can retrieve it by phandle through the exported helper.
- Risks: helper returns `-EPROBE_DEFER` when device is not yet bound, so consumers must handle deferred probing; `pr_err("regmap init failed")` lacks device context; no child devices are created here.
- Study notes: this is infrastructure, not a classic MFD cell container; its main ABI is the exported regmap lookup function.
