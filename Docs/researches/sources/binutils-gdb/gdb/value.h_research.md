# Research: sources/binutils-gdb/gdb/value.h

Source group: `group-000401-f4b964fdfa12`
Grouped report: `Docs/researches/groups/group-000401-f4b964fdfa12_research.md`

## `sources/binutils-gdb/gdb/value.h`
Purpose: public contract for GDB values, including storage model, lazy access semantics, partial availability/optimization metadata, conversion helpers, internal variables, and pseudo-register utilities.

- Central type:
  `struct value` stores lvalue kind, mutability, laziness, initialization, stack provenance, zero/history flags, location union, offsets/bitfield metadata, refcount, parent link, type vs enclosing type, contents buffer, unavailable/optimized-out ranges, and optional limited array length.
- Key API surface:
  constructors (`allocate_*`, `zero`), accessors (`type`, `enclosing_type`, `address`, `contents*`), fetch/compare (`fetch_lazy`, `contents_eq`, availability/optimized-out queries), mutation (`mark_*`, `force_lval`, `set_component_location`), structure extraction (`primitive_field`, `from_component_bitsize`, `unpack_bitfield`), history (`record_latest`), xmethods, and preservation before objfile discard.
- Important supporting types:
  `range` with ordering/equality semantics; `value_ref_policy`/`value_ref_ptr` for intrusive refcounting; `lval_funcs` for computed lvalues; `internalvar_funcs` for lazily computed convenience variables; `internal_function_fn` and `_noside` for debugger convenience functions.
- Dependency shape:
  this header is a hub between frame handling, type system, GMP-backed numeric helpers, expression evaluation, symbols/blocks, target memory/register APIs, printing, and language-specific coercion/casting paths.
- Integration role:
  declares the cross-module API used by expression evaluators, printers, symbol readers, varobj code, register code, and convenience-variable/function machinery. The comments document important behavioral guarantees, especially around lazy values and partial validity.
- Risks:
  API relies on many invariants not encoded in types, especially “must not be lazy”, “offsets are target addressable units”, and special-case behavior for references, enclosing types, and watchpoints. `deprecated_set_type`, `deprecated_modifiable`, and `deprecated_internalvar_hack` signal legacy coupling that can make refactors unsafe.
- Study notes:
  read the long comments on unavailable vs optimized-out, enclosing type vs static type, and `contents_eq`; they explain most downstream behavior. Then map each declaration to `value.c` for implementation details.
