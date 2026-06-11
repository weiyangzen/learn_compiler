# Research: sources/binutils-gdb/gdb/guile/scm-value.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-value.c`
- Purpose: exposes GDB runtime values to Scheme, including construction, lazy values, casts, dereference/reference helpers, field/subscript access, inferior calls, string/bytevector/number conversions, printing, expression parsing, and history integration.
- Important symbols: `value_smob` caches `address`, `type`, and `dynamic_type` and links every live Scheme value into `values_in_scheme`; `gdbscm_preserve_values` preserves type ownership across objfile deletion; exported procedures include `make-value`, `make-lazy-value`, `value-*` accessors/converters, `parse-and-eval`, and history helpers.
- Dependencies/integration: deeply tied to core GDB value machinery (`value_ind`, `value_cast`, `call_function_by_hand`, `parse_and_eval`, `c_get_string`, RTTI helpers) and to the type/lazy-string bridges. Pretty-printing and other Scheme APIs consume these value smobs heavily.
- Risks: API/documentation mismatches are visible here. `value-address` is documented as returning an integer but caches the result of `value_addr(value)` wrapped as another `<gdb:value>`. `value->string` docs mention string error modes, but the implementation accepts Scheme symbols like `'error` and `'substitute`. Numeric conversion to real rejects lossy conversions by round-tripping through a `double`.
- Study notes: lazy values are explicit (`value-lazy?`, `value-fetch-lazy!`); `value-dynamic-type` only attempts RTTI for struct values and pointers/references to struct; `value->lazy-string` infers length from arrays when possible and otherwise uses `-1` as “read until terminator.”
