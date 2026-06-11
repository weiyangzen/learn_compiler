# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ast.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ast.hpp`
Purpose: AST definitions and helper utilities for the legacy TSDL/CTF 1 parser pipeline.

Important symbols/configuration:
- Large `ctf_node` tagged union representing all parsed TSDL constructs.
- Enums `node_type`, `ctf_unary`, `ctf_unary_link`, `ctf_typedec`, `ctf_typespec` with `format_as()` helpers for logging/formatting.
- `ctf_visitor_generate_ir` context struct owns original CTF IR generation state.
- Helpers `ctf_ast_concatenate_unary_strings()` and `ctf_ast_get_unary_uuid()` extract common semantic forms from unary-expression lists.

Dependencies/integration:
- Depends on GLib lists/strings, old CTF meta structures, and visitors that perform semantic checks and original IR generation.
- This file underpins `ctf-1-metadata-stream-parser.cpp`’s legacy parsing path.

Risks:
- C-style tagged union plus manual list management is error-prone and lifetime-sensitive.
- Incremental parsing behavior is encoded via `visited` flags and visitor conventions, not type-safe ownership.
- Many helper APIs use raw pointers and integer error codes rather than exceptions.

Study notes:
- The AST is designed for the original TSDL parser, not the newer C++ IR style; expect impedance mismatch.
- `EINCOMPLETE` is a parser-specific sentinel used by the incremental metadata append flow.
