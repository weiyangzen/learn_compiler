# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_ddp.c

Source group: `group-003353-faa14b357d8d`
Grouped report: `Docs/researches/groups/group-003353-faa14b357d8d_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_ddp.c`
- Purpose: Direct Data Placement setup/teardown for iSCSI Data-Out. It reserves page-pod space, DMA-maps S/G lists, programs adapter memory with PPOD descriptors, and exposes the DDP tag as the R2T target transfer tag.
- Important symbols/config: `cxgbit_set_one_ppod()`, `cxgbit_ppod_init_idata()`, `cxgbit_ppod_write_idata()`, `cxgbit_ddp_reserve()`, `cxgbit_get_r2t_ttt()`, `cxgbit_unmap_cmd()`, and `cxgbit_ddp_init()`. `DDP_THRESHOLD`, `ULPMEM_IDATA_MAX_NPPODS`, and `ppm->tformat.pgsz_idx_dflt` gate enablement and programming shape.
- Dependencies: `cxgbi_ppm` / pagepod infrastructure, DMA mapping APIs, scatterlists, Chelsio virtual-resource info in `lldi->vr`, and `cxgbit_sock` state from the transport layer.
- Integration role: Called from the `cxgbit` transport after login negotiation and during R2T generation. Successful reserve/programming makes `r2t->targ_xfer_tag` an offload DDP tag instead of a software-only TTT; teardown reverses DMA mapping and ppod reservation when the command completes.
- Risks and study notes: S/G requirements are strict: offsets must be word-aligned, only the first SG may have a nonzero offset, and intermediate entries must be page-sized. Cleanup is safety-biased: if a command is being released before full DDP completion, `cxgbit_unmap_cmd()` aborts the TCP connection to prevent post-free adapter writes.
