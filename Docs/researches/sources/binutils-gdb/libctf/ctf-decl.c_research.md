# Research: sources/binutils-gdb/libctf/ctf-decl.c

Source group: `group-000513-ca6435c6962d`
Grouped report: `Docs/researches/groups/group-000513-ca6435c6962d_research.md`

## `sources/binutils-gdb/libctf/ctf-decl.c`
Purpose: Convert CTF type graphs into C declarator-order stacks for later pretty-printing.

- Important symbols:
  - `ctf_decl_init`, `ctf_decl_fini`: lifecycle for `ctf_decl_t`.
  - `ctf_decl_push`: recursively decomposes a type into precedence buckets (`BASE`, `POINTER`, `FUNCTION`, `ARRAY`) plus qualifiers.
  - `ctf_decl_sprintf`, `ctf_decl_buf`: buffered string builder API for the eventual formatter.
- Dependencies:
  - Depends on CTF type queries (`ctf_lookup_by_id`, `ctf_array_info`, `ctf_type_reference`) and list primitives from `ctf-impl.h`.
- Integration role:
  - Supplies the internal representation needed by `ctf_type_name()`-style code to print valid C syntax despite graph/declarator precedence mismatch.
- Risks:
  - Correctness depends on precedence ordering and prepend/append choices; arrays and base qualifiers get special handling to preserve readable/valid output.
  - Slices are intentionally elided from printed syntax, so the display is semantic rather than lossless.
- Study notes:
  - The key trick is “graph order to precedence stacks”, not direct string concatenation.
  - `cd_qualp` tracks the highest currently qualifiable precedence level, which matters for `const`/`volatile` placement.
