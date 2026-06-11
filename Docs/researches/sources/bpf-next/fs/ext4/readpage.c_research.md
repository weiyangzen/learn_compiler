# Research: sources/bpf-next/fs/ext4/readpage.c

Source group: `group-003574-ab1b04de7856`
Grouped report: `Docs/researches/groups/group-003574-ab1b04de7856_research.md`

## `sources/bpf-next/fs/ext4/readpage.c`
- Purpose: optimized multipage/folio read path for ext4, replacing generic `mpage` behavior where possible and attaching post-read decryption / fs-verity verification.
- Important symbols: `ext4_mpage_readpages()` maps folios into contiguous BIOs; `bio_post_read_ctx` plus `bio_post_read_processing()` schedule `STEP_DECRYPT` and `STEP_VERITY`; `mpage_end_io()` dispatches either post-read work or plain completion.
- Dependencies: `ext4_map_blocks()` for extent/block mapping, folio APIs, BIO/block crypto APIs, fscrypt, fs-verity, inline-data fallback, and buffer-head fallback `block_read_full_folio()` for complex layouts.
- Integration role: `ext4_read_folio()` and `ext4_readahead()` are the external entry points. The code tries a no-buffer, contiguous-block fast path; unusual layouts such as existing folio buffers, hole-then-data within one folio, or non-contiguous mappings fall back to the older buffer-head read path.
- Correctness behavior: holes are zeroed, fully mapped folios are marked mapped-to-disk, and verity can extend effective readable limit to `s_maxbytes`. Post-read context allocation uses a mempool so decryption/verity work cannot deadlock under memory pressure.
- Risks/study notes: the code intentionally avoids partial-page multi-BIO complexity; encrypted or verity-protected reads are asynchronous through workqueues, and verity must run after decryption. The fallback conditions are central to understanding when ext4 uses the simpler high-performance path versus conservative buffer-head logic.
