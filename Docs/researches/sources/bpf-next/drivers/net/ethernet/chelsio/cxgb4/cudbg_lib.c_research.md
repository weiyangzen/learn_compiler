# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib.c

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib.c`
- Main CUDBG implementation file. It contains entity sizing (`cudbg_get_entity_length()`), buffer/compression plumbing, firmware-attached vs. backdoor read policy, memory-region discovery, and most `cudbg_collect_*` routines for hardware, firmware, memory, queue, TCAM, and flash dump content.
- Important symbols include the chip-specific indirect-register descriptor tables; `cudbg_fill_meminfo()`, `cudbg_memory_read()`, `cudbg_read_fw_mem()`, `cudbg_collect_dump_context()`, `cudbg_collect_mps_tcam()`, `cudbg_collect_le_tcam()`, `cudbg_collect_qdesc()`, and helper classifiers like `cudbg_fill_le_tcam_info()` and `cudbg_fill_qdesc_num_and_size()`.
- Dependencies are extensive: `cxgb4.h`, `t4_regs.h`, mailbox/PCI/VPD/memory-window helpers, queue structures, ULD state, and zlib wrappers. Risks/study notes: the file is highly hardware-revision-dependent and uses many fallback paths; some collectors intentionally degrade to partial data; `cudbg_collect_qdesc()` caps staging memory to `CUDBG_DUMP_BUFF_SIZE`, so very large live queue state can truncate collection without a strong per-queue error signal.
