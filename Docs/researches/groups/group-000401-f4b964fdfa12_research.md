## `sources/binutils-gdb/gdb/value.c`
Purpose: main implementation of GDB’s `value` object lifecycle, lazy materialization, partial-validity tracking, numeric packing/unpacking, convenience-variable/function support, value history, and pseudo-register composition.

- Core symbols:
  `value::~value`, `allocate_lazy/allocate/allocate_register[_lazy]/allocate_computed/allocate_optimized_out`, `fetch_lazy`, `contents[_all][_raw]/contents_copy[_raw][_bitwise]`, `copy`, `non_lval`, `force_lval`, `primitive_field`, `from_component_bitsize`, `record_latest`.
- Partial validity model:
  `range`, `ranges_overlap`, `ranges_contain`, `insert_into_bit_range_vector`, `ranges_copy_adjusted`, `m_unavailable` and `m_optimized_out` handling. Comparisons use `contents_bits_eq` plus `memcmp_with_bit_offsets`, so validity metadata participates in equality, not just bytes.
- Size/configuration controls:
  global `max_value_size`, `MIN_VALUE_FOR_MAX_VALUE_SIZE`, `set_max_value_size`, `show_max_value_size`, `check_type_length_before_alloc`, `exceeds_max_value_size`. Large arrays may be truncated via `array_length_limiting_element_count` and `scoped_array_length_limiting`.
- Lazy fetch paths:
  `fetch_lazy_memory` reads inferior memory via `read_value_memory`; `fetch_lazy_register` unwinds register values across frames and detects infinite unwind loops; `fetch_lazy_bitfield` reads from parent value; computed lvalues delegate to `lval_funcs::read`.
- Internal debugger state:
  `value_history`, `all_values`, mark/release APIs (`value_mark`, `value_free_to_mark`, `release_value`, `value_release_to_mark`). Internal variables/functions are implemented via `internalvar`, `internal_function`, `lookup_internalvar`, `value_of_internalvar`, `set_internalvar*`, `add_internal_function`, `call_internal_function`.
- ABI/binary-relevant logic:
  `value_as_long`, `value_as_mpz`, `value_as_address`, `unpack_long`, `unpack_pointer`, `unpack_bits_as_long`, `modify_field`, `pack_long`, `pack_unsigned_long`, `value_from_pointer`, pseudo-register helpers. Endianness, bit offsets, target addressable unit size, dynamic data locations, and function-pointer ABI quirks are handled here.
- Integration role:
  ties together type info (`gdbtypes.h`), frames/register unwinding, target memory/register access, expression evaluation, CLI commands (`show values`, `show convenience`, `init-if-undefined`, `set/show max-value-size`), xmethods, trace state variables, varobjs, and objfile preservation.
- Risks:
  unit mismatch is easy to miss because code mixes bytes, bits, host bits, and target addressable units; `set_limited_array_length` appears to set `m_limited_length = max_value_size` rather than the computed `len`, which is worth scrutiny; copying validity metadata ORs into destination instead of replacing; lazy/register/value-history semantics are subtle and coupled to watchpoints and inferior lifetime.
- Study notes:
  follow the flow `allocate_lazy -> fetch_lazy -> contents()/contents_all()` first; then study range-vector invariants and bitfield extraction; finally read internalvar/history handling and objfile-preservation paths. The selftests at the end cover range coalescing and copying optimized-out values.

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

## `sources/binutils-gdb/gdb/varobj-iter.h`
Purpose: tiny abstraction for iterating variable-object children/items.

- Core symbols:
  `varobj_item` packages `std::string name` with `value_ref_ptr value`; `varobj_iter` is an abstract iterator with virtual destructor and `next()` returning `std::unique_ptr<varobj_item>`.
- Dependencies:
  depends implicitly on `value_ref_ptr` being visible before inclusion; there are no includes here beyond the guard, so include order matters.
- Integration role:
  provides a polymorphic iterator interface for varobj traversal without exposing container details; consumers repeatedly call `next()` until null.
- Risks:
  header is intentionally minimal but fragile if included without prior `value_ref_ptr` definition; ownership semantics are mixed (`unique_ptr` for items, refcounted `value` inside items), so callers must understand both layers.
- Study notes:
  this file is interface-only; useful context is how concrete varobj iterators populate `name` and `value`, but that implementation is not present in the prompt.
