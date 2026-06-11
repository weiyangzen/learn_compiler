# Research: sources/binutils-gdb/libsframe/sframe-impl.h

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/sframe-impl.h`
- Private implementation header shared across library source files; exposes internal decoder/encoder context layouts not meant for public API consumers.
- Key symbols: `sframe_decoder_ctx`, `sframe_encoder_ctx`, opaque forward declarations `sf_fde_tbl`/`sf_fre_tbl`, and `sframe_assert`.
- Dependencies: public ABI/data definitions from `sframe-api.h`, plus `<assert.h>`.
- Integration role: bridges public format structs (`sframe_header`, `sframe_frame_row_entry`) with internal allocation/state used by decode/encode code.
- Decoder context tracks copied/flipped buffers (`sfd_buf`) and decoded FRE/FDE storage; encoder context tracks in-memory tables plus serialized output buffer.
- Risks/study notes: `sframe_assert` is just `assert`, so many internal “must not happen” cases disappear in `NDEBUG` builds; callers must still rely on explicit error paths in `sframe.c`.
