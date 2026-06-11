## `sources/binutils-gdb/gdb/target-descriptions.c`

Purpose: implements GDB’s runtime handling of XML target descriptions, including architecture/type materialization, register numbering, CLI plumbing, XML/C regeneration, and self-test comparison of generated descriptions.

Important symbols/configuration:
- `make_gdb_type` and nested `gdb_type_creator`: convert `tdesc_type*` trees into `struct type *`, covering builtins, IEEE/extended floats, vectors, structs, unions, flags, and enums.
- `target_desc`: concrete target-description object with `arch`, `osabi`, `compatible`, `properties`, `features`, and cached `xmltarget`.
- `tdesc_arch_data` / `tdesc_arch_reg` plus registry key `tdesc_data`: per-`gdbarch` register/type cache and pseudo-register callbacks.
- `target_find_description` / `target_clear_description`: fetch from user file, target XML object, or target hook, then try `gdbarch_update_p`.
- Register helpers: `tdesc_numbered_register`, `tdesc_use_registers`, `tdesc_register_name`, `tdesc_register_type`, `tdesc_register_in_reggroup_p`.
- Maintenance/CLI commands: `set/show/unset tdesc filename`, `maintenance print c-tdesc`, `maintenance print xml-tdesc`, `maintenance check xml-descriptions`.

Dependencies:
- Core architecture/type APIs: `gdbarch`, `builtin_type`, composite/flags type builders, `reggroup`.
- XML target-description layer: `gdbsupport/tdesc.h`, `xml-tdesc.h`, `file_read_description_xml`, `string_read_description_xml`, `print_xml_feature`.
- Inferior/target state: `current_inferior()`, target hooks, `target_desc_info`.
- BFD/osabi helpers: `bfd_scan_arch`, `gdbarch_osabi_name`, compatibility predicates.

Integration role:
- Bridges remote/local XML descriptions into live `gdbarch` state.
- Supplies register metadata callbacks after an architecture opts into target-described registers.
- Provides codegen paths to turn XML descriptions into checked-in C initializers or feature builders.
- Selftest path validates parity between dynamic C-built descriptions and XML files.

Risks:
- `target_desc::operator==` compares only `arch`, `osabi`, and `features`; visible code ignores `compatible` and `properties`, so equality/self-checks may not detect mismatches there.
- `tdesc_find_type` searches only register-associated types cached in `arch_regs`; type lookup depends on registration order and prior register association.
- Several paths `internal_error` on duplicate properties/compatible arches or unknown type kinds, so malformed descriptions fail hard rather than degrade.
- `print_c_feature` rejects non-monotonic explicit `regnum` use, even for some logically valid XML orders.

Study notes:
- The type-conversion visitor is the core of how XML-described registers gain printable GDB types.
- `tdesc_use_registers` has a two-stage numbering model: architecture-fixed assignments first, unknown-register callback second, sequential fill last.
- CLI commands operate on the inferior’s raw fetched `tdesc`, not necessarily only the accepted current-architecture description.

## `sources/binutils-gdb/gdb/target-descriptions.h`

Purpose: public interface for GDB-side target-description fetching, register integration, pseudo-register hooks, and description/query helpers.

Important symbols/configuration:
- Lifecycle APIs: `target_find_description`, `target_clear_description`, `target_current_description`.
- Pseudo-register hook setters: `set_tdesc_pseudo_register_name/type/reggroup_p`.
- Unknown-register callback type: `tdesc_unknown_register_ftype`.
- Register integration API: `tdesc_use_registers`, `tdesc_data_alloc`, numbered/unnumbered register helpers, `tdesc_found_register`, `tdesc_register_bitsize`.
- Accessors: `tdesc_architecture`, `tdesc_osabi`, `tdesc_compatible_p`, `tdesc_property`, `tdesc_has_registers`, `tdesc_find_feature`, `tdesc_feature_name`, `tdesc_register_name/type`, `tdesc_find_type`, `tdesc_register_in_reggroup_p`.
- Construction helpers: `set_tdesc_architecture`, `set_tdesc_property`, `tdesc_add_compatible`.

Dependencies:
- `gdbsupport/tdesc.h` for target-description model types.
- `gdbarch.h` for architecture callback typedefs and register numbering integration.

Integration role:
- Contract used by architecture init code to validate XML-described registers, pin fixed regnums, and hand control of register metadata to the generic target-description layer.

Risks:
- The unknown-register callback explicitly allows returning lower-than-proposed regnums; callers must avoid collisions manually.
- Header comments make call-order assumptions: `tdesc_use_registers` is intended only after validation in arch init.

Study notes:
- This header exposes only GDB-facing pieces; lower-level target-description data structures live in `gdbsupport/tdesc.h`.
- Selftest-only `record_xml_tdesc` is gated by `GDB_SELF_TEST`.

## `sources/binutils-gdb/gdb/target-float.c`

Purpose: implements typed floating-point conversion, formatting, parsing, arithmetic, comparison, and cross-format copying for target values, covering binary IEEE-like formats and decimal floating point.

Important symbols/configuration:
- Abstract strategy `target_float_ops` defines the common API for string/int/double conversion, format conversion, binary ops, and comparison.
- Binary helpers: `floatformat_totalsize_bytes`, `floatformat_precision`, `floatformat_normalize_byteorder`, `get_field`, `put_field`, `floatformat_classify`, `floatformat_mantissa`, `floatformat_printf_format`.
- `host_float_ops<T>`: fast path using host `float`/`double`/`long double` when target format matches a host format.
- `mpfr_float_ops`: precise binary-float emulation via MPFR for non-host binary formats.
- Decimal helpers and `decimal_float_ops`: use libdecnumber (`decimal32/64/128`, `decNumber`) for decimal float parsing, arithmetic, and comparison.
- Dispatcher: `get_target_float_ops_kind`, `get_target_float_ops`, then public entry points like `target_float_to_string`, `target_float_convert`, `target_float_binop`, `target_float_compare`.

Dependencies:
- GDB type system: `struct type`, `TYPE_CODE_FLT`, `TYPE_CODE_DECFLOAT`, `type_byte_order`, `floatformat_from_type`.
- Expression opcodes from `expression.h`.
- MPFR for arbitrary-precision binary emulation.
- libdecnumber DPD types for decimal float handling.
- Host float format macros `GDB_HOST_*_FORMAT`.

Integration role:
- Centralizes all value-level floating-point behavior for target data, so expression evaluation and value printing can work with target encodings rather than host-native assumptions.
- Handles mixed binary formats and decimal formats uniformly behind one API.
- Preserves target padding semantics by zeroing destination buffers before partial-width writes.

Risks:
- `target_float_convert` converts between binary and decimal categories via string round-trip, which is simple but may change formatting/rounding behavior compared with a direct numeric path.
- Host-based fallback paths necessarily depend on host floating semantics; only MPFR/decNumber paths aim at stronger fidelity.
- Decimal integer conversion is limited: `from_longest/from_ulongest` reject values outside 32-bit range because libdecnumber helper use is narrow.
- Special cases are split across dispatcher and backend classes; binary NaN/Inf printing is handled both in generic code and inside `mpfr_float_ops::to_string`.

Study notes:
- `split_half` support matters for IBM long double style formats and is explicitly handled in both binary backends.
- `target_float_same_format_p` distinguishes “same category” from “same exact layout”; only exact matches use raw `memcpy`.
- `target_float_is_valid` trusts all decimal values and defers only binary validation to `floatformat_is_valid`.

## `sources/binutils-gdb/gdb/target-float.h`

Purpose: declares the public typed target-floating-point API used elsewhere in GDB.

Important symbols/configuration:
- Validation/zero tests: `target_float_is_valid`, `target_float_is_zero`.
- String conversion: `target_float_to_string`, `target_float_from_string`.
- Integer/double conversion: `target_float_to_longest`, `target_float_from_longest`, `target_float_from_ulongest`, `target_float_to_host_double`, `target_float_from_host_double`.
- Format conversion and arithmetic: `target_float_convert`, `target_float_binop`, `target_float_compare`.

Dependencies:
- `expression.h` for `enum exp_opcode`.
- GDB scalar types like `gdb_byte`, `LONGEST`, `ULONGEST`, and `struct type`.

Integration role:
- Thin stable interface hiding the multiple float backends in `target-float.c`.

Risks:
- Header alone does not signal category restrictions; implementation asserts that binary and decimal types are not mixed in one compare/binop.

Study notes:
- Default argument on `target_float_to_string` exposes the “canonical formatting” path used for special binary values and full-precision output.

## `sources/binutils-gdb/gdb/target-memory.c`

Purpose: implements block-oriented memory writes that respect target memory maps, especially flash erase/program behavior and optional preservation of partially overwritten flash pages.

Important symbols/configuration:
- Request utilities: `compare_block_starting_address`, `claim_memory`, `split_regular_and_flash_blocks`.
- Flash geometry helpers: `block_boundaries`, `blocks_to_erase`.
- Preservation analysis: `compute_garbled_blocks` computes erased-but-not-rewritten spans.
- Main API: `target_write_memory_blocks(requests, preserve_flash_p, progress_cb)`.

Dependencies:
- Target memory map: `lookup_mem_region`, `mem_region`, `MEM_FLASH`, blocksize metadata.
- Target I/O hooks: `target_read_memory`, `target_write_with_progress`, `target_flash_erase`, `target_flash_done`.
- Inferior target selection via `current_inferior()->top_target()`.

Integration role:
- Used for higher-level “load”-style operations that may target both RAM and flash.
- Splits writes by region type, optionally reads back preserved flash padding, erases required flash pages, then writes RAM and flash through different target objects.

Risks:
- Code asserts `request.end != 0`; top-of-address-space wraparound writes are explicitly unsupported.
- `split_regular_and_flash_blocks` and `compute_garbled_blocks` are quadratic-ish in region/block counts; acceptable for typical small request sets but not optimized.
- If preserve mode is off, partially covered flash pages outside explicit writes are silently discarded after erase.
- Regular-memory partial write failures return `-1`, while flash write failures raise `error`; failure handling is not uniform.

Study notes:
- Preservation works by synthesizing extra flash write requests populated from `target_read_memory` before erase.
- Flash erases are merged per contiguous affected erase-block ranges, not per original write request.

## `sources/binutils-gdb/gdb/target-section.h`

Purpose: defines the lightweight section-to-address mapping structure used to associate runtime target address ranges with file sections and an owning object.

Important symbols/configuration:
- `target_section_owner`: tagged-by-convention union for `bfd`, `objfile`, or `solib` ownership, with `v()` accessor that safely exposes a type-erased pointer for comparison/printing.
- `target_section`: `(addr, endaddr, bfd_section*, owner)` record with constructor.

Dependencies:
- Forward declarations for `bfd`, `objfile`, `solib`, and `bfd_section`.
- Relies on `CORE_ADDR` and `memcpy`.

Integration role:
- Provides a common representation for executable/shared-library/raw-section mappings that other target/object-file code can add/remove and query.

Risks:
- Owner typing is convention-based; the union does not carry an explicit discriminator.
- `v()` uses byte-copy type erasure, which is careful about union-member rules but still depends on all members sharing pointer representation.

Study notes:
- The constructor defaults `owner` to null, so unmapped ownership is allowed.
- Comments explicitly frame this as usable beyond BFD-backed files, even though `bfd_section *` is still stored.
