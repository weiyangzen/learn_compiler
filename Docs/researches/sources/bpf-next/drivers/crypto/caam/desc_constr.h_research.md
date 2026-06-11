# Research: sources/bpf-next/drivers/crypto/caam/desc_constr.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/desc_constr.h`
- Purpose: inline descriptor-building toolkit layered on top of `desc.h`; it turns raw bit definitions into higher-level append/init helpers for job/shared descriptors and protocol blocks.
- Important symbols: `init_job_desc*()`, `append_ptr()`, `append_operation()`, `append_fifo_store()`, sequence-pointer helpers, raw immediate helpers, jump/move target patching, math command builders, `desc_inline_query()`, and `append_proto_dkp()`. Globals `caam_little_end` and `caam_ptr_sz` govern pointer size and immediate layout.
- Dependencies: `desc.h`, `regs.h`, exported globals from `error.c`, and DMA address conversion helpers. It is header-only and widely inlined.
- Integration role: the common construction layer used by RNG, PKC, key-generation, and controller-side DECO execution logic. It hides pointer-size differences and descriptor length bookkeeping.
- Risks: descriptor header length updates happen incrementally and depend on exact word accounting; bugs here propagate everywhere. The helpers rely on global runtime state (`caam_ptr_sz`, endianness), so using them before controller probe would be unsafe.
- Study notes: this is the most important companion to `desc.h`. Understanding `append_cmd` + header word-count mutation explains most CAAM descriptor emitters in the subset.
