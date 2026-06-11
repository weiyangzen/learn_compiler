# Research: sources/binutils-gdb/gdb/python/py-value.c

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/py-value.c`
- Purpose: implements the `gdb.Value` Python type, including construction, conversions, arithmetic, subscripting, formatting, lazy fetching, assignment, inferior calls, and value-history/convenience-variable helpers.
- Important symbols: `value_object` holds the wrapped `struct value *` plus cached Python objects for `address`, `dynamic_type`, and raw `bytes`; global `values_in_python` tracks all exposed values for preservation across objfile discard; `valpy_init`, `value_to_value_object`, `value_object_to_value`, and `convert_value_from_python` are the core conversion path.
- Configuration/behavior: `gdb.Value(val, type=None)` either converts from Python scalar/string/value/lazy-string or interprets a buffer against a provided `gdb.Type`; `bytes` setter requires exact size; `format_string` is keyword-only and mirrors many `print` settings; numeric slots map Python operators to GDB expression/value semantics.
- Dependencies: deep coupling to GDB’s value/type system (`value.h`, `expression.h`, `target-float.h`, `infcall.h`, `ada-lang.h`, `cp-abi.h`, `valprint.h`) and Python helpers from `python-internal.h`.
- Integration role: this is the central bridge between Python code and GDB runtime values. Other Python modules, including unwinders and xmethods, pass `gdb.Value` instances through these APIs and rely on `convert_value_from_python` for round-tripping back into native `struct value`.
- Risks: lifetime management is manual and global; `note_value`/`valpy_dealloc` maintain an intrusive linked list for preservation, so corruption would affect all live Python values; many operations allocate temporary GDB values under `scoped_value_mark`; `convert_value_from_python` uses target-language string creation and type sizes, so behavior is architecture/language sensitive; `__getitem__` accepts either strings, `gdb.Field`, or subscript values, making error paths subtle.
- Study notes: focus on these clusters separately: object lifecycle (`valpy_clear_value`, preservation list), conversion rules (`convert_value_from_python`, `valpy_long/float/string`), mutation (`assign`, `bytes` setter), and operator dispatch (`valpy_binop_throw`, `valpy_richcompare_throw`).
