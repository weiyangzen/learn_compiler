# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/interface_generator.ml

## Purpose
This OCaml program generates version-aware `stdcompat` module type interface templates. It reads historical OCaml standard-library `.mli` files from `../interfaces/<version>/`, compares signatures across many compiler versions, rewrites incompatible types and primitives into `Stdcompat` shims, and emits `../stdcompat__<module>_s.mli.in` files describing a unified `module type S`.

## Important APIs/Data Structures
- `isomorphism_kind = Ignore_attributes | Attributes_equal`: controls whether signature comparisons treat attributes and some names as semantically relevant.
- Local compatibility helpers such as `is_core_type_isomorphic`, `is_type_declaration_isomorphic`, and `is_signature_item_isomorphic`: structural comparison layer over `Parsetree`.
- `Type_declaration_block.t`: groups a recursive flag with a list of type declarations so type blocks can be compared and reinserted as units.
- `Signature.t`: normalized map-based index of values, types, module types, and modules keyed by name for quick cross-version lookup.
- `SignaturesTable` and `ExternalsTable`: caches parsed root signatures and external primitive declarations by `(version, module)` to avoid reparsing interface trees.
- Compatibility transformation functions:
  - `compat_core_type`
  - `compat_type_declaration`
  - `compat_value_description`
  - `compat_module_type`
  These rewrite newer or version-specific AST constructs into `Stdcompat` names.
- Version synthesis functions:
  - `version_signature_item`
  - `gather_similar_versions`
  - `format_versioned_signature`
  These build the emitted conditional interface blocks.

## Control Flow
1. `main` hardcodes a module list and descending OCaml version list from `5.2` down to `3.07`.
2. `do_module` opens the target `.mli.in` file for one module and calls `generate`.
3. `generate` parses the module interface for each version via `module_type_of_name`, converts each signature into `Signature.t`, and uses the newest version as the reference signature.
4. For each reference signature item, `version_signature_item` attempts to find a real equivalent in every older version. If it cannot, it fabricates a compatibility form using the `compat_*` rewriting functions.
5. The resulting per-version item histories are grouped by similarity with `gather_similar_versions`, ordered by `compare_versioned_signature`, and printed by `format_versioned_signature` into a `module type S = sig ... end`.
6. Printing paths optionally add self manifests or alias documentation so the generated output preserves type identity and per-version provenance.
7. The toplevel `let ()` runs `main` outside the interactive toplevel and prints exceptions with backtraces.

## Dependencies
- OCaml compiler-libs AST modules: `Parsetree`, `Longident`, `Ast_helper`, `Pprintast`, `Asttypes`, `Location`, `Lexing`, `Parse`.
- Local support module `Interface_tools` for `Option`, `Version`, string/buffer helpers, and interface parsing.
- Versioned source interfaces located under `../interfaces/`.
- Generated output targets in the surrounding `stdcompat` toolchain.

## Integration Points
- Consumes historical standard-library `.mli` snapshots as the canonical compatibility input.
- Produces `stdcompat__*_s.mli.in` templates consumed by the `stdcompat` build/generation pipeline.
- Encodes module-specific shims for `Stdcompat__init`, `Stdcompat__stdlib`, `Stdcompat__pervasives`, `Stdcompat__seq`, `Stdcompat__uchar`, and `Stdcompat__hashtbl_ext`, so downstream generated interfaces depend on those adapter modules existing.
- Uses primitive lookups from older `Pervasives` and `Array.Floatarray` externals to preserve older runtime names when direct declarations differ.

## Risks
- `main` hardcodes module and version inventories. New OCaml releases or renamed modules require source edits or generated output will lag reality.
- Many branches rely on `Option.get`, `assert false`, or partial pattern matches. Unexpected AST shapes can terminate generation rather than degrade gracefully.
- The compatibility logic is highly curated. Missing a special case for a renamed type, primitive, alias, or injectivity change can silently emit wrong compatibility signatures.
- Signature resolution assumes a directory layout and may parse an empty signature on missing files, which can hide data quality issues behind fallback behavior.
- Structural equality ignores some attributes and variant details in selected modes; this can collapse materially different declarations into one compatibility block.

## Test/Build Signals
- The file behaves as a standalone generator executable through its `main` entrypoint.
- Successful runs should create or refresh `../stdcompat__<module>_s.mli.in` outputs without exceptions.
- Presence of detailed version-comparison and formatting code is a signal that correctness is typically validated by inspecting generated interfaces and then compiling the `stdcompat` package against multiple compiler versions.
- Debug prints such as `"Parsed an empty signature!"` and module/target echoing provide lightweight runtime diagnostics during generation.
