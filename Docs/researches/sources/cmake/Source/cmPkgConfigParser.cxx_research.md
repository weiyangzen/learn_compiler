# Research: sources/cmake/Source/cmPkgConfigParser.cxx

- Purpose: Implements the llpkgc callback bridge that builds `cmPkgConfigEntry` objects and segmented value tokens.
- Important APIs/data structures: Constructor wires `Settings_` into `llpkgc_init`; callbacks `OnKey`, `OnKeywordComplete`, `OnVariableComplete`, `OnValueLiteral*`, and `OnValueVariable*` mutate `Ptr_`, `Len_`, and append into `Data_.back().Val`.
- Control flow: `Parse` forwards buffers into llpkgc, callback trampolines capture spans, temporary settings swap `on_key`/`on_value_*` to `OnSpanNextTr` while a token is being extended, and completion callbacks finalize either a new entry or a new value segment.
- Dependencies: Depends on llpkgc’s state machine and on the header’s string-view-based storage model.
- Integration points: Produces the entry stream consumed immediately by strict/permissive/best-effort pkg-config resolution.
- Risks: Because values are stored as views into input buffers, a caller that parses into temporary storage and frees it before resolution will leave dangling references; empty literal segments are intentionally skipped, which matters for reconstructing exact whitespace.
- Test/build signals: Good tests should cover multi-buffer parses, variable interpolation tokens, entries without values, and correct toggling back to the original llpkgc callback functions after each token completes.
