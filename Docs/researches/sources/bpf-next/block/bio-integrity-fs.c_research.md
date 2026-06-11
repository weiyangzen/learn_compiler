# Research: sources/bpf-next/block/bio-integrity-fs.c

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/bio-integrity-fs.c`
- Purpose: filesystem-facing helpers for allocating, generating, and verifying bio integrity metadata when the filesystem chooses to manage integrity explicitly.
- Important symbols/configuration: `fs_bio_integrity_buf` is a minimal inline container for `bio_integrity_payload` plus one `bio_vec`; `fs_bio_integrity_alloc`, `fs_bio_integrity_free`, `fs_bio_integrity_generate`, and `fs_bio_integrity_verify` are the exported entry points.
- Key logic: allocation is gated by `bio_integrity_action(bio)`. On allocation, the code attaches a BIP, allocates the metadata buffer, and optionally sets default checking flags. Verification explicitly reconstructs `bip->bip_iter` from caller-supplied `sector` and `size`, then returns an errno-converted verification result.
- Dependencies: common block integrity helpers from `blk-integrity.h` / `bio-integrity.h`, plus block core definitions in `blk.h`.
- Integration role: compared with `bio-integrity-auto.c`, this path is meant for filesystem submitters that want explicit lifecycle control. It exports GPL-only generation but keeps free/verify local APIs available within kernel code.
- Risks: `fs_bio_integrity_verify` requires the submitter to preserve original `sector` and `size`; misuse would verify the wrong metadata span. Like the auto path, it clears `bio->bi_integrity` and `REQ_INTEGRITY` on free, so payload ownership is single-use.
- Study notes: this file is intentionally thin. Most real mechanics live in `bio-integrity.c`; the main thing to notice here is the iterator reinitialization contract for post-driver verification.
