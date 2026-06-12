# Research: sources/gcc/gcc/algol68/a68-parser-extract.cc

## Purpose
This file performs phrase-level extraction of declarations before full bottom-up reduction. It scans raw or partially reduced phrases to discover indicants, module revelations, priorities, operators, labels, and identifier declarations early enough to support Mailloux-style forward use and correct interpretation of bold tags and operators.

## Important APIs/data structures
- Public entry points:
  - `a68_extract_revelation(...)` in node-based and table/line-based forms imports a module interface and installs its exports.
  - `a68_extract_indicants(NODE_T *p)`, `a68_extract_priorities(NODE_T *p)`, `a68_extract_operators(NODE_T *p)`, `a68_extract_labels(NODE_T *p, int expect)`, and `a68_extract_declarations(NODE_T *p)`.
  - `a68_elaborate_bold_tags(NODE_T *p)` rewrites `BOLD_TAG` nodes into `INDICANT`, `OPERATOR`, `MODULE_INDICANT`, or `LANGUAGE_INDICANT`.
- Support helpers:
  - `find_tag_definition`, `skip_module_text`, `skip_unit`, `skip_pack_declarer`, `insert_alt_equals`, and `detect_redefined_keyword`.
  - Local declaration scanners `extract_identities`, `extract_variables`, `extract_proc_identities`, and `extract_proc_variables`.
- Core state flows through `TABLE_T`, `TAG_T`, `MOIF_T`, `EXTRACT_T`, `MOID_T`, and mutable `NODE_T` phrases.

## Control flow
- Module revelation extraction opens a `MOIF_T` packet, optionally records it on a module tag, registers imported modes globally so pointer identity remains canonical, recursively extracts publicized modules, and then synthesizes/imports tags for indicants, priorities, identifiers, and operators into the current lexical level.
- `a68_extract_indicants` scans for:
  - access clauses, which imply module indicants and may trigger revelation import,
  - `MODULE` declarations, which mark defining module indicants and skip over module texts,
  - `MODE` declarations, which add indicant tags plus corresponding `INDICANT` modes to the global mode list.
- `a68_extract_priorities` handles several malformed and normalized spellings of operator priority declarations, including scanner ambiguity where an operator token may include a trailing `=`.
- `a68_extract_operators` similarly samples operator declarations, records their symbol-table entries, tracks whether they are procedural (`in_proc`) based on whether an operator plan was present, and rewrites declaration syntax to use `ALT_EQUALS_SYMBOL`.
- `a68_elaborate_bold_tags` runs after sampling definitions so a bare bold token can be reclassified using enclosing symbol tables or, in the `NEST` case, validated as a language indicant.
- `a68_extract_declarations` schedules declaration extraction in four passes, then normalizes `=` tokens by distinguishing operator meanings from declaration equal signs, synthesizes `QUALIFIER` nodes for `LOC`/`HEAP`, and assigns operator priorities from the symbol table.

## Dependencies
- Includes `a68.h` and `a68-pretty-print.h`.
- Depends on module-interface loading helpers such as `a68_open_packet`, symbol mangling/demangling, token interning via `a68_add_token`, and symbol-table insertion/search helpers like `a68_add_tag` and `a68_find_tag_global`.
- Cooperates closely with `a68-parser-bottom-up.cc`, which calls these extractors before reduction stages.
- Uses mode helpers from `a68-parser-modes.cc` indirectly through `a68_add_mode` and `a68_register_extra_mode`.

## Integration points
- This file is the bridge between raw token phrases and later grammar reduction, because it pre-populates lexical environments needed to parse declarers, operators, labels, and module accesses correctly.
- Imported `MOIF_T` content becomes part of the current scope and later semantic/mode passes consume the inserted tags and modes.
- The distinction between `EQUALS_SYMBOL`, `ALT_EQUALS_SYMBOL`, `OPERATOR`, and `DEFINING_OPERATOR` here directly affects expression parsing and declaration parsing downstream.

## Risks
- Extraction is intentionally heuristic and syntax-driven; malformed phrases can still mutate attributes in ways that affect later reductions.
- Scanner ambiguity around operators ending in `=` is resolved here by token surgery, so off-by-one or malformed-symbol handling is fragile.
- Module revelation import mutates global mode state and relies on pointer-identity deduplication; ordering mistakes could break mode equivalence assumptions elsewhere.
- Many recovery paths rewrite declaration syntax after emitting an error, which is useful pragmatically but increases the chance of follow-on misclassification if the phrase shape is unexpected.

## Test/build signals
- Build signal is successful compilation with symbol-table, MOIF, and mode-management APIs available.
- Runtime signals include:
  - correct forward recognition of modes/operators before full parsing,
  - proper import of access-clause revelations,
  - correct priority assignment and operator declaration handling,
  - stable reclassification of bold tags.
- High-value regression inputs would exercise malformed operator declarations, publicized declarations, module access/import chains, mixed identity/variable declaration mistakes, and nested scope lookup for bold tags.
