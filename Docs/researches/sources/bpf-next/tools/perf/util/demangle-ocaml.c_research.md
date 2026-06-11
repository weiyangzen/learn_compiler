# Research: sources/bpf-next/tools/perf/util/demangle-ocaml.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/demangle-ocaml.c`
- Purpose: demangles OCaml compiler symbol names from their mangled linker form.
- Important symbols/config:
  - `ocaml_is_mangled()` recognizes symbols starting with `"caml"` followed by an uppercase letter.
  - `ocaml_demangle_sym()` strips the prefix, turns `"__"` into `"."`, and decodes `"$xx"` hex escapes.
- Dependencies: `util/string2.h` for `hex()`, Linux ctype helpers.
- Integration role: language-specific demangler for OCaml-generated native symbols.
- Risks:
  - Assumes lookahead bytes exist when checking `__` and `$xx`; correctness relies on normal OCaml mangling shapes.
  - Only a subset of OCaml mangling rules visible here is supported.
- Study notes:
  - Output is guaranteed not to exceed input length, so allocation is `strlen(sym) + 1`.
