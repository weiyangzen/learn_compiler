# Research: sources/binutils-gdb/libsframe/sframe.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/sframe.c`
- Core implementation of libsframe decode, encode, binary search, FRE accessors, endian flipping, and on-disk/in-memory translation for SFrame V2 and V3.
- Central internal model: `sframe_func_desc_entry_int` normalizes V2/V3 FDE data; `sf_fde_tbl` and `sf_fre_tbl` hold variable-length arrays for decoded or to-be-encoded entries.
- Decoder path: validates header, detects foreign endianness via `SFRAME_MAGIC`, optionally flips a copied buffer, populates internal FDE table via `sframe_fde_tbl_init`, and copies raw FRE bytes into `dctx->sfd_fres`.
- Encoder path: builds FDE/FRE tables incrementally, serializes V3 header/FDE-index/FDE-attr/FRE layout, optionally sorts by effective PC, then flips output for foreign-endian ABIs.
- Important APIs visible here: `sframe_decode`, `sframe_find_fre`, `sframe_decoder_get_*`, `sframe_encode`, `sframe_encoder_add_funcdesc_*`, `sframe_encoder_add_fre`, `sframe_encoder_write`, and helper accessors for CFA/FP/RA fields.
- Binary-tooling details: supports PC-relative start addresses, PC-mask repetitive blocks for PLT-like regions, s390x CFA-offset encoding quirks, flex-FDE register/control-word layout, and unaligned on-disk field access.
- Risks: many invariants are enforced with assertions rather than normal errors; unsupported/new versions generally hard-fail. `sframe_decoder_get_fres_buf` dereferences `fdep` before null-check and unconditionally accounts for V3 attr bytes, which is visibly fragile. `sframe_decoder_get_funcdesc_at_index` sets a local error but cannot propagate it. Error handling sometimes normalizes distinct failures into `SFRAME_ERR_BUF_INVAL`/`SFRAME_ERR_DCTX_INVAL`, reducing debuggability.
- Study notes: the most important design choice is the split between stable public structs and version-normalized internal FDE representation; understanding `flip_*`, `sframe_get_fre_*`, and `sframe_find_fre` gives the clearest view of format semantics.
