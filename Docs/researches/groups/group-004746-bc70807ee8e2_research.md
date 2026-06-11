## `sources/libabigail/tests/data/test-read-write/test28-without-std-vars.xml`
Large ABIXML fixture describing an `abi-corpus` for `libtest24-drop-fns.so` on `elf-amd-x86_64`. Important symbols are exported C++ functions `foo`/`bar`, ELF symbol tables, `std::string`/allocator/type graph, and many imported libc/libstdc++ declarations that exercise read/write preservation of a rich corpus. Integration role is round-trip testing of libabigail’s XML reader/writer against a realistic DWARF-derived corpus; risks are heavy brittleness to compiler/libstdc++ versioned paths, type-id graph integrity, and accidental serializer changes that drop attributes like `architecture`, symbol bindings, or nested type references.

## `sources/libabigail/tests/data/test-read-write/test28.xml`
Companion ABIXML corpus for the same shared object and source, but without the visible `architecture` attribute on `<abi-corpus>`. It preserves the same core ABI surface: needed DSOs, function symbol table, `foo`/`bar`, `std`/`__gnu_cxx` type graphs, and imported libc declarations. Study it as the baseline for serializer comparisons where presence/absence of top-level corpus metadata may be significant; same brittleness applies around stable type IDs, mangled names, and toolchain-specific header paths.

## `sources/libabigail/tests/data/test-read-write/test3.xml`
Minimal fixture for qualified type serialization. It defines base type `int` plus `const`, `const volatile`, and `volatile` qualified variants, each with hashes and IDs. Integration role is validating that type qualifiers round-trip distinctly; main risk is conflating qualifier combinations or regenerating hashes inconsistently.

## `sources/libabigail/tests/data/test-read-write/test4.xml`
Small pointer-type fixture: `int` plus `pointer-type-def` to it. It exercises size/alignment/hash emission for pointer nodes. Useful for checking canonical pointer serialization and reader handling of referenced type IDs; risk is pointer width assumptions being implicitly 64-bit.

## `sources/libabigail/tests/data/test-read-write/test5.xml`
Reference-type fixture defining an `lvalue` reference to `int`. It isolates reference kind, size/alignment, and hash persistence. Integration role is making sure references are not confused with pointers or qualifiers during read/write.

## `sources/libabigail/tests/data/test-read-write/test6.xml`
Enum-focused fixture with two separate `enum_foo` declarations: a global `char`-backed enum and a namespaced `foo::enum_foo` backed by `int32`. Important details are duplicate enumerator values (`e2`, `e3`, `e4`) and explicit underlying-type references. This is useful for testing namespace scoping and enum layout fidelity; risks are name collisions and incorrect preservation of aliased enumerator values.

## `sources/libabigail/tests/data/test-read-write/test7.xml`
Tiny typedef fixture mapping `tchar` to `char`. It verifies typedef node serialization, including copied size/alignment metadata. Risk is reader canonicalization collapsing the typedef away when the test expects it to remain explicit.

## `sources/libabigail/tests/data/test-read-write/test8.xml`
Simple variable declaration fixture: one `char` type and global variable `foo` with mangled name `blabla`. This checks var-decl serialization of linkage metadata without surrounding functions or namespaces. Risk is losing binding/visibility/mangled-name fields on output.

## `sources/libabigail/tests/data/test-read-write/test9.xml`
Function declaration fixture inside namespace `inner`. It defines `func` with mangled name `some-mangling`, marked `declared-inline='yes'`, taking `char` and `int*`, and returning `int`. Integration role is targeted validation of function signatures plus inline/linkage metadata; risk is parameter ordering or inline flags being dropped during round-trip.

## `sources/libabigail/tests/data/test-symtab/basic/Makefile`
Builds all `*.c` files into shared libraries for symbol-table tests. Key configuration: `-fPIC`, default `-g` for pattern-built `.so` files, `no_debug_info.so` intentionally omits `-g`, and most outputs link against `link_against_me.so` to seed undefined/imported symbols. Integration role is generating controlled ELF test inputs; risks are GNU make wildcard dependence, non-portable `rm $(libs)`, and runtime linker behavior if `link_against_me.so` is not found during inspection.

## `sources/libabigail/tests/data/test-symtab/basic/aliases.c`
Defines one exported function and variable plus multiple strong and weak ELF aliases using GCC `alias` attributes. Important symbols are the alias names and weak variants, which exercise symbol-table alias detection for both functions and data. Risk is compiler/linker-specific alias semantics, especially for weak aliases and data symbol handling.

## `sources/libabigail/tests/data/test-symtab/basic/empty.c`
Deliberately empty translation unit. It provides a degenerate shared object case with no user-defined symbols. Useful for testing empty symbol tables and ensuring tools do not invent ABI content.

## `sources/libabigail/tests/data/test-symtab/basic/link_against_me.c`
Defines `undefined_variable` and `undefined_function`, despite the names, to be linked into other test DSOs. Its role is to create imported references in dependent test libraries when they call or access these symbols. Risk is name confusion during debugging because the definitions live here while other files treat them as externals.

## `sources/libabigail/tests/data/test-symtab/basic/no_debug_info.c`
Single exported function source used to build `no_debug_info.so` without `-g`. It isolates behavior of pure symbol-table readers when DWARF is absent. Risk is tests unintentionally depending on debug info elsewhere and masking the purpose of this fixture.

## `sources/libabigail/tests/data/test-symtab/basic/one_function_one_variable.c`
Defines one exported function and one exported global variable. This is a baseline mixed-symbol DSO for symtab extraction. It helps confirm function/data classification and visibility handling remain separate.

## `sources/libabigail/tests/data/test-symtab/basic/one_function_one_variable_undefined.c`
Declares external variable and function, then references both from a `static` local function. The only non-local ABI-relevant content should be undefined/imported references, not exported definitions. This fixture checks that symbol readers distinguish local code from unresolved external dependencies.

## `sources/libabigail/tests/data/test-symtab/basic/single_function.c`
One exported function only. It is the simplest positive case for function symbol discovery in a shared library. Risk is minimal; mainly useful as a control sample.

## `sources/libabigail/tests/data/test-symtab/basic/single_undefined_function.c`
Declares an external function and calls it from a `static` helper. The object should contribute an undefined function reference without exporting user symbols. Good for testing import-only function handling and filtering of static locals.

## `sources/libabigail/tests/data/test-symtab/basic/single_undefined_variable.c`
Declares one external variable and reads it via static helpers. It mirrors the previous fixture for data symbols, ensuring imported variables appear in symtab results while local helpers do not. Risk is optimization potentially removing dead code in other build modes, though the test Makefile uses default non-optimizing behavior.

## `sources/libabigail/tests/data/test-symtab/basic/single_variable.c`
Defines one exported global variable and nothing else ABI-relevant. It is the variable-only control case for shared-library symbol-table reading. Useful for verifying data symbol emission independently of functions.

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/Makefile`
Kernel-module build harness targeting Linux 4.14-style fixtures. It uses placeholder `KDIR`, runs `tinyconfig`, enables `64BIT` and `MODULES`, builds the kernel tree, then builds out-of-tree modules and deletes intermediates. Integration role is generating `.ko` files whose exported symbols can be parsed by libabigail; main risks are strong environment dependence and the non-portable use of `pushd/popd`.

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/empty.c`
Empty kernel-module source. It serves as the zero-symbol control case for module symtab tests. No dependencies beyond the kernel build system.

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/one_of_each.c`
Kernel module exporting one normal function, one GPL-only function, one normal variable, and one GPL-only variable via `EXPORT_SYMBOL`/`EXPORT_SYMBOL_GPL`. It also defines local non-exported symbols to ensure export filtering works. This is the main mixed-case fixture for module symbol class and license-tag handling.

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/single_function.c`
Kernel module exporting only `exported_function` with a normal export macro. Local function/variable provide noise that should not appear as exports. Good baseline for exported function extraction.

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/single_function_gpl.c`
Same as the previous file but with `EXPORT_SYMBOL_GPL`. It isolates GPL-only export tagging behavior. Risk is kernel-version-specific metadata format differences.

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/single_variable.c`
Exports a single global variable with `EXPORT_SYMBOL`, plus local noise. This checks module data export detection. It complements the function-only fixture.

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/single_variable_gpl.c`
Single GPL-only exported variable module. It isolates GPL-qualified data export handling. Same environment/version fragility as other kernel fixtures.

## `sources/libabigail/tests/data/test-symtab/kernel-4.19/Makefile`
Same module build recipe as the 4.14 directory, but intended for Linux 4.19 outputs. The repeated harness suggests libabigail compares symbol-table behavior across kernel versions. Risk remains placeholder `KDIR` and dependence on kernel build scripts.

## `sources/libabigail/tests/data/test-symtab/kernel-4.19/empty.c`
Empty module source for 4.19-based tests. It exists to confirm no exported symbols are synthesized from an empty module. No additional logic.

## `sources/libabigail/tests/data/test-symtab/kernel-4.19/one_of_each.c`
4.19 variant of the mixed export fixture. Same important symbols and export macros as the 4.14 version, likely to catch version-specific ELF/module metadata differences. Study against the build outputs, not source differences, since the source itself is identical.

## `sources/libabigail/tests/data/test-symtab/kernel-4.19/single_function.c`
4.19 single exported function fixture. It keeps one normal exported function and local non-exported noise. Integration role is unchanged from 4.14.

## `sources/libabigail/tests/data/test-symtab/kernel-4.19/single_function_gpl.c`
4.19 single GPL-exported function fixture. It isolates GPL symbol extraction under this kernel version. Source is intentionally minimal.

## `sources/libabigail/tests/data/test-symtab/kernel-4.19/single_variable.c`
4.19 single exported variable fixture. It checks whether module readers classify one exported data symbol correctly. Local definitions should stay hidden.

## `sources/libabigail/tests/data/test-symtab/kernel-4.19/single_variable_gpl.c`
4.19 single GPL-exported variable fixture. It exists to validate GPL-only data export parsing. Main risk is external build-environment sensitivity rather than source complexity.

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/Makefile`
Kernel 5.4 module build harness, structurally identical to earlier ones. It prepares a minimal kernel config with modules enabled, builds modules, and cleans intermediates. Important configuration is still the placeholder `KDIR`, which must be overridden in real use.

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/empty.c`
Empty source for a 5.4 kernel module. Provides the null-symbol case for this kernel version. No code-level risks.

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/one_of_each.c`
5.4 mixed export fixture with normal/GPL function and variable exports plus local symbols. Its integration role is unchanged: verify export classification and filtering in `.ko` symbol tables. Any behavioral differences would come from kernel-generated metadata, not this source.

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/single_function.c`
5.4 module exporting one normal function. Local function and variable act as non-exported controls. It is a clean unit case for module export scanning.

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/single_function_gpl.c`
5.4 module exporting one GPL-only function. It isolates handling of GPL export annotations in the generated module symtab. Minimal and intentionally repetitive.

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/single_variable.c`
5.4 module exporting one normal variable. It checks exported data symbol handling apart from functions. Local definitions should be ignored.

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/single_variable_gpl.c`
5.4 module exporting one GPL-only variable. This is the data counterpart to `single_function_gpl.c`. Environment risks dominate over source-level ones.

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/Makefile`
Kernel 5.6 variant of the out-of-tree module build recipe. It still relies on `tinyconfig`, enabling `64BIT` and `MODULES`, then building modules and removing intermediates. Integration role is producing version-specific `.ko` inputs for symtab tests.

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/empty.c`
Empty module source for 5.6 tests. It is the negative control for export enumeration. No symbols are defined.

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/one_of_each.c`
5.6 mixed export fixture. Same exported function/data set and local noise as earlier kernel versions. Useful when comparing parser behavior across changing kernel module formats.

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/single_function.c`
5.6 single normal exported function fixture. It exists as the simplest positive export case for this version. No unusual dependencies beyond `<linux/module.h>`.

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/single_function_gpl.c`
5.6 single GPL-exported function fixture. It isolates license-qualified function exports. Any differences from sibling directories are expected in build artifacts, not source.

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/single_variable.c`
5.6 single exported variable fixture. It verifies data exports remain detectable in module symtabs. Local definitions are deliberate noise.

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/single_variable_gpl.c`
5.6 single GPL-exported variable fixture. It checks GPL-only data export recognition. Same operational risks as other kernel build fixtures.

## `sources/libabigail/tests/data/test-symtab/kernel-modversions/Makefile`
Specialized kernel-module build harness enabling `MODVERSIONS` and `CONFIG_DEBUG_INFO` in addition to `64BIT` and `MODULES`. Its purpose is to generate `.ko` files with symbol versioning metadata for libabigail tests. Biggest risk is environment/setup complexity: it requires a real kernel tree and correct config tooling, but the placeholder `KDIR` defaults to a fake path.

## `sources/libabigail/tests/data/test-symtab/kernel-modversions/one_of_each.c`
Same mixed export module source as other kernel fixtures, but built under `MODVERSIONS`. The relevant distinction is not code content but the versioned symbol records the kernel build should emit. Study this alongside the Makefile because the ABI significance comes from build configuration.

## `sources/libabigail/tests/data/test-symtab/kernel/Makefile`
Generic kernel-module build recipe, effectively the non-versioned baseline outside the explicit 4.14/4.19/5.4/5.6 directories. It configures and builds an out-of-tree module set with exported symbol fixtures. Risks mirror the other kernel Makefiles: placeholder `KDIR`, dependence on kernel scripts, and shell builtins like `pushd`.

## `sources/libabigail/tests/data/test-symtab/kernel/empty.c`
Empty generic kernel-module source. It gives a no-export baseline for module symbol scanning. No code-level dependencies besides the build system.

## `sources/libabigail/tests/data/test-symtab/kernel/one_of_each.c`
Generic kernel mixed export fixture. Exports both function and variable symbols under normal and GPL-only policies, while keeping local symbols unexported. This is the central module ABI test input for export classification.

## `sources/libabigail/tests/data/test-symtab/kernel/single_function.c`
Generic kernel module exporting one normal function. It is the cleanest function-export case in the generic kernel set. Local symbols should not appear in exported views.

## `sources/libabigail/tests/data/test-symtab/kernel/single_function_gpl.c`
Generic kernel module exporting one GPL-only function. It isolates GPL-qualified exports in the non-version-specific directory. Minimal by design.

## `sources/libabigail/tests/data/test-symtab/kernel/single_variable.c`
Generic kernel module exporting one normal variable. It is the data-only counterpart to `single_function.c`. Useful for checking symbol kind classification.

## `sources/libabigail/tests/data/test-symtab/kernel/single_variable_gpl.c`
Generic kernel module exporting one GPL-only variable. It isolates GPL-only data export handling. Main study note is that export visibility is driven by the macro, not C linkage alone.

## `sources/libabigail/tests/data/test-write-read-archive/test0.xml`
Minimal archive round-trip fixture with a single top-level `int` type and `version='1.0'`. It validates the archive writer/reader can preserve the smallest legal `abi-instr`. Risk is low; it mainly guards against regressions in document framing.

## `sources/libabigail/tests/data/test-write-read-archive/test1.xml`
Archive fixture with one nested namespace `foo` containing `int`. It checks namespace container serialization in archive mode. Useful baseline for scoping preservation.

## `sources/libabigail/tests/data/test-write-read-archive/test2.xml`
More complex archive fixture spanning multiple namespaces (`foo`, `bar`, `baz::barbaz`) plus one global `char`. It tests nested scope ordering and coexistence of global and namespaced types. Risk is reader/writer reordering or flattening namespaces incorrectly.

## `sources/libabigail/tests/data/test-write-read-archive/test3.xml`
Archive-mode version of the qualified-type fixture: base `int` plus `const`, `volatile`, and `const volatile`. It ensures archive serialization preserves qualifier combinations even without explicit hashes. Good comparison point against `test-read-write/test3.xml`.

## `sources/libabigail/tests/data/test-write-read-archive/test4.xml`
Archive-mode pointer fixture with `int` and `int*`. It tests type reference resolution in the archive reader/writer path. Main risk is mishandling pointer size/alignment defaults.

## `sources/libabigail/tests/generate-perf-test-data.py`
Python 3 generator for synthetic ABIXML used by a quadratic-regression performance test. Important configuration is `OUT_DIR`, `V0_COUNT = 10`, `V1_COUNT = 20000`, and `write_abi()`, which emits only an `abi-corpus` and `elf-function-symbols` list of unreferenced global function symbols. Integration role is producing large diff inputs that stress hash-based set difference and alias lookup paths; risks are filesystem assumptions about the output directory and intentionally large test size impacting CI runtime if counts are increased.

## `sources/libabigail/tests/lib/catch.cc`
Catch2 test runner shim: `#define CATCH_CONFIG_MAIN` before including `lib/catch.hpp`. Its entire purpose is to instantiate `main` once for Catch-based test binaries. Integration risk is ODR/multiple-definition conflicts if another translation unit also defines `CATCH_CONFIG_MAIN`.
