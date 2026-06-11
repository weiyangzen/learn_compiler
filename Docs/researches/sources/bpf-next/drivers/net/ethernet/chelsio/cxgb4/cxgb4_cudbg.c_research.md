# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.c

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.c`
- Top-level CUDBG dispatcher for ethtool and vmcore dumps. It groups entities into HW, memory, and flash sets, computes expected dump size, initializes the CUDBG header, optionally enables zlib compression, and iterates entities while recording per-entity metadata and errors.
- Important symbols are the `cxgb4_collect_*_dump[]` tables, `cxgb4_get_dump_length()`, `cxgb4_cudbg_collect()`, `cxgb4_cudbg_collect_entity()`, `cxgb4_init_ethtool_dump()`, and `cxgb4_cudbg_vmcore_add_dump()`.
- Dependencies are the CUDBG library and the driver’s `adapter`/`vmcoredd` integration. Risks/study notes: `CXGB4_ETH_DUMP_ALL` intentionally excludes flash; entity headers are located by enum ID via `cudbg_get_entity_hdr()`, so `CUDBG_MAX_ENTITY` and enum numbering must remain aligned.
