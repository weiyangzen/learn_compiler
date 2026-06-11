# Research: sources/bpf-next/drivers/edac/mem_repair.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/mem_repair.c`
- Purpose: generic EDAC “memory repair” sysfs frontend. It builds per-instance attribute groups (`mem_repair0`, `mem_repair1`, …) and routes reads/writes to driver-provided `edac_mem_repair_ops`.
- Important symbols: `enum edac_mem_repair_attributes` defines the sysfs surface; `edac_repair_type[]` is exported for shared repair-type strings; `MR_ATTR_SHOW`, `MR_ATTR_STORE`, and `MR_DO_OP` generate the sysfs handlers; `mem_repair_attr_visible()` hides unsupported attributes or downgrades RW attributes to RO if only getters exist.
- Dependencies: relies on `struct edac_dev_feat_ctx`, `ctx->mem_repair[inst]`, and callback table `struct edac_mem_repair_ops` from `linux/edac.h`. Uses devres allocation and sysfs helpers.
- Integration role: `edac_mem_repair_get_desc()` is the entry point for client drivers to obtain an attribute group descriptor for one repair instance.
- Risks: no visible bounds check on `instance` vs `ctx->mem_repair[]`; all callbacks are assumed valid once visibility exposes an attribute; `sprintf()` into `name` is safe only if `EDAC_FEAT_NAME_LEN` is large enough.
- Study notes: this is a generic abstraction layer, not a hardware driver; behavior is almost entirely determined by the supplied ops table.
