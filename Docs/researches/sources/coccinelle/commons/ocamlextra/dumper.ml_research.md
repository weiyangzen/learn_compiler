# Research: sources/coccinelle/commons/ocamlextra/dumper.ml

## Purpose
`ocamlextra/dumper.ml` implements a generic object-inspection utility that converts arbitrary OCaml runtime values into printable strings. It is used for debugging and assertion diagnostics where typed pretty-printers are unavailable.

## Important APIs/data structures
- Single public API: `dump : 'a -> string`.
- Implementation relies on `Obj` primitives:
  - `repr`, `is_int`, `magic`, `field`, `size`, `tag`;
  - runtime tags such as `lazy_tag`, `closure_tag`, `object_tag`, `string_tag`, `double_tag`, `custom_tag`, `no_scan_tag`.
- Internal helpers:
  - `get_fields` collects block fields;
  - `is_list` and `get_list` detect/deconstruct runtime lists;
  - `opaque` renders unsupported/abstract values as placeholders.

## Control flow
- `dump` first converts the typed value with `Obj.repr`.
- For immediates, it prints the integer directly.
- For heap blocks, it branches on runtime tag:
  - lists become `[a; b; ...]`;
  - tag `0` blocks become tuple/array/record-like `(a, b, ...)`;
  - objects become `Object #id (...)`;
  - strings and floats use escaped/stringified payloads;
  - closures, lazy values, abstracts, customs, and unsupported block forms become opaque placeholders.
- Unknown tags raise `failwith`, making runtime representation assumptions explicit.

## Dependencies
- Depends only on the OCaml `Obj` module and core string/list functions.
- No direct dependency on the larger `Common` module, which is why `Common` can inline or reuse it.

## Integration points
- `Common.pr2_gen`, `Common.assert_equal`, warnings, and other diagnostics use `Dumper.dump`.
- Any module needing ad hoc structural debugging can call `dump` without writing a domain-specific printer.

## Risks
- Uses `Obj.magic` and raw runtime introspection, so it is inherently unsafe and representation-sensitive.
- Printed output is heuristic: tag `0` cannot distinguish tuple vs array vs record without type info.
- Cyclic structures are not handled, so dumping them can recurse indefinitely.
- Changes in runtime representation or nonstandard/custom blocks may produce opaque output or failures.

## Test/build signals
- No explicit inline tests.
- Header comments preserve provenance and version metadata, matching the acknowledgements in `credits.txt`.
- Very small dependency surface makes it easy to build as part of `ocamlextra` or inline into `common.ml`.
