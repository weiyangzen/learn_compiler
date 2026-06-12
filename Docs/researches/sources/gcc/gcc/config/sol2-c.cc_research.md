# Research: sources/gcc/gcc/config/sol2-c.cc

## Purpose
This file provides Solaris support used by C-family front ends: Solaris-specific format checking for `cmn_err` and implementation of `#pragma align`, `#pragma init`, and `#pragma fini`.

## Important APIs/Data Structures
- Format tables `cmn_err_length_specs`, `cmn_err_flag_specs`, `cmn_err_char_table`, and exported `solaris_format_types`.
- Pragma handlers `solaris_pragma_align`, `solaris_pragma_init`, `solaris_pragma_fini`, and registration entrypoint `solaris_register_pragmas`.
- Shared pending-attribute lists `solaris_pending_aligns`, `solaris_pending_inits`, and `solaris_pending_finis`, declared elsewhere.
- Front-end utilities such as `pragma_lex`, `identifier_global_value`, `decl_attributes`, `build_tree_list`, and `c_register_pragma*`.

## Control Flow
At initialization, `solaris_register_pragmas` registers the Solaris pragmas with the C front end. When a pragma is parsed, the corresponding handler validates syntax, either applies attributes immediately to an already-known declaration or queues a pending request keyed by identifier so later declaration processing can attach it.

## Dependencies
The code depends on C-family parsing infrastructure, GCC tree/attribute helpers, and Solaris glue in `sol2.cc`/`sol2.h` that consumes the pending pragma lists and format table. It also uses gettext-marked format metadata for diagnostics.

## Integration Points
`sol2.h` exposes `solaris_format_types` as the target's format-checking table and wires attribute insertion through `solaris_insert_attributes`. This file is therefore the language-front-end half of Solaris pragma support, with `sol2.cc` handling the back-end emission side.

## Risks
The pragma parsers are intentionally simple and identifier-based, so they can miss edge cases involving scope, redeclarations, or malformed macro-expanded input. Incorrectly queued pending attributes could silently annotate the wrong declaration later in parsing.

## Test/Build Signals
Relevant signals are front-end tests for `#pragma align/init/fini`, warning behavior on malformed pragmas or late declarations, and format-check diagnostics for `cmn_err`. The file must also compile in C-family builds that enable Solaris target support.
