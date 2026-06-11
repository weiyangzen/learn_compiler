## `sources/binutils-gdb/libiberty/configure.ac`
- **Purpose:** Autoconf entrypoint for `libiberty`; probes host/compiler capabilities, decides which replacement objects libiberty must build, and emits `config.h`, `Makefile`, `testsuite/Makefile`, plus host fragment wiring via `xhost-mkfrag`.
- **Important configuration/symbols:** `with_target_subdir`, `with_build_subdir`, `with_cross_host`, `with_newlib`, `--enable-multilib`, `--enable-install-libiberty`, `MAINT/NOTMAINT`, `MAKEINFO/BUILD_INFO`, `AR_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`, `PICFLAG`, `NOASANFLAG`, `CET_HOST_FLAGS`, `INSTALL_DEST`, `pexecute`.
- **Dependency/probe surface:** uses GCC/binutils-local m4 macros (`GCC_NO_EXECUTABLES`, `CLANG_PLUGIN_FILE`, `GCC_PLUGIN_OPTION`, `ACX_PROG_CC_WARNING_OPTS`, `GCC_PICFLAG`, `GCC_CET_HOST_FLAGS`, `GCC_CHECK_ASSEMBLER_HWCAP`, libiberty-specific `libiberty_*` macros), standard Autoconf feature tests, and host-specific fragments under `libiberty/config/`.
- **Integration role:** central portability policy for libiberty. It decides when to `AC_LIBOBJ` fallback implementations, which `HAVE_*` macros consumers compile against, whether shared/PIC builds are enabled, and where target installs land in cross builds.
- **Risks:** very branchy host logic; behavior differs substantially for `newlib`, MinGW, DJGPP, VxWorks, Android, HP-UX, etc. Some logic depends on compile/link probes and can drift from modern toolchains. `AC_TRY_COMPILE`/legacy autoconf idioms make maintenance harder. Generated `xhost-mkfrag` and multilib re-entry are easy to break.
- **Study notes:** follow the control flow in three passes: build layout/topdir resolution, toolchain/shared-lib setup, then replacement-function selection. The large `funcs`/`checkfuncs` lists are the contract for what libiberty may provide.

## `sources/binutils-gdb/libiberty/copysign.c`
- **Purpose:** fallback implementation of `copysign(double,double)` for platforms lacking a libc version.
- **Important symbols:** endian-gated unions `__ieee_double_shape_type` and `__ieee_float_shape_type`; actual exported symbol is `copysign`.
- **Dependencies/configuration:** depends on compile-time endian macros `__IEEE_BIG_ENDIAN` / `__IEEE_LITTLE_ENDIAN` and optionally `__SMALL_BITFIELDS`; includes only `ansidecl.h`.
- **Integration role:** portability shim in libiberty; either flips the sign bit directly for IEEE layouts or uses a relational fallback when layout macros are unavailable.
- **Risks:** bitfield/union type-punning is ABI- and compiler-sensitive. The non-IEEE fallback is semantically weak: it does not preserve `-0.0`, may mishandle NaNs, and relies on comparisons rather than sign-bit transfer. The float-shape unions are defined here but unused in the visible function.
- **Study notes:** the real logic is tiny; most of the file is layout description for legacy targets. Treat this as “best-effort portability code,” not numerics-grade behavior.

## `sources/binutils-gdb/libiberty/cp-demangle.c`
- **Purpose:** main GNU V3 / Itanium C++ ABI demangler implementation, including parsing mangled names into `demangle_component` trees and printing them back as human-readable C++/Java forms.
- **Important symbols/configuration:** public/core entrypoints `cplus_demangle_v3`, `cplus_demangle_v3_callback`, `java_demangle_v3`, `__cxa_demangle`, `__gcclibcxx_demangle_callback`, `cplus_demangle_mangled_name`, `cplus_demangle_type`, `cplus_demangle_print[_callback]`; large operator table `cplus_demangle_operators`; builtin type table `cplus_demangle_builtin_types`; mode macros `IN_LIBGCC2`, `IN_GLIBCPP_V3`, `STANDALONE_DEMANGLER`, `CP_DEMANGLE_DEBUG`, `CHECK_DEMANGLER`, `CP_DYNAMIC_ARRAYS`.
- **Dependencies:** uses `demangle.h` AST/type definitions, internal parser state from `cp-demangle.h`, libiberty helpers, libc allocation/string APIs, and optional `alloca`/VLA stack storage. Java formatting and standalone filter mode are compiled from the same file.
- **Integration role:** this is the implementation behind libiberty demangling and the C++ ABI runtime demangler. It also exposes AST-building helpers used by `cp-demint.c` and constructor/destructor classification helpers.
- **Risks:** very high parser/printer complexity, lots of recursive descent and stateful substitution handling. Stack usage can be large because component/substitution arrays are sized from mangled-name length and may live on stack via VLA/`alloca`; recursion limits and `MAX_RECURSION_COUNT` mitigate but do not eliminate fragility. Many legacy/extension paths coexist: old unresolved-name grammar, Java formatting, fold expressions, modules, lambdas, structured bindings, constraints, clone suffixes.
- **Study notes:** split understanding into four layers: `d_info` state and token helpers, tree constructors (`d_make_*`), grammar parsers (`d_*` functions like `d_name`, `d_expression`, `d_function_type`), then printers (`d_print_*`). The `expansion` counter is used as a size estimate, not as semantic state.

## `sources/binutils-gdb/libiberty/cp-demangle.h`
- **Purpose:** internal header shared by `cp-demangle.c` and `cp-demint.c`; defines parser state, operator/builtin metadata, and low-level cursor macros.
- **Important symbols:** `struct demangle_operator_info`, `enum d_builtin_type_print`, `struct demangle_builtin_type_info`, `struct d_info`, cursor helpers `d_peek_char`, `d_peek_next_char`, `d_advance`, `d_check_char`, `d_next_char`, `d_str`, and internal linkage macro `CP_STATIC_IF_GLIBCPP_V3`.
- **Dependencies/configuration:** relies on `struct demangle_component` from `demangle.h`; `CHECK_DEMANGLER` swaps fast macros for checked inline helpers that abort on cursor misuse.
- **Integration role:** defines the ABI between the parser/printer core and the separate component-interface module. It also controls symbol visibility differences when embedding into `libstdc++`/`libgcc`.
- **Risks:** heavy macro use means parser correctness depends on callers obeying cursor preconditions documented in comments. This header is explicitly not for general inclusion; leaking it wider would couple outside code to fragile internals.
- **Study notes:** `struct d_info` is the key object to memorize; nearly every parser routine mutates `n`, `next_comp`, `next_sub`, `last_name`, and `expansion`.

## `sources/binutils-gdb/libiberty/cp-demint.c`
- **Purpose:** auxiliary “component interface” layer for demangler ASTs; exposes builder/fill helpers and a heap-owning parse-to-components API without dragging in the full printer logic.
- **Important symbols:** `cplus_demangle_fill_component`, `cplus_demangle_fill_builtin_type`, `cplus_demangle_fill_operator`, `cplus_demangle_v3_components`.
- **Dependencies:** directly depends on tables and parser entrypoints exported from `cp-demangle.c` via `cp-demangle.h`, plus `demangle.h` public component definitions and libc allocation routines.
- **Integration role:** lets external code construct or obtain `demangle_component` trees programmatically. `cplus_demangle_v3_components` returns the root plus an owning allocation in `*mem` for caller-managed lifetime.
- **Risks:** ownership is manual and split across return value plus `*mem`. `cplus_demangle_fill_component` only accepts a subset of component kinds; newer AST node kinds added in `cp-demangle.c` may not automatically be supported here, so interface drift is a maintenance risk.
- **Study notes:** this file is thin glue. The interesting part is the contract: parse on heap, free `subs` immediately, and transfer `comps` ownership to the caller only on success.

## `sources/binutils-gdb/libiberty/cplus-dem.c`
- **Purpose:** top-level demangling dispatcher for libiberty; selects the active demangling engine and contains the Ada/GNAT demangler implementation.
- **Important symbols:** global `current_demangling_style`, table `libiberty_demanglers`, selectors `cplus_demangle_set_style` and `cplus_demangle_name_to_style`, dispatcher `cplus_demangle`, Ada-specific `ada_demangle`.
- **Dependencies:** depends on `demangle.h` style flags/macros, `safe-ctype.h` character predicates, libiberty allocation helpers, and external demanglers (`rust_demangle`, `cplus_demangle_v3`, `java_demangle_v3`, `dlang_demangle`).
- **Integration role:** common entrypoint used by consumers that do not want to choose a specific language ABI demangler. It also prioritizes Rust before GNU V3 because legacy Rust symbols can overlap the C++ pattern space.
- **Risks:** `current_demangling_style` is mutable global state, so behavior is process-global rather than thread-local. `cplus_demangle` mixes auto-detection and forced-style logic, which can be surprising. `ada_demangle` is handwritten string logic with many special cases and fallback-to-`<name>` behavior.
- **Study notes:** the dispatcher is simple; most file-specific complexity is in `ada_demangle`, which parses GNAT naming conventions by pattern matching rather than building an AST.

## `sources/binutils-gdb/libiberty/crc32.c`
- **Purpose:** table-driven CRC-32 implementation used by libiberty/GDB tooling.
- **Important symbols:** static `crc32_table[256]`; exported function `xcrc32(const unsigned char *buf, int len, unsigned int init)`.
- **Dependencies/configuration:** optional `config.h`; public declaration likely comes from `libiberty.h`. The file documents the exact CRC parameters: polynomial `0x04c11db7`, non-reflected input/output, no final XOR.
- **Integration role:** utility hash routine, explicitly documented as matching GDB remote protocol `qCRC` behavior when initialized with `0xffffffff`.
- **Risks:** API uses signed `int len`; negative lengths are not validated. Implementation is fast and simple but locked to this specific nonstandard CRC-32 variant, so callers must not assume ZIP/ethernet-style reflected CRC semantics.
- **Study notes:** this is not generic CRC infrastructure; it is one concrete algorithm chosen because it composes cleanly across multiple buffers by feeding the returned CRC back as `init`.
