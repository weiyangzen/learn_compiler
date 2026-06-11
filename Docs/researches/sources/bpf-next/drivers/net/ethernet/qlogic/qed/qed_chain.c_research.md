# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_chain.c

Source group: `group-002613-762b1abe13f1`
Grouped report: `Docs/researches/groups/group-002613-762b1abe13f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_chain.c`
- Purpose: generic DMA-backed ring/chain allocator for QED, supporting three storage modes: single-page, linked-by-next-pointer, and page-block-list (PBL).
- Important symbols/configuration:
  - Initialization core: `qed_chain_init()` computes `elem_per_page`, `usable_per_page`, masks, `capacity`, `size`, and notes whether an external PBL was supplied.
  - Mode-specific allocation/free: `qed_chain_alloc_{single,next_ptr,pbl}()`, `qed_chain_free_{single,next_ptr,pbl}()`.
  - Safety checks: `qed_chain_alloc_sanity_check()` ensures the actual page-rounded chain size fits the selected counter width (`U16` vs `U32`).
  - PBL handling: internal or external PBL table via `chain->pbl_sp.table_{virt,phys}` and per-page bookkeeping in `chain->pbl.pp_addr_tbl`.
  - Next-pointer mode writes trailer elements through `qed_chain_init_next_ptr_elem()` and loops the last page back to the first.
- Dependencies: Linux DMA coherent allocation APIs, `vzalloc/vfree`, chain definitions/macros from `<linux/qed/qed_chain.h>`, and debug logging via `qed_dev_api.h`.
- Integration role: reusable infrastructure for hardware queues/contexts elsewhere in QED; it encapsulates page layout and DMA address bookkeeping independent of specific protocol logic.
- Risks:
  - Allocation partially succeeds page-by-page; callers rely on `qed_chain_free()` for unwind correctness.
  - Arithmetic around page counts and sizes is carefully guarded, but wrong `elem_size/page_size/mode` inputs would corrupt queue geometry.
  - `NEXT_PTR` mode embeds metadata in unusable elements, so consumers must honor `usable_per_page`.
- Study notes: understand the three modes first; the rest of the file is mostly symmetric alloc/free logic. The key conceptual distinction is whether hardware walks the chain through inline next pointers or through an external PBL.
