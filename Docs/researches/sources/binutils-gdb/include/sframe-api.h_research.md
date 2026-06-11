# Research: sources/binutils-gdb/include/sframe-api.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sframe-api.h`
- Purpose: public consumer/producer API for `libsframe`.
- Important symbols: opaque contexts `sframe_decoder_ctx` / `sframe_encoder_ctx`; user-facing `sframe_frame_row_entry`; error enum generation via `_SFRAME_ERRORS`; full decoder/encoder function set for reading headers, FDEs/FREs, offsets, and serializing output.
- Dependencies: builds on on-disk definitions from `sframe.h`; uses `bool`.
- Integration role: abstracts binary SFrame details so assemblers, linkers, unwinders, and tools can consume rows/function descriptors without manual layout parsing.
- Risks/study notes: several APIs are version-specific (`*_funcdesc_v2`, `*_funcdesc_v3`); some functions intentionally return hypothetical offsets on out-of-range indices while also setting errors, so callers must check `errp`; comments mention ABI-specific semantics (notably s390x RA/FP encoding) that are not obvious from types alone.
