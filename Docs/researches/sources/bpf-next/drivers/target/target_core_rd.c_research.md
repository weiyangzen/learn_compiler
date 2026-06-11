# Research: sources/bpf-next/drivers/target/target_core_rd.c

Source group: `group-003358-9e675b381a62`
Grouped report: `Docs/researches/groups/group-003358-9e675b381a62_research.md`

## `sources/bpf-next/drivers/target/target_core_rd.c`
Implements the in-memory `rd_mcp` ramdisk backend. It allocates page-backed scatterlist tables, serves read/write I/O by memcpy, and optionally maintains separate protection-information storage.

Important symbols: backend lifecycle via `rd_mcp_ops`, memory management helpers (`rd_build_device_space`, `rd_allocate_sgl_table`, `rd_release_device_space`, `rd_get_sg_table`), data path (`rd_execute_rw`), protection path (`rd_build_prot_space`, `rd_do_prot_rw`, `rd_init_prot`, `rd_free_prot`), and configfs parsing/showing (`rd_set/show_configfs_dev_params`).

Dependencies are target-core SBC helpers (`sbc_parse_cdb`, `sbc_dif_verify`, `sbc_dif_copy_prot`, `sbc_get_device_type`), SG iteration APIs, page allocation/mapping, and target backend registration. Unlike `pscsi`, this backend is self-contained and does not rely on lower hardware.

Integration role: provides a simple memory-backed target device with fixed block size and large queue depth, useful for testing or nonpersistent storage. `rd_parse_cdb` delegates opcode parsing to SBC and installs `rd_execute_rw` as the backend read/write engine.

Risks: allocation paths can reserve large numbers of pages and SG tables; `rd_build_device_space()` sets `sg_table_count` before full allocation succeeds, so cleanup correctness depends on partially initialized table state; `RDF_NULLIO` changes semantics by completing I/O without backing storage; protection buffers are sized separately and must stay consistent with `prot_length`/block size. Data movement is page/offset sensitive, so off-by-one issues are worth tracing carefully.

Study notes: the core mental model is “LBA -> byte offset -> page index + page offset -> SG table lookup -> memcpy”. For T10-PI support, pair `rd_do_prot_rw()` with the DIF helpers in `target_core_sbc.c`.
