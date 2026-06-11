# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.h

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.h`
- Public CXGB4-facing CUDBG header defining dump buffer sizing, entity callback type, dump grouping flags, and the exported collection APIs.
- Key symbols are `CUDBG_DUMP_BUFF_SIZE`, `CUDBG_COMPRESS_BUFF_SIZE`, `struct cxgb4_collect_entity`, `enum CXGB4_ETHTOOL_DUMP_FLAGS`, and `CXGB4_ETH_DUMP_ALL`.
- Integration role: bridge between the generic CUDBG library and CXGB4 ethtool/vmcore plumbing. Study note: `CXGB4_ETH_DUMP_ALL` covers HW and memory only, so callers must request flash explicitly if they want serial-flash contents.
