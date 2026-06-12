# Research: sources/gcc/gcc/cp/metafns.gperf

## Purpose
`metafns.gperf` defines the generated lookup table for `std::meta` metafunction names and their signature metadata. It assigns each supported textual metafunction to a stable `metafn_code` plus a compactly encoded argument/return-kind descriptor so the C++ front end can parse and validate reflection/metaprogramming intrinsics efficiently.

## Important APIs and Data Structures
- `%define class-name metafn_lookup` and `%struct-type`: direct `gperf` directives indicating this file generates a C++ lookup class returning structured rows rather than plain strings.
- `enum metafn_code`: exhaustive identifier space for supported metafunctions, covering property queries, reflection navigation, accessibility checks, type traits, transforms, tuple/variant traits, and special internal helpers.
- `enum metafn_kind_ret`: compact code for return categories such as `BOOL`, `INFO`, `SIZE_T`, `VECTOR_INFO`, `ACCESS_CONTEXT`, and string-like views.
- `enum metafn_kind_arg`: compact code for accepted argument categories such as `INFO`, `TINFO`, reflection ranges, input ranges, integers, operators, access contexts, and template parameters.
- `enum metafn_kind` plus helper macros `METAFN_KIND_RET` and `METAFN_KIND_ARG`: packs one return kind and up to three argument kinds into a single bitfield-like enum value.
- `struct metafn_info { const char *name; metafn_code code; metafn_kind kind; }`: generated lookup payload for each name.
- The `%%` table: one row per public or internal metafunction spelling.

## Control Flow
- There is no direct runtime control flow in the source file itself; `gperf` consumes this specification and generates a perfect-hash lookup routine for `metafn_lookup`.
- At runtime, callers pass a spelling such as `is_same_type` or `annotations_of` into the generated lookup and receive a `metafn_info` describing the semantic opcode and encoded signature.
- The argument/return-kind encoding is intentionally compact: low bits store the return kind, and successive `METAFN_KIND_SHIFT`-sized fields store argument kinds for positions 0 through 2.
- The generated lookup therefore supports both name resolution and lightweight semantic validation without a second hand-maintained signature table.

## Dependencies
- `gperf` as a code-generation tool.
- Front-end consumers that understand `metafn_code`, `metafn_kind`, and the `metafn_info` layout.
- Reflection/metaprogramming support elsewhere in GCC that maps these enum codes to actual semantic implementations.

## Integration Points
- Parser/semantic code for `std::meta`-style facilities can use the generated `metafn_lookup` class to turn identifiers into front-end opcodes.
- The enum space must stay synchronized with whatever semantic dispatcher interprets `METAFN_*` codes.
- Internal helper entries such as `_S_exception_cvt_to_utf8` and `current` show that the table is used for both user-facing and implementation-only metafunction names.

## Risks
- This file is a schema as much as a keyword table: adding, removing, or reordering enum entries can break downstream semantic dispatch if corresponding code is not updated in lockstep.
- The packed `metafn_kind` encoding relies on `METAFN_KIND_SHIFT` being large enough for all argument and return categories; the static assertions guard this, but future expansion must respect the packing budget.
- Because `gperf` output is generated, debugging lookup mismatches can be less obvious than with a hand-written map, especially if duplicate or near-colliding names are introduced.
- The table is large and manually curated; omissions or incorrect signature annotations would not be caught by this file alone.

## Test/Build Signals
- Build-time generation through `gperf` is the main signal; syntax errors or incompatible directives will fail code generation.
- The `static_assert` checks on enum ranges provide local compile-time validation of the bit-packing scheme.
- Semantic regression tests for reflection/metafunction parsing are the practical runtime signal that names resolve to the correct opcode/signature pairs.
