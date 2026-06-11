## `sources/babeltrace/src/cpp-common/vendor/span-lite/span.hpp`
- Purpose: vendored `span-lite` single-header implementation of `nonstd::span`, with a compatibility path that aliases to `std::span` when C++20 `<span>` is available and selected.
- Important configuration: version macros (`span_lite_MAJOR/MINOR/PATCH`), backend selection (`span_CONFIG_SELECT_SPAN`, `span_USES_STD_SPAN`), feature toggles (`span_FEATURE_*`), exception/contract controls (`span_CONFIG_NO_EXCEPTIONS`, `span_CONFIG_CONTRACT_*`), and portability feature probes (`span_HAVE_*`, `span_CPP*_OR_GREATER`).
- Important symbols: `nonstd::span_lite::span<T, Extent>`, `dynamic_extent`, `with_container`, `make_span`, `as_bytes`, `as_writable_bytes`, optional comparison helpers, and tuple/structured-binding support for static extents.
- Dependencies/integration: depends only on standard library headers plus optional `nonstd/span.tweak.hpp`; acts as a portability layer for contiguous buffer views in older toolchains and can interoperate with standard containers, arrays, and pointers.
- Risks: behavior varies heavily by compile flags and language version; contract failures may `throw` or `std::terminate`; some constructors expose lifetime risks for `initializer_list`; byte-view helpers use `reinterpret_cast`; macro-heavy portability code is hard to debug and sensitive to include order/config macros.
- Study notes: the file is split into two implementations, “use `std::span`” vs “emulate span”; the emulation includes its own trait layer (`std11`, `std17`, `std20`) and SFINAE container detection, which is central to understanding constructor availability.

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/optional.h`
- Purpose: minimal `optional` implementation for enum types only, meant to be forward-compatible with a subset of `std::optional` APIs.
- Important symbols: `wise_enum::optional<T>`, `operator*`, `operator bool`, `has_value()`, `value()`, `value_or()`, `reset()`, plus defaulted copy/move operations.
- Dependencies/integration: includes `optional_common.h` for bad-access behavior and uses `std::is_enum`; in pre-C++17 builds this becomes the backing `optional_type<T>` used by wise-enum parsing APIs.
- Risks: `T m_t` is present even when inactive, so dereference/value access is only safe when `m_active` is true; `value_or()` returns by value and may copy; no emplacement, comparison, or monadic API; only enum types are accepted by `static_assert`.
- Study notes: this is intentionally narrow, not a general-purpose optional. Its main role is supporting `wise_enum::from_string()` on older standards.

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/optional_common.h`
- Purpose: centralizes the “bad optional access” policy for the vendored wise-enum optional fallback.
- Important symbols/configuration: `WISE_ENUM_NO_EXCEPT` switches behavior between `std::abort()` and throwing `wise_enum::bad_optional_access`; macro `WISE_ENUM_OPTIONAL_BAD_ACCESS` is the call site abstraction.
- Dependencies/integration: exception mode defines `wise_enum::bad_optional_access : std::exception`; included by `optional.h` so all invalid `value()` accesses share one policy.
- Risks: behavior is compile-time global and macro-driven; in no-exception mode failures are process-fatal; macro form hides control flow and can surprise static analysis.
- Study notes: the header is small but important because wise-enum’s API surface changes meaningfully depending on whether exceptions are allowed.

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/wise_enum.h`
- Purpose: public front door for wise-enum, exposing macros to declare/adapt enums and helper APIs to convert between enum values and names.
- Important symbols: `WISE_ENUM`, `WISE_ENUM_CLASS`, `WISE_ENUM_MEMBER`, `WISE_ENUM_CLASS_MEMBER`, `WISE_ENUM_ADAPT`; runtime helpers `to_string()`, `from_string()`, `enumerators<T>`, `is_wise_enum`.
- Dependencies/integration: pulls in `wise_enum_detail.h` and generated macro tables from `wise_enum_generated.h`; uses `optional_type<T>` and `string_type` selected in the detail header.
- Integration role: gives repository code reflection-like enum metadata without external codegen, supporting string conversion and enumerator iteration.
- Risks: `from_string()` performs a linear search through `enumerators<T>::range`; correctness depends on macro expansion generating the expected ADL hooks; return on unmatched `to_string()` is `{}` rather than an error.
- Study notes: `enumerators<T>::range` is the core generated metadata array; `from_string()` is a thin wrapper over that array plus `detail::compare()`.

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/wise_enum_detail.h`
- Purpose: implementation backbone for wise-enum: compatibility typedefs, type detection, string comparison helpers, and the preprocessor machinery that expands the user-facing macros.
- Important symbols/configuration: `optional_type<T>` selection (`std::optional` vs vendored fallback), `string_type` selection (`std::string_view` vs `const char *`), `WISE_ENUM_CONSTEXPR_14`, `detail::value_and_name<T>`, `detail::Tag<T>`, `detail::is_wise_enum`, `detail::compare()`.
- Macro machinery: token concatenation, parenthesis detection, storage-type extraction, enumerator initializer handling, array/switch generation, and the `WISE_ENUM_IMPL*` family that emits both the enum definition and metadata functions.
- Dependencies/integration: relies on `wise_enum_generated.h` for argument counting and repeated macro expansion; generated functions are `wise_enum_detail_array()` and `wise_enum_detail_to_string()`, found later via ADL/tag dispatch.
- Risks: macro metaprogramming is brittle and compiler-sensitive; the detection trick treats absence of generated metadata as “not a wise enum”; in pre-C++17 mode string comparison falls back to custom `strcmp` on `const char *`.
- Study notes: understanding this header is key to the library: the public API is small, but almost all behavior comes from the metadata functions synthesized here.

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/wise_enum_generated.h`
- Purpose: generated preprocessor support tables for wise-enum.
- Important symbols: `WISE_ENUM_IMPL_ARG_N`, `WISE_ENUM_IMPL_RSEQ_N()` for variadic argument counting, and `WISE_ENUM_IMPL_LOOP_1` through `WISE_ENUM_IMPL_LOOP_512` for repeated macro application.
- Dependencies/integration: consumed by `wise_enum_detail.h`; enables `WISE_ENUM_IMPL_NARG(...)` and the macro loops that emit enumerator lists, descriptor arrays, and `switch` cases.
- Integration role: pure code-generation scaffolding. No runtime logic, but the rest of wise-enum depends on it to support large enums without hand-written loop macros.
- Risks: hard ceiling of 512 macro arguments/enumerators; very large expansions can increase preprocessing time and compiler diagnostics complexity.
- Study notes: this file is mechanical. The main thing to retain is that wise-enum’s enum-declaration macros scale by enumerator count through these loop definitions.

## `sources/babeltrace/src/ctf-writer/assert-pre.h`
- Purpose: developer-mode precondition assertion macros for the CTF writer code.
- Important symbols/configuration: requires prior inclusion of logging support (`BT_LOG_SUPPORTED`); main macros are `BT_CTF_ASSERT_PRE_MSG`, `BT_CTF_ASSERT_PRE`, `BT_CTF_ASSERT_PRE_FUNC`, `BT_CTF_ASSERT_PRE_NON_NULL`, `BT_CTF_ASSERT_PRE_HOT`, and `BT_CTF_ASSERT_PRE_VALID_INDEX`.
- Dependencies/integration: depends on logging macros/functions (`bt_log_write_printf`, `BT_LOG_FATAL`, `BT_LOG_TAG`) and `bt_common_abort()` from shared Babeltrace infrastructure; intended for internal library precondition checks.
- Behavior split: under `BT_DEV_MODE`, failures log details and abort; otherwise checks compile away, with `BT_CTF_ASSERT_PRE_FUNC` marking helper functions as unused-safe.
- Risks: assertions are not runtime validation in non-dev builds; callers must not rely on them for production safety. Include order matters because `BT_LOG_TAG` and logging must already be configured.
- Study notes: this header is deliberately not self-contained. Its design is about internal diagnostics, not public API contracts.

## `sources/babeltrace/src/ctf-writer/attributes.c`
- Purpose: implements a small attribute container for the CTF writer, modeled as an array of `[name, value]` pairs using the private value-object API.
- Important symbols: `bt_ctf_attributes_create/destroy`, `bt_ctf_attributes_get_count`, `bt_ctf_attributes_get_field_name`, `bt_ctf_attributes_borrow_field_value`, `bt_ctf_attributes_set_field_value`, `bt_ctf_attributes_borrow_field_value_by_name`, `bt_ctf_attributes_freeze`; internal constants `BT_CTF_ATTR_NAME_INDEX` and `BT_CTF_ATTR_VALUE_INDEX`.
- Dependencies/integration: built on `bt_ctf_private_value_*` array/string/value helpers, `bt_ctf_object_put_ref`, and `bt_ctf_value_freeze`; integrates with CTF metadata/value handling rather than using a bespoke map structure.
- Integration role: provides mutable name/value metadata storage for writer-side attributes such as trace or stream metadata fields.
- Risks: lookup by name is O(n); structural invariant is implicit, not enforced globally; most accessors return borrowed pointers whose lifetime depends on the parent value object; `freeze()` freezes only contained values, not the outer array, so attribute membership can still change later by design.
- Study notes: the JSON-like comment at creation time captures the real data model. The main internal helper is `bt_ctf_attributes_borrow_field_by_name()`, which scans the array and returns the pair object rather than the value directly.

## `sources/babeltrace/src/ctf-writer/attributes.h`
- Purpose: C interface declaration for the attribute helper implemented in `attributes.c`.
- Important symbols: exports the create/destroy, count, name lookup, value borrow, set, and freeze functions for `struct bt_ctf_private_value *`.
- Dependencies/integration: includes `values.h` and uses the private value-object type directly, so this is an internal-facing API rather than an abstract public container.
- Risks: ownership is conveyed only by naming convention (`borrow_` vs create/destroy); callers must already understand the private value API and lifetime rules.
- Study notes: this header confirms that the attribute store is intentionally exposed as a thin helper around the private value subsystem, not as a standalone opaque type.
