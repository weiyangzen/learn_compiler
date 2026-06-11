# Research: sources/binutils-gdb/sim/igen/lf.h

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/igen/lf.h`
- Purpose: public API for the `lf` output abstraction.
- Key symbols/config: opaque `lf`; `lf_file_type` (`lf_is_h`, `lf_is_c`, `lf_is_text`); `lf_file_references` (`lf_include_references`, `lf_omit_references`); printing helpers for boilerplate, file guards, references, and function-type formatting.
- Dependencies/integration: includes `ansidecl.h` for printf attributes and `misc.h` for `line_ref`; consumers only need this header, not `struct _lf`.
- Risks/study notes: the API exposes generator-specific helpers, so this is not a generic stream layer; the presence of `lf_is_text` in the enum but few text-specific code paths in `lf.c` suggests some operations are only valid for C/header outputs.
