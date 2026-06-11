## `sources/binutils-gdb/libctf/ctf-serialize.c`
- Core libctf writeout path: turns a mutable `ctf_dict_t` into serialized CTF, including symbol type tables, variables, types, strings, optional zlib compression, and optional endian flipping. Public entry points here are `ctf_gzwrite()`, `ctf_write_mem()`, `ctf_compress_write()`, and `ctf_write()`.
- Important symbols: `ctf_symtab_skippable()`, `symtypetab_density()`, `emit_symtypetab*()`, `ctf_symtypetab_sect_sizes()`, `ctf_emit_symtypetab_sects()`, `ctf_type_sect_size()`, `ctf_emit_type_sect()`, `ctf_serialize()`. Depends on dynhash/list/string machinery, ELF symbol metadata, `zlib`, and linker flags like `LCTF_LINKING`/`CTF_LINK_NO_FILTER_REPORTED_SYMS`. Risks/study: serialization mutates dynamic state and string refs, indexed-vs-padded symtab choice is heuristic, and symbol filtering behavior changes materially between compiler-style and linker-style writeout.

## `sources/binutils-gdb/libctf/ctf-sha1.c`
- Tiny adapter layer that finalizes a SHA-1 context and formats the digest as lowercase hex for libctf callers.
- `ctf_sha1_fini()` uses `sha1_finish_ctx()` into an aligned temporary buffer, writes `CTF_SHA1_SIZE-1` hex chars plus NUL, and returns `NULL` if no output buffer is supplied. Dependency surface is just `ctf-sha1.h`/underlying `sha1.h`; study note: this file does formatting only, not hashing policy.

## `sources/binutils-gdb/libctf/ctf-sha1.h`
- Header-only thunk layer that re-exports the internal SHA-1 implementation under libctf names.
- Defines `CTF_SHA1_SIZE` as `41`, aliases `ctf_sha1_t` to `struct sha1_ctx`, and provides inline `ctf_sha1_init()`/`ctf_sha1_add()`. Integration role is ABI insulation for callers; risk is mainly that all semantics come from imported `sha1.h`.

## `sources/binutils-gdb/libctf/ctf-string.c`
- Manages CTF string lookup, provisional string atoms, ref tracking, external-string aliases, rollback, and final string-table emission. This is the glue that lets serialization rewrite string offsets without rescanning every structure manually.
- Key pieces: `ctf_strraw*_()`, `ctf_str_create_atoms()`, `ctf_str_add*_()`, `ctf_str_move_refs()`, `ctf_str_rollback()`, `ctf_str_write_strtab()`. Depends heavily on dynhash/list helpers and mutable ref lists. Risks/study: correctness relies on provisional offsets and movable-ref bookkeeping staying synchronized; repeated serialization intentionally mutates the dict’s active internal strtab.

## `sources/binutils-gdb/libctf/ctf-subr.c`
- Miscellaneous runtime support: mmap/pread wrappers, library versioning, dict flags, debug toggles, error/warning accumulation, iterator over accumulated warnings, and internal assertion reporting.
- Important symbols: `ctf_mmap()`, `ctf_pread()`, `ctf_version()`, `ctf_dict_set_flag()`/`get_flag()`, `ctf_dprintf()`, `ctf_err_warn()`, `ctf_errwarning_next()`, `ctf_assert_fail_internal()`. Integration role is foundational library plumbing; risks are visible in comments: open-error storage is not thread-safe, and fallback I/O paths must preserve offsets correctly.

## `sources/binutils-gdb/libctf/ctf-types.c`
- Main type-query implementation for libctf: member/enum/type/variable iteration, type resolution, type naming, size/alignment, compatibility, array/function/member queries, and recursive type visiting.
- Important symbols include `ctf_member_next()`, `ctf_enum_next()`, `ctf_type_next()`, `ctf_variable_next()`, `ctf_type_resolve*()`, `ctf_type_aname()`, `ctf_type_size()`, `ctf_type_align()`, `ctf_type_compat()`, `ctf_member_info()`, `ctf_func_type_info()`. Depends on dynamic-type accessors, string lookup, and parent/child dict semantics. Risks/study: many paths must propagate errors back to the original dict, unnamed-member recursion is subtle, and slices/forwards/nonrepresentable types are handled as special cases throughout.

## `sources/binutils-gdb/libctf/ctf-util.c`
- Utility layer for doubly-linked lists, ELF-symbol conversion into `ctf_link_sym_t`, dynamic string append helpers, error-pointer helpers, and iterator object lifecycle.
- Important symbols: `ctf_list_*`, `ctf_elf32_to_link_sym()`, `ctf_elf64_to_link_sym()`, `ctf_str_append*()`, `ctf_next_create()/destroy()/copy()`. Dependencies include endian helpers from `ctf-endian.h` and external strtab contents. Risks/study: symbol converters deliberately collapse oversized 64-bit `st_value` down to nonzero sentinel `1`, and iterator deep-copy logic must mirror iterator-specific owned state.

## `sources/binutils-gdb/libctf/elf.h`
- Local ELF type shim used by libctf for symbol-table handling without depending directly on system ELF headers.
- Defines `Elf32_*`/`Elf64_*` word/address/section types, `SHN_EXTABS`, and packed `Elf32_Sym`/`Elf64_Sym` layouts. Integration role is ABI/binary-tooling critical: `ctf_serialize.c` and `ctf-util.c` assume these layouts when interpreting symbol tables.

## `sources/binutils-gdb/libctf/swap.h`
- Byte-swap abstraction header that prefers platform `bswap_*` but provides inline fallbacks and a generic `swap_thing(x)` macro.
- Configuration hinges on `HAVE_BYTESWAP_H` and `HAVE_DECL_BSWAP_*`; `_Static_assert` is downgraded away for pre-C11. Integration role is endian-safe decoding of on-disk structures; study note: `swap_thing` only permits 1/2/4/8-byte objects.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/add-to-opened-ctf.c`
- Pure fixture source that declares scalars, pointers, forwards, typedefs, arrays, and concrete aggregate types to seed a readonly opened CTF dict.
- No runtime logic; its integration role is to produce stable symbols/types for `add-to-opened.c`. Study note: coverage is intentionally broad enough to test readonly rejection across integers, typedefs, structs, unions, enums, forwards, pointers, and arrays.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/add-to-opened.c`
- Test driver for modifying a `ctf_open()`ed dict: verifies that edits to existing readonly types fail with `ECTF_RDONLY`, while adding genuinely new dynamic types succeeds and survives rewrite.
- Exercises `ctf_open`, `ctf_dict_open`, many `ctf_add_*` APIs, `ctf_set_array`, `ctf_write_mem`, and `ctf_type_reference`. Risk/study: this is a regression guard around mixed readonly/dynamic state, especially reserialization of opened dicts.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct-A.c`
- Fixture defining one version of `struct A` plus `a_array`; intended to collide structurally with another TU’s `struct A`.
- Produces a used array-pointer symbol and a used static instance so dedup/lookup logic has concrete emitted references. Study note: the long-vs-int field shape difference matters only via emitted CTF, not runtime behavior.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct-B.c`
- Companion fixture with a different `struct A` layout but the same forward/`struct B` pattern.
- Integration role is to create ambiguous same-named types across compilation units for deduplication tests. Risk is intentional ambiguity in type merging.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct.c`
- Opens the test binary, resolves `a_array`, drills into its element type, and prints the kind to verify ambiguous forward handling after deduplication.
- Uses `ctf_lookup_by_name`, `ctf_type_resolve`, and `ctf_array_info`. Study note: this is checking that dedup succeeds without spurious errors even when same-name forwards map to different completed structs.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/big-struct-corruption.c`
- Regression test for large-struct member offset ordering, gated on whether the compiler already emits sane offsets and whether the target disables the scenario.
- Key helper `offsets_ascending()` iterates members via `ctf_member_next()`. Integration role is validation of big/huge struct encoding as opened from archives/symbol lookup; risk surface is large-offset handling across toolchain boundaries.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/big-struct-ctf.c`
- Fixture generating extremely large `struct big`/`struct huge` definitions with macros expanding to many 1 MiB members; on small `ptrdiff_t` targets it emits `test_disabled` instead.
- This is purely a stress corpus for CTF size/offset encoding, especially large-structure member tables. Study note: macro density is deliberate to trigger thresholds like large-member encodings.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/conflicting-type-syms-a.c`
- Minimal fixture declaring typedefs `a_t`/`b_t` and symbols `a` and `ignore2`.
- Used with the companion TU to create archive members whose same-named typedefs participate in symbol-specific lookup tests.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/conflicting-type-syms-b.c`
- Companion fixture declaring the same typedef names but different symbol placement: `b` and `ignore1`.
- Integration role is to force archive-member-specific symbol-to-type lookup and cache behavior.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/conflicting-type-syms.c`
- Tests `ctf_arc_lookup_symbol_name()` across archive members, including per-symbol dict selection, “dict only” mode, nonexistent-symbol failure, and caching of reopened dict/type pairs.
- Uses `ctf_type_aname()` for human-readable confirmation. Risk/study: explicitly checks archive lookup cache identity, not just semantic equality.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum-ctf-2.c`
- Fixture defining two enums, one with explicit negative values, and global variables of those enum types.
- Its role is to seed enumerator-iteration tests that search archives for named constants.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum-ctf.c`
- Fixture defining a small enum and a multi-valued enum plus variables `foo`/`bar`.
- Used by direct enum lookup and iteration tests to exercise both by-name and by-iterator APIs.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum-many-ctf.c`
- Fixture like `enum-ctf.c` but with a much larger enum to stress enumerator iteration over many entries.
- Study note: dense enumerator naming is useful for boundary/ordering issues without adding runtime complexity.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum-symbol-ctf.c`
- Minimal fixture exposing a variable `primary1` of anonymous enum type.
- Integration role is symbol-based enum lookup rather than named-type lookup.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum-symbol.c`
- Uses `ctf_arc_lookup_symbol_name()` to find `primary1`, then iterates its enumerators with `ctf_enum_next()`, and finally validates lookup caching.
- This specifically tests enum traversal starting from a symbol’s type, not from a textual type name.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum.c`
- Direct enum API test for `ctf_enum_value()`, `ctf_enum_name()`, `ctf_enum_iter()`, and `ctf_enum_next()`.
- Integration role is baseline coverage of per-enum queries and both iterator styles. Risks/study: iterator end conditions are explicitly checked via `ECTF_NEXT_END`.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enumerator-iteration.c`
- Broad test of archive-wide enumerator lookup and dynamic enum mutation while iterating matching dicts. It also validates strict-vs-nonstrict duplicate-enumerator policy via `ctf_dict_set_flag()`/`get_flag()`.
- Key APIs: `ctf_arc_lookup_enumerator_next()`, `ctf_add_enum()`, `ctf_add_enumerator()`, `ctf_lookup_enumerator()`. Study note: this is a strong integration test for hidden types, duplicate-name handling, and safe mutation during enumeration.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/multidim-array-ctf.c`
- Fixture declaring a three-dimensional array `a`.
- Used to ensure type-name generation and iteration handle nested arrays emitted by the compiler.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/multidim-array.c`
- Iterates all types in an opened dict and prints names of any arrays, mainly to expose multidimensional-array representation bugs.
- Uses `ctf_type_next()`, `ctf_type_kind()`, and `ctf_type_aname()`. Study note: comment explicitly documents expected compiler-version sensitivity.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/struct-iteration-ctf.c`
- Fixture defining `struct foo_t` with named members, unnamed nested structs/unions, empty aggregates, qualifiers, and a trailing member.
- This is a high-coverage corpus for member iteration, recursion into unnamed members, and name/offset lookup behavior.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/struct-iteration.c`
- Tests both `ctf_member_iter()` and recursive `ctf_member_next()` on `struct foo_t`, cross-checking `ctf_member_info()` for named members and comparing direct counts against `ctf_member_count()`.
- Integration role is structural-iteration correctness, especially unnamed-member recursion via `CTF_MN_RECURSE`. Risk/study: named unions should not expose inner members unless reached through unnamed recursion.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/struct-lookup.c`
- Focused test of `ctf_member_info()` for named direct and nested-unnamed members and of proper failure for a member hidden inside a named union.
- Prints resolved member types via `ctf_type_aname()`. Study note: this targets the recursive name lookup path rather than iterator traversal.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/unnamed-field-info-ctf.c`
- Fixture with deeply nested unnamed structs/unions inside `struct A`.
- Integration role is offset validation for recursively discovered fields that should be interpreted relative to the containing top-level struct.

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/unnamed-field-info.c`
- Compares `ctf_member_info()` bit offsets for many unnamed/nested fields against C `offsetof()` results from the included fixture definition.
- This is a precise regression guard for offset accumulation across unnamed aggregate recursion; any mismatch indicates incorrect offset rebasing.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/gzrewrite-ctf.c`
- Reuses the same fixture shape as `add-to-opened-ctf.c` to provide rich symbol/type data for compressed rewrite testing.
- No runtime logic; coverage is aimed at serialization stability plus later dynamic additions.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/gzrewrite.c`
- Regression test for `ctf_gzwrite()`: verifies deterministic consecutive gzip writes, confirms output changes after adding a new pointer type, reopens the compressed bytes, and checks both new and preexisting type/symbol lookups.
- Dependencies include `zlib`, `ctf_simple_open()`, and on-disk gzip round-tripping. Study note: this exercises the fully compressed stream path, unlike header-only compression used elsewhere.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/libctf-repeat-cu-lib.c`
- Tiny fixture parametrized by preprocessor macros to emit different `ret_t` typedefs and one `FUN()` definition per translation unit.
- Integration role is repeated-CU or conflicting-CU-name regression testing through externally controlled compilation flags.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/libctf-repeat-cu-main.c`
- Companion fixture declaring functions `a/b/c` and a local `ret_t` typedef that conflicts with possible library variants.
- Used to create a multi-CU binary for repeat-CU or deduplication behavior; runtime behavior is irrelevant beyond referencing the symbols.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/nonstatic-var-section-ld-r-ctf.c`
- Fixture with one static and one nonstatic global plus a trivial `main()`.
- Integration role is to observe how variable sections differ after full link versus `ld -r` or shared-link style processing.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/nonstatic-var-section-ld-r.c`
- Opens an `ld -r` style output and checks that both `foo` and `bar` remain available via variable lookup and by walking the data-object symtypetab.
- Exercises `ctf_lookup_variable()` and `ctf_symbol_next()`. Study note: this matches the serializer’s “don’t filter reported syms” behavior for partial-link artifacts.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/nonstatic-var-section-ld.c`
- Same core checks as the `ld -r` test, but for a full link: static `foo` should remain a variable, while nonstatic `bar` should live in the data-object section and not the variable section.
- This is a direct behavioral regression test for symtypetab/variable migration rules during final-link serialization.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/open-error-free.c`
- Memory-leak regression test that interposes `malloc`/`calloc`/`realloc`/`free`, corrupts a serialized dict, forces open failure, drains accumulated open-time warnings, and compares allocation/free counts.
- Key integration points are `ctf_write_mem()`, `ctf_simple_open()`, `ctf_errwarning_next()`, and open-error storage. Risks/study: deliberately relies on allocator interposition and is sensitive to external tooling like Valgrind.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/pptrtab-a.c`
- Minimal fixture producing typedefs and symbols needed for parent-pointer-table archive tests.
- Combined with the companion TU, it creates split ownership of typedefs/symbols across archive members.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/pptrtab-b.c`
- Companion fixture to `pptrtab-a.c`, swapping symbol roles.
- Its only purpose is to force cross-member pointer/type resolution in later lookup tests.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/pptrtab.c`
- Archive-wide regression for pointer-type lookup by name (`a_t *`) when pointee and pointer live in different dicts, and for negative lookup of `b_t *`.
- Uses `ctf_archive_next()`, `ctf_lookup_by_name()`, and `ctf_type_reference()`. Study note: this targets parent-pointer-table lazy population across archive members.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/type-add-unnamed-struct-ctf.c`
- Fixture defining `struct foo` with nested unnamed structs/unions and a self-pointer member.
- Integration role is source material for copying a complex type into a writable dict and re-querying nested members.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/type-add-unnamed-struct.c`
- Copies `struct foo` from an opened dict into a fresh writable dict with `ctf_add_type()`, then validates `ctf_member_info()` on members located inside unnamed aggregates.
- This is a regression test for preserving nested unnamed-field topology across cross-dict type cloning.

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/zrewrite.c`
- Same idea as `gzrewrite.c`, but exercises `ctf_compress_write()` and file-based reopen via `ctf_open()` rather than gzip wrappers and `ctf_simple_open()`.
- Integration role is thresholded/header-preserving compression writeout validation plus post-modification stability checks.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-compressed.c`
- Writable-linking test that forces archive creation by linking conflicting integer types, writes the result with a low threshold, reopens it, and dumps headers looking for `CTF_F_COMPRESS`.
- Important APIs: `ctf_link_add_ctf()`, `ctf_link()`, `ctf_link_write()`, `ctf_arc_bufopen()`, `ctf_dump()`. Study note: this checks both “archive members get serialized” and “compression threshold is respected”.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-nonroot-addition.c`
- Simple writable-regression test: adding a non-root enum after a root-visible forward of the same name must create a new type rather than promote the forward.
- Integration role is visibility semantics for type creation; risk is accidental root/nonroot conflation in DTD lookup/promotion code.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-nonroot-linking.c`
- Verifies that a non-root type remains non-root after linking and archive serialization by scanning dumped type text for the non-root dump sigils.
- Exercises single-input `ctf_link()` as a dedup path, then `ctf_dump(CTF_SECT_TYPE)`. Study note: this is about metadata visibility preservation, not type identity.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/error-propagation.c`
- Parent/child writable-dict regression test for APIs that recurse into parents: it intentionally invalidates imports or uses parent-owned IDs and verifies the error lands on the child dict, not only the parent.
- Key covered APIs include `ctf_func_type_info()`, `ctf_func_type_args()`, `ctf_enum_value()`, `ctf_type_encoding()`, `ctf_add_slice()`, `ctf_lookup_variable()`, and `ctf_type_aname()`. Study note: this maps directly onto many `ofp`/`fp` error-propagation patterns in `ctf-types.c`.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/libctf-bitfield-name-lookup.c`
- Constructs synthetic dicts containing many old-style bitfield variants of `"int"` plus one plain `"int"`, serializes/reopens them, and ensures name lookup resolves to the non-bitfield encoding.
- Integration role is open-time/name-table regression coverage for integer types with same names but differing bit offsets/sizes. Risk/study: heavily exercises dedup/name-lookup ordering rather than runtime semantics.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/libctf-errors.c`
- Checks that several libctf APIs return proper error sentinels across different return types (`int`, `ctf_id_t`, `ssize_t`, pointer`) instead of truncating or sign-extending unexpectedly.
- Also creates a minimal struct/member to ensure iteration errors terminate sanely. Study note: this is ABI-facing because `CTF_ERR` and negative returns must survive unusual host integer sizes.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-crash-lib.c`
- Shared regression helper that constructs parent/child dict scenarios and exercises DTD/forward replacement, member/enumerator addition, and array resetting across ownership boundaries.
- Central symbol is `dtd_crash(enum crash_method, int parent_bigger)`, with modes covering `ADD_STRUCT`, `ADD_UNION`, `ADD_MEMBER_OFFSET`, `ADD_MEMBER_ENCODED`, `ADD_ENUM`, `ADD_ENUMERATOR`, and `SET_ARRAY`. Study note: this is explicitly probing parent/child ID-space and forward-promotion bugs.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-enum.c`
- Thin wrapper invoking `dtd_crash(ADD_ENUM, ...)` for both relative ID-size orderings.
- Integration role is specialized coverage for enum completion in child dicts where the parent already owns a forward.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-enumerator.c`
- Thin wrapper invoking `dtd_crash(ADD_ENUMERATOR, ...)`.
- Tests that adding enumerators to a parent-owned enum through the child path neither crashes nor misattributes errors.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-member-encoded.c`
- Thin wrapper invoking `dtd_crash(ADD_MEMBER_ENCODED, ...)`.
- Focus is child-owned struct plus parent-owned member type, i.e. encoded-member addition across dict ownership.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-member-offset.c`
- Thin wrapper invoking `dtd_crash(ADD_MEMBER_OFFSET, ...)`.
- This case checks both legal parent-type insertion into parent-owned structs and illegal child-type insertion through a child handle.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-set-array.c`
- Thin wrapper invoking `dtd_crash(SET_ARRAY, ...)`.
- Coverage target is `ctf_set_array()` resolving and mutating parent-owned array types safely from child context.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-struct.c`
- Thin wrapper invoking `dtd_crash(ADD_STRUCT, ...)`.
- Specifically guards against mistaken promotion of a parent forward into a child-added completed struct.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-union.c`
- Thin wrapper invoking `dtd_crash(ADD_UNION, ...)`.
- Same regression shape as the struct case, but for union forwards/completions.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/pptrtab-writable-page-deep-lookup.c`
- Writable regression ensuring a child can look up a parent-owned pointer type by name even when the parent’s type table has grown more than a page and the child has not looked anything up before.
- Uses many dummy parent pointers to push IDs deep, then validates `"foo *"` succeeds while `"*foo"` fails. Study note: this targets lazy pointer-table/page-index update logic.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/pptrtab.c`
- Writable parent/child pointer-table test: creates base types in the parent, pointers in both child and parent, and repeatedly looks up `"int *"` / `"long int *"` in the child while checking referenced base IDs.
- Integration role is lazy pptrtab update correctness across additions in different dicts; risk is stale cache reuse or wrong pointer-type identity.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/reserialize-strtab-corruption.c`
- Regression test for repeated serialization and rollback not corrupting type names or string contents in a writable dict.
- Uses `ctf_write_mem()`, `ctf_type_name()`, `ctf_snapshot()`, `ctf_add_enumerator()`, and `ctf_rollback()`. This maps directly to `ctf-string.c`’s atom/provisional-strtab/ref-update machinery.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/slice-of-slice.c`
- Creates an enum, then a slice of that enum, then a slice of the slice, and verifies `ctf_enum_value()` works through both levels.
- Also adds a variable of slice type. Study note: this is a direct regression for `ctf_type_resolve_unsliced()` and slice encoding/reference traversal.

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/symtypetab-nonlinker-writeout.c`
- Strong serialization regression: builds dynamic object/function symbol tables, optionally reports a partial linker symbol set, writes the dict without linker APIs, reopens it, and verifies symbol order/type lookup.
- Key assertion is that non-linker writeout always emits complete indexed, sorted symtypetabs, ignoring reported linker symbols. This directly exercises `ctf_serialize.c` symtypetab-density and indexed-emission logic.

## `sources/binutils-gdb/libdecnumber/Makefile.in`
- Autoconf-generated make template for building static `libdecnumber.a`, with configurable decimal backend selected by `enable_decimal_float` and standard autotools rebuild/clean rules.
- Important configuration: `ALL_CFLAGS`, `PICFLAG`, `NOLTO_FLAGS`, `ADDITIONAL_OBJS`, and per-backend source rules for `decimal32/64/128`. Integration role is binary-build plumbing; study note: `bid_OBJS` are declared separately but not linked into the default archive target here.

## `sources/binutils-gdb/libdecnumber/aclocal.m4`
- Minimal aclocal output that wires in shared GCC config macros.
- Includes `dfp.m4`, `stdint.m4`, and `warnings.m4`; integration role is configure-time macro availability only, with no runtime effect.

## `sources/binutils-gdb/libdecnumber/bid/bid-dpd.h`
- ABI header for decimal BID<->DPD conversion helpers, defining local integer types, a 128-bit struct, and `_Decimal32/_64/_128` aliases when not building inside `libgcc2`.
- Declares six conversion functions (`_bid_to_dpd*`, `_dpd_to_bid*`). This is binary-tooling relevant because it fixes parameter types and the 128-bit in-memory representation used by the conversion code.

## `sources/binutils-gdb/libdecnumber/bid/bid2dpd_dpd2bid.c`
- Implements BID<->DPD conversion for decimal32/64/128 using manual multiword arithmetic, reciprocal-multiply division tricks, and lookup tables from `bid2dpd_dpd2bid.h`.
- Important machinery: macros `__mul_64x64_to_128`, `__add_128_*`, `__mul_128x128_high`; functions `_bid_to_dpd32/64/128` and `_dpd_to_bid32/64/128`. Integration role is low-level decimal encoding translation; risks/study: correctness depends on exact bitfield/combo-field manipulation and constant-table math, especially for 128-bit paths and special NaN/Inf encodings.
