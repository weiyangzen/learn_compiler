# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/file.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/file.c`
- Purpose: bulk of `spufs` file semantics: pseudo-files for local store, registers, mailboxes, signals, MFC DMA, stats, debug info, coredump readers, and mmap handlers.
- Important symbols: `struct spufs_attr` and its helpers; many `file_operations` instances; `spufs_ps_fault()` as the generic problem-state VMA fault path; MFC helpers `spufs_check_valid_dma()`, `spufs_mfc_read()`, `spufs_mfc_write()`; exported tables `spufs_dir_contents[]`, `spufs_dir_nosched_contents[]`, `spufs_coredump_read[]`.
- Dependencies/config: deeply depends on `spufs.h`, `spu_context_ops`, saved-vs-live context behavior, Linux seq/poll/mmap APIs, and a large set of SPU ABI constants.
- Integration role: this file defines the actual user-visible `spufs` ABI. `inode.c` only instantiates directory entries from the descriptor tables here.
- Risks: very stateful open/close bookkeeping (`i_openers`, `ctx->{local_store,mfc,cntl,...}`); several poll handlers sleep while holding/depending on `state_mutex`; mmap fault paths may drop `mmap_lock`; DMA validation is manual and partial; saved/live mode branches affect cacheability and PFN choice.
- Study notes: start from `spufs_dir_contents[]` to see the surface area, then trace one representative class each: memory file, mailbox file, DMA file, mmap-backed file, seq/stat file.
