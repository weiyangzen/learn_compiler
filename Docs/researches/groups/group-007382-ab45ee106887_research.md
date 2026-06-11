## `sources/mold/test/ctors-in-init-array.sh`
Purpose: regression for constructor/destructor ordering when legacy `.ctors*`/`.dtors*` sections coexist with GNU `constructor`/`destructor` attributes. Important symbols/config: explicit sectioned arrays `ctors65435`, `ctors65433`, `ctors`, `dtors*`, plus `init1/init2/fini1/fini2`; link uses `$CC -B.` and runtime output enforces exact init/fini sequence. Dependencies/integration: relies on `common.inc`, compiler section attributes, and `$QEMU`; validates mold’s init-array translation/sort rules. Risks/study notes: ordering semantics are subtle and ABI-sensitive; this script is a compact map of priority interactions between old and new ctor/dtor mechanisms.

## `sources/mold/test/dead-debug-sections.sh`
Purpose: checks that linking with debug info and dead duplicate C++ static constructors still yields a runnable binary and valid DWARF. Important symbols/config: two translation units each define `Foo` and globals `x`/`y`, third unit prints `msg`; guarded by `dwarfdump` availability. Dependencies/integration: uses `$CXX -g`, runtime check, then `dwarfdump $t/exe`; exercises debug-section preservation under normal link. Risks/study notes: the test is intentionally weak on exact contents and only asserts DWARF readability, so it catches corruption more than semantic debug regressions.

## `sources/mold/test/debug-macro-section.sh`
Purpose: verifies `.debug_macro` emission/import handling for `-g3`. Important symbols/config: header `a.h` defines macros `A`/`B`; two objects include it; final check rejects `DW_MACRO_import` entries with offset `0x0`. Dependencies/integration: depends on `$OBJDUMP --dwarf=macro`; validates linker-side macro debug merging. Risks/study notes: failure mode is a malformed import reference rather than runtime breakage.

## `sources/mold/test/default-symver-version-script.sh`
Purpose: tests `--default-symver` together with a version script. Important symbols/config: single exported `foo`, version script `{ global: foo; local: *; };`, expected dynsym name `foo@@c.so`. Dependencies/integration: uses `readelf --dyn-syms`; ensures default version naming picks output file name when explicit script scopes visibility. Risks/study notes: symbolic expectation is string-based and tied to output filename.

## `sources/mold/test/default-symver.sh`
Purpose: validates `-default-symver` default version naming, with and without `--soname`. Important symbols/config: `foo` in a shared object; expected symbol versions are `@@b.so` then `@@bar`. Dependencies/integration: uses `readelf --dyn-syms`; covers interaction between output basename and DT_SONAME. Risks/study notes: regression target is version-name source selection.

## `sources/mold/test/defsym-lto.sh`
Purpose: checks `-defsym` works across LTO, even when aliasing a live symbol to an otherwise dead function. Important symbols/config: LTO object defines `dead_func`, references undefined `live_func`, link maps `live_func=dead_func`. Dependencies/integration: gated by `test_cflags -flto`; exercises linker/plugin symbol rewriting before LTO dead-code decisions. Risks/study notes: this specifically guards against LTO dropping the aliased implementation.

## `sources/mold/test/defsym-missing-symbol.sh`
Purpose: verifies missing RHS targets in `-defsym` produce a clear undefined-symbol diagnostic. Important symbols/config: trivial `main`; link uses `-defsym=foo=bar` and expects `undefined symbol: bar`. Dependencies/integration: shell `not` harness from `common.inc`. Risks/study notes: diagnostics are part of contract here.

## `sources/mold/test/defsym.sh`
Purpose: tests `-defsym` for absolute values and symbol aliasing in a PIE. Important symbols/config: undefined `foo`, `bar`, `baz`; link assigns `foo=16`, `bar=0x2000`, `baz=print`, then runtime prints their addresses. Dependencies/integration: checks both absolute symbol materialization and function alias binding. Risks/study notes: address formatting is architecture/runtime sensitive but kept simple.

## `sources/mold/test/defsym2.sh`
Purpose: confirms `-defsym=bar=foo` exports an alias in a shared object. Important symbols/config: one `foo` definition, shared link, `nm -D` must show `bar`. Dependencies/integration: simple dynsym alias regression. Risks/study notes: does not inspect binding/type details, only presence.

## `sources/mold/test/demangle-cpp.sh`
Purpose: verifies diagnostic demangling heuristics distinguish raw C++ mangled names from Rust-like contexts. Important symbols/config: unresolved `_ZN2ns7versionEv`; first object should report `ns::version()`, second adds `.comment` containing `rustc version x.y.z` and expects different formatting (`ns::versionv` check guards mis-demangling). Dependencies/integration: error-output matching only. Risks/study notes: linker is inferring language context from object metadata; brittle but useful regression coverage.

## `sources/mold/test/demangle-rust.sh`
Purpose: checks Rust v0 symbol names are demangled in diagnostics. Important symbols/config: unresolved long `_R...` symbol; expected message contains a human-readable Rust path/closure chain. Dependencies/integration: stderr grep regression for Rust demangler path. Risks/study notes: symbol is intentionally gnarly to cover nested generics/closures.

## `sources/mold/test/demangle.sh`
Purpose: exercises `-demangle`, `-no-demangle`, and default behavior for C++ vs plain C unresolved symbols. Important symbols/config: unresolved `_Z3fooii` and `Pi`; default and `-demangle` should show `foo(int, int)`, `-no-demangle` should show raw mangling, plain C symbol stays `Pi`. Dependencies/integration: diagnostic formatting regression. Risks/study notes: ensures demangling is opt-out by default for C++-style names only.

## `sources/mold/test/depaudit.sh`
Purpose: tests emission of dependency-audit dynamic tags. Important symbols/config: baseline executable has no audit tag; `--depaudit=libdepaudit.so` emits one; combining `--depaudit=foo` with `-P,bar` yields `foo:bar`. Dependencies/integration: uses `readelf --dynamic`; validates DT_DEPAUDIT string formatting. Risks/study notes: purely ELF metadata, no runtime auditing performed.

## `sources/mold/test/depaudit2.sh`
Purpose: checks audit info propagates from a shared object and combines with link-time `--depaudit`. Important symbols/config: `a.so` defines `la_version`, `b.so` linked with `--audit=$t/a.so`, executables inspect resulting audit library strings. Dependencies/integration: tests DT_AUDIT/DT_DEPAUDIT interaction across DSO/exe boundaries. Risks/study notes: runtime behavior is not exercised; only metadata composition.

## `sources/mold/test/dependency-file-lto.sh`
Purpose: verifies `-dependency-file` works for LTO links and omits temp paths. Important symbols/config: one `-flto` object; depfile must list `/exe:.../a.o`, separate `a.o:` target, and no `/tmp`. Dependencies/integration: regression for dependency output after plugin-driven links. Risks/study notes: path normalization/stability is the key concern.

## `sources/mold/test/dependency-file-response-file.sh`
Purpose: checks dependency-file generation when linker options arrive through a response file. Important symbols/config: response file contains object plus `-Wl,-dependency-file=$t/dep`; resulting depfile is validated similarly to the basic case. Dependencies/integration: covers argument-expansion path. Risks/study notes: ensures response parsing preserves side-effect options.

## `sources/mold/test/dependency-file.sh`
Purpose: basic `-dependency-file` regression. Important symbols/config: one object, depfile must contain target `dependency-file/exe:` and prerequisite `a.o:`. Dependencies/integration: validates emitted Make-style dependency format. Risks/study notes: simpler than the LTO/response variants; mostly baseline coverage.

## `sources/mold/test/disable-new-dtags.sh`
Purpose: verifies RUNPATH/RPATH selection under new-dtags flags. Important symbols/config: `-rpath=/foo` defaults to `RUNPATH`; `-enable-new-dtags` stays `RUNPATH`; `-disable-new-dtags` yields `RPATH`. Dependencies/integration: tests dynamic tag policy bits. Risks/study notes: useful when matching GNU ld behavior for legacy loaders.

## `sources/mold/test/discard-section.sh`
Purpose: checks manual section discarding and undoing. Important symbols/config: object defines `.foo` and `.bar`; `--discard-section=.foo` removes one, later command discards both then restores `.foo` with `--no-discard-section=.foo`. Dependencies/integration: uses `readelf -SW`; covers section-level filtering rules. Risks/study notes: option ordering matters.

## `sources/mold/test/discard.sh`
Purpose: exercises symbol stripping levels `--discard-locals`, `--discard-all`, and `--strip-all`. Important symbols/config: assembler file defines `_start`, global `foo`, local `.Lbar`; multiple links inspect symbol-table retention. Dependencies/integration: direct `./mold` invocation, architecture skips for targets with incompatible local-label behavior. Risks/study notes: distinguishes local-label stripping from broader global/symtab stripping.

## `sources/mold/test/dso-undef.sh`
Purpose: ensures an executable can satisfy a DSO’s undefined reference using a static archive and export that symbol dynamically. Important symbols/config: `b.so` references `foo`, archive `d.a` defines it, executable references `bar`; final dynsym must contain `foo`. Dependencies/integration: checks resolution path from DSO undef through archive extraction into exe export set. Risks/study notes: subtle area for ELF interposition/import-export logic.

## `sources/mold/test/dt-init.sh`
Purpose: validates explicit `-init`/`-fini` dynamic tags on DSOs. Important symbols/config: `c.so` has plain functions, `d.so` linked with `-init,init -fini,fini`; runtime output distinguishes tagged vs untagged DSO. Dependencies/integration: multiple arch/libc skips because init/fini support varies. Risks/study notes: good study case for DT_INIT/DT_FINI vs ordinary exported functions.

## `sources/mold/test/dt-needed.sh`
Purpose: checks DT_NEEDED name selection from explicit DSOs vs `-l` search and SONAME presence. Important symbols/config: `libfoo.so` has soname `libfoo`, `libbar.so` has none; executable dynamic tags differ accordingly. Dependencies/integration: validates loader-facing dependency names. Risks/study notes: when SONAME is absent, path/basename behavior becomes important.

## `sources/mold/test/duplicate-error-archive.sh`
Purpose: makes sure duplicate symbols are tolerated for repeated archives normally but diagnosed under `--whole-archive`. Important symbols/config: archive `b.a` contains `foo`; linking same archive twice succeeds unless both are forced in via `--push-state,--whole-archive`. Dependencies/integration: tests archive extraction semantics vs full inclusion. Risks/study notes: diagnostic must mention duplicate `foo`.

## `sources/mold/test/duplicate-error-gc-sections.sh`
Purpose: ensures duplicate symbol errors are not suppressed by `-gc-sections`. Important symbols/config: linking `a.o` twice should fail with duplicate `foo`, with and without section GC. Dependencies/integration: skips TSAN-instrumented mold builds. Risks/study notes: GC must not mask symbol-table conflicts established earlier.

## `sources/mold/test/duplicate-error-lto.sh`
Purpose: same duplicate-symbol regression for LTO objects. Important symbols/config: one `foo` LTO object passed twice; link with `-flto` must still error. Dependencies/integration: plugin path coverage for duplicate detection. Risks/study notes: LTO can delay materialization, so this guards early/late conflict handling.

## `sources/mold/test/duplicate-error.sh`
Purpose: direct mold regression for duplicate `main` from the same object passed twice. Important symbols/config: assembler object exports `main`; error text must mention both object references. Dependencies/integration: exercises raw linker diagnostic formatting. Risks/study notes: file-origin reporting matters for usability.

## `sources/mold/test/dynamic-dt-debug.sh`
Purpose: checks executables get a DT_DEBUG entry while shared libraries do not. Important symbols/config: `readelf --dynamic` on exe must show `(DEBUG)`; on shared object must not. Dependencies/integration: ELF metadata baseline. Risks/study notes: DT_DEBUG is loader-related and only meaningful for executables.

## `sources/mold/test/dynamic-linker.sh`
Purpose: validates `.interp` creation rules. Important symbols/config: bare `_start` linked with no dynamic linker yields no `.interp`; `--dynamic-linker=/foo/bar` adds one; `-static` suppresses it again. Dependencies/integration: direct mold invocation without CRT. Risks/study notes: demonstrates that explicit interpreter is ignored for static outputs.

## `sources/mold/test/dynamic-list-data.sh`
Purpose: tests `-dynamic-list-data` exports data symbols but not functions from an executable. Important symbols/config: `foo` is data, `bar` is function; dynsym should include only `foo`. Dependencies/integration: export-policy regression for executables. Risks/study notes: contrasts with function-focused dynamic-list tests.

## `sources/mold/test/dynamic-list.sh`
Purpose: exercises three ways to export selected executable symbols: `-dynamic-list`, `--export-dynamic-symbol-list`, and repeated `--export-dynamic-symbol`. Important symbols/config: `foo`/`bar` initially absent from dynsym, then present under each option form. Dependencies/integration: tests parser equivalence for symbol export controls. Risks/study notes: baseline for executable export selection.

## `sources/mold/test/dynamic-list2.sh`
Purpose: extends dynamic-list coverage to mixed C/C++ names and `extern "C++"` matching. Important symbols/config: list file exports C `foo` and C++ `"baz(int)"`; `bar` stays local. Dependencies/integration: ensures linker can parse version-script-like C++ patterns for export lists. Risks/study notes: name matching depends on demangled signatures.

## `sources/mold/test/dynamic-list3.sh`
Purpose: tests wildcard/glob matching in dynamic symbol lists. Important symbols/config: patterns `xyz` and `foo*bar*[abc]x`; output should include matching names only. Dependencies/integration: same matching engine likely shared with version scripts. Risks/study notes: useful study file for bracket-expression semantics.

## `sources/mold/test/dynamic-list4.sh`
Purpose: validates that dynamic-list-limited exports affect symbol interposition between DSOs. Important symbols/config: `b.so` exports only `foo`/`bar`, not `baz`; when `d.so` is loaded first, its `foo`/`bar` interpose but `baz1` remains from `b.so`. Dependencies/integration: runtime test of export surface, not just dynsym contents. Risks/study notes: demonstrates integration role of export policy in dynamic binding behavior.

## `sources/mold/test/dynamic.sh`
Purpose: smoke test for ordinary dynamic executable layout. Important symbols/config: assembler `main`; resulting executable must DT_NEEDED `libc` and have unresolved dynamic `__libc_start*`. Dependencies/integration: inspects dynamic symbol table with `--use-dynamic`. Risks/study notes: minimal link proving dynamic startup wiring.

## `sources/mold/test/emit-relocs-cpp.sh`
Purpose: checks `-emit-relocs` preserves relocation sections in a C++ executable. Important symbols/config: executable should run and contain `rela?.text` and `rela?.eh_frame`. Dependencies/integration: architecture skip for ARM; validates relocation-section emission beyond plain text. Risks/study notes: `.eh_frame` relocation retention is important for debugging/unwinding tools.

## `sources/mold/test/emit-relocs-dead-sections.sh`
Purpose: regression for `-emit-relocs` when dead C++ constructor sections exist. Important symbols/config: two similar objects with globals `x`/`y`, one `main`; runtime checks only one “Hello world” path. Dependencies/integration: tests coexistence of reloc emission with section liveness/debug info. Risks/study notes: less explicit than other tests; likely guarding prior crash/corruption.

## `sources/mold/test/emit-relocs.sh`
Purpose: basic `-emit-relocs` smoke test for C code. Important symbols/config: executable prints “Hello world” and must retain `rela?.text`. Dependencies/integration: verifies reloc section emission in final executable. Risks/study notes: foundation for tooling that consumes post-link relocations.

## `sources/mold/test/empty-dso.sh`
Purpose: ensures linking a shared object from another shared object without referenced members still produces a DT_NEEDED edge. Important symbols/config: `b.so` from `a.o`, then `./mold -shared -o c.so b.so`; dynamic section must mention `/b.so`. Dependencies/integration: covers DSO-as-input handling. Risks/study notes: “empty” here means no object members extracted, not truly symbol-free.

## `sources/mold/test/empty-file.sh`
Purpose: checks an empty version script file is accepted and does not break linking. Important symbols/config: empty `$t/b.script` passed to `--version-script`; executable still runs. Dependencies/integration: parser robustness test. Risks/study notes: useful for build systems that generate optional scripts.

## `sources/mold/test/empty-input.sh`
Purpose: verifies zero-byte object input is rejected as unknown file type. Important symbols/config: `touch $t/a.o`; link must fail with `unknown file type`. Dependencies/integration: input validation baseline. Risks/study notes: important to fail cleanly rather than crash.

## `sources/mold/test/empty-version.sh`
Purpose: tests `.symver` with empty version names (`@` and `@@`). Important symbols/config: `foo1` aliased as `bar1@`, `foo2` as `bar2@@`; shared object dynsym should contain both. Dependencies/integration: unusual symbol-version edge case. Risks/study notes: empty-version forms are rare and easy to mishandle in parsers/serializers.

## `sources/mold/test/entry.sh`
Purpose: checks `-e` sets ELF entry point to arbitrary absolute symbols. Important symbols/config: assembler equates `foo=0x1000`, `bar=0x2000`; `readelf -e` must reflect selected address. Dependencies/integration: skipped on PPC64 due to `.opd` indirection. Risks/study notes: demonstrates entry can target ABS symbols, not only code labels.

## `sources/mold/test/exception-multiple-ehframe.sh`
Purpose: regression for relocatable links when `.eh_frame` appears under inconsistent casing/names before merge. Important symbols/config: two C++ throwing objects; Perl rewrites `.eh_frame` ↔ `.EH_FRAME` around a relocatable link; final executable must unwind both `foo()` and `bar()`. Dependencies/integration: strong ABI/debug-unwind coverage. Risks/study notes: case-munging implies prior bug in section recognition/merge logic.

## `sources/mold/test/exception.sh`
Purpose: broad exception-handling smoke matrix across PIC/non-PIC, PIE/non-PIE, static/dynamic, GC, large code model, and stripped binaries. Important symbols/config: single throw/catch `main`; conditional builds `exe1`..`exe12` based on target support. Dependencies/integration: major end-to-end unwind/regression suite. Risks/study notes: many skips and environment sensitivities; failures can implicate relocations, EH frame headers, or runtime ABI glue.

## `sources/mold/test/exclude-libs.sh`
Purpose: validates `-exclude-libs` hides archive-provided symbols from shared-object dynsym. Important symbols/config: archives `c.a`/`d.a` provide `foo`/`bar`, object `e.o` defines `baz`; different `-exclude-libs` forms progressively hide `foo`/`bar` while keeping `baz`. Dependencies/integration: tests export filtering by archive basename and `ALL`. Risks/study notes: important for controlling accidental ABI surface from static convenience libs.

## `sources/mold/test/exclude-libs2.sh`
Purpose: checks `-exclude-libs` does not incorrectly hide a non-archive definition that overrides an archive symbol. Important symbols/config: archive `b.a` has assembler `foo`, object `c.o` defines C `foo`; final dynsym must still contain `foo`. Dependencies/integration: symbol provenance matters. Risks/study notes: regression against over-broad hiding by name alone.

## `sources/mold/test/exclude-libs3.sh`
Purpose: verifies `-exclude-libs=ALL` still exports needed non-archive symbols to satisfy internal references. Important symbols/config: archive member defines `bar` calling `foo`; object `c.o` defines `foo`; dynsym must contain `foo`. Dependencies/integration: tests interaction between hidden archive members and visible root definitions. Risks/study notes: export suppression must respect actual ABI needs.

## `sources/mold/test/execstack.sh`
Purpose: tests `-z execstack` and `-z noexecstack` handling for `GNU_STACK`. Important symbols/config: executable segment flags should switch between `RWE` and `RW`, with default non-exec stack. Dependencies/integration: ELF program-header metadata regression. Risks/study notes: option ordering is explicit: later `-z,noexecstack` wins.

## `sources/mold/test/execute-only.sh`
Purpose: checks `--execute-only` can produce a runnable binary with execute-only load segments. Important symbols/config: simple `printf` program; `readelf --segments` must show an executable `LOAD` segment without read/write flags. Dependencies/integration: multiple arch skips where text/data/ABI rules conflict. Risks/study notes: execute-only is highly target-specific.

## `sources/mold/test/export-dynamic.sh`
Purpose: verifies `--export-dynamic` exports visible globals from an executable but respects hidden visibility. Important symbols/config: assembler defines hidden `foo`, global `bar`, `_start`; dynsym should contain `bar` and `_start`. Dependencies/integration: direct mold link against a dummy shared object. Risks/study notes: hidden `foo` is implicit negative case.

## `sources/mold/test/export-from-exe.sh`
Purpose: checks executable-defined functions used by a DSO become dynamically exported as needed. Important symbols/config: exe defines `expfn1`/`expfn2`, DSO references `expfn1`; final exe dynsym is expected to include both names. Dependencies/integration: exercises import/export computation for executable-to-DSO calls. Risks/study notes: the fact `expfn2` is also exported suggests broader export policy than “only referenced by DSO”.

## `sources/mold/test/fatal-warnings.sh`
Purpose: confirms `-fatal-warnings` turns linker warnings into failure. Important symbols/config: duplicate common `foo` with `-warn-common`; first link succeeds, second with `-fatal-warnings` fails. Dependencies/integration: warning policy regression. Risks/study notes: pairs with `no-warnings.sh` for precedence behavior.

## `sources/mold/test/filler.sh`
Purpose: tests `--filler` byte controls padding bytes in static output. Important symbols/config: aligned globals force padding; binary built with `0xfe` is patched to `0x00` and must match a binary linked directly with `0x00`. Dependencies/integration: compares raw `od` dumps. Risks/study notes: clever binary-diff strategy isolates filler-byte effects.

## `sources/mold/test/filter.sh`
Purpose: verifies `--filter`/`-F` emit ELF filter library tags in a shared object. Important symbols/config: `readelf --dynamic` must show `Filter library: [foo]` and `[bar]`. Dependencies/integration: metadata-only test for rarely used DT_FILTER/DT_AUXILIARY-style features. Risks/study notes: no runtime filtering behavior exercised.

## `sources/mold/test/func-addr.sh`
Purpose: checks function pointer equality for imported shared-library functions in a non-PIE executable. Important symbols/config: shared `fn`, executable stores `Func *const ptr = fn`, runtime prints `fn == ptr`. Dependencies/integration: guards PLT/function-address canonicalization. Risks/study notes: especially relevant on targets where call stubs and symbol addresses can diverge.

## `sources/mold/test/gc-sections-start-stop.sh`
Purpose: tests GC of named data sections alongside synthetic `__start_/__stop_` symbols. Important symbols/config: `dead_data` in section `foo`, `live_data` in `bar`, main references `__start_bar`/`__stop_bar`; GC should retain only `bar`-related pieces. Dependencies/integration: validates marker symbols keep only the referenced section family alive. Risks/study notes: section names that are valid C identifiers get special synthetic symbols.

## `sources/mold/test/gc-sections.sh`
Purpose: basic `-gc-sections` regression for functions and data emitted into individual sections. Important symbols/config: live/dead vars and funcs, with `main` using only live ones; symbol table before/after GC is compared. Dependencies/integration: standard section-GC behavior test. Risks/study notes: `live_var2 = two()` adds an initialized-data dependency worth noting.

## `sources/mold/test/gdb-index-compress-output.sh`
Purpose: validates `--gdb-index` together with compressed debug sections across shared library and executable outputs. Important symbols/config: builds `b.so` with `--compress-debug-sections=zlib-gabi`, exe with `zlib`; GDB backtrace must recover `hello`, `greet`, `main`. Dependencies/integration: requires native-ish run, `gdb`, and debug info tooling. Risks/study notes: exercises debug index generation, compression formats, and actual debugger consumption.

## `sources/mold/test/gdb-index-deterministic.sh`
Purpose: regression for deterministic `.gdb_index` output under parallel generation. Important symbols/config: 24 translation units stress per-name CU list merging; five shared-library builds must `cmp` identical. Dependencies/integration: focuses on concurrency determinism rather than runtime behavior. Risks/study notes: comments explicitly identify parallel writer scheduling as prior risk.

## `sources/mold/test/gdb-index-dwarf2.sh`
Purpose: checks `.gdb_index` generation/consumption for DWARF v2. Important symbols/config: `greet -> hello -> hello2 -> trap`; both DSO and exe must contain `.gdb_index`, runtime prints hello, GDB backtrace must show all frames. Dependencies/integration: debugger-facing regression for older DWARF. Risks/study notes: same pattern repeats for DWARF3/4 with version-specific coverage.

## `sources/mold/test/gdb-index-dwarf3.sh`
Purpose: same as the DWARF2 test for DWARF v3. Important symbols/config: identical call chain and GDB frame expectations, but compiled with `-gdwarf-3`. Dependencies/integration: ensures version-specific DIE/pubname parsing still feeds `.gdb_index` correctly. Risks/study notes: useful for locating regressions to specific DWARF readers.

## `sources/mold/test/gdb-index-dwarf4.sh`
Purpose: same `.gdb_index` regression for DWARF v4. Important symbols/config: uses `-gdwarf-4` and compressed main object (`-gz`) before final link. Dependencies/integration: validates current mainstream DWARF path. Risks/study notes: likely the most representative everyday configuration of the v2/v3/v4 trio.

## `sources/mold/test/gdb-index-dwarf5.sh`
Purpose: more complex `.gdb_index` coverage for DWARF v5, mixed DWARF4/5 inputs, and symbol/type entries. Important symbols/config: chain `fn1`..`fn8`, `trap`, shared object `e.so`; `readelf --debug-dump=gdb_index` must list `fn1` and `char`, and GDB backtrace must traverse all functions. Dependencies/integration: combines version mixing, index contents, runtime, and debugger validation. Risks/study notes: strong end-to-end test for modern debug index generation.

## `sources/mold/test/gdb-index-dwarf64.sh`
Purpose: checks `.gdb_index` support with DWARF64 sections. Important symbols/config: builds both non-indexed `e.so` and indexed `f.so`; probes GDB compatibility, then validates indexed exe runtime and backtrace. Dependencies/integration: handles older GDB false negatives explicitly. Risks/study notes: comments document real compatibility landmines in consumers, not just producer behavior.

## `sources/mold/test/gdb-index-empty.sh`
Purpose: ensures `-gdb-index` does not emit an empty `.gdb_index` for objects lacking useful debug info. Important symbols/config: trivial `_start` object, direct mold link, `.gdb_index` must be absent. Dependencies/integration: negative case for index generation. Risks/study notes: avoids useless or malformed empty sections.

## `sources/mold/test/gdb-index-rnglistx.sh`
Purpose: regression for DWARF5 `DW_FORM_rnglistx` handling when building `.gdb_index`. Important symbols/config: C++ exception code compiled by Clang with `-gdwarf-5 -ggnu-pubnames`; address table extracted from `.gdb_index` must sort monotonically. Dependencies/integration: native-arch/clang-only targeted bug repro. Risks/study notes: comments clearly explain the child-DIE range leakage bug this prevents.

## `sources/mold/test/gdb-index-split-dwarf.sh`
Purpose: checks `.gdb_index` generation when some inputs use split DWARF. Important symbols/config: mixed `-gsplit-dwarf` and regular objects, shared object and executable both linked with `--gdb-index`, runtime must still succeed. Dependencies/integration: validates indexing with external `.dwo`-style metadata arrangement. Risks/study notes: lighter than other GDB tests because it skips actual debugger backtrace.

## `sources/mold/test/glibc-2.22-bug.sh`
Purpose: verifies `.rela.dyn` and `.rela.plt` remain contiguous to avoid an old glibc loader crash. Important symbols/config: simple shared object; `readelf -W --sections` must show `.rela?.plt` immediately after `.rela?.dyn`. Dependencies/integration: layout regression tied to historical loader behavior. Risks/study notes: comments document the exact glibc-era compatibility reason.

## `sources/mold/test/global-offset-table.sh`
Purpose: tests `_GLOBAL_OFFSET_TABLE_` symbol value via `-defsym`. Important symbols/config: executable prints address of `foo` aliased to `_GLOBAL_OFFSET_TABLE_`; section lookup differs on x86 (`.got.plt`) vs others (`.got`). Dependencies/integration: ABI-specific GOT semantics regression. Risks/study notes: script explicitly documents differing architectural meaning of GOT symbol.

## `sources/mold/test/gnu-hash.sh`
Purpose: minimal smoke test for `-hash-style=gnu` shared library linking. Important symbols/config: shared object built from `foo`/`bar`/static `baz`; no explicit post-checks beyond successful link. Dependencies/integration: probably guards linker crash/acceptance path. Risks/study notes: weak assertion compared with `hash-style.sh`.

## `sources/mold/test/gnu-property.sh`
Purpose: checks `.note.gnu.property` leads to a `GNU_PROPERTY` program header. Important symbols/config: non-PIE executable; if section absent on this toolchain the test skips, otherwise segment must exist. Dependencies/integration: ELF note-to-segment propagation. Risks/study notes: toolchain-dependent because compilers may omit the note entirely.

## `sources/mold/test/gnu-retain.sh`
Purpose: validates `__attribute__((retain))` sections survive `-gc-sections`. Important symbols/config: retained `foo`, ordinary `bar`, `main`; object is first inspected for `AXR` section flags to confirm compiler support. Dependencies/integration: tests SHF_GNU_RETAIN honoring. Risks/study notes: guarded for older GCCs and PPC64 oddities.

## `sources/mold/test/gnu-unique.sh`
Purpose: exercises linking objects built with and without GNU unique symbol semantics for inline variables. Important symbols/config: one object compiled `-fno-gnu-unique`, one `-fgnu-unique`, both define inline `foo`; runtime prints `foo=5`. Dependencies/integration: C++17 inline variable and symbol-binding compatibility regression. Risks/study notes: useful for mixed-toolchain/library scenarios.

## `sources/mold/test/gnu-warning.sh`
Purpose: ensures `.gnu.warning.*` input sections are not copied into output while normal code still works. Important symbols/config: warning strings for `foo`/`bar`, `main` prints “Hello world”. Dependencies/integration: section filtering behavior. Risks/study notes: no symbol actually references the warnings; this is about avoiding spurious output sections.

## `sources/mold/test/hash-style-sysv.sh`
Purpose: tests `--hash-style=sysv` for both a shared library and a consumer executable. Important symbols/config: `hello()` in DSO, exe calls it and runs successfully. Dependencies/integration: runtime smoke test for legacy SysV hash tables. Risks/study notes: complements GNU/both/none coverage elsewhere.

## `sources/mold/test/hash-style.sh`
Purpose: checks default and override behavior for hash sections under direct mold invocation. Important symbols/config: default shared object should contain both `.hash` and `.gnu.hash`; `--hash-style=both --hash-style=none` should remove both. Dependencies/integration: option precedence/layout test. Risks/study notes: comment notes MIPS incompatibility with `.gnu.hash`, but file itself doesn’t skip.

## `sources/mold/test/hello-dynamic.sh`
Purpose: basic dynamic non-PIE hello-world link/run smoke test. Important symbols/config: `-fno-PIE` object linked `-no-pie`; runtime output must match. Dependencies/integration: simplest end-to-end dynamic path. Risks/study notes: good baseline sanity check for the whole test harness.

## `sources/mold/test/hello-static.sh`
Purpose: basic static hello-world regression. Important symbols/config: guarded by `test_cflags -static`, then links/runs static executable. Dependencies/integration: baseline for static runtime/startup correctness. Risks/study notes: useful as a fast signal for static-link breakage.

## `sources/mold/test/help.sh`
Purpose: smoke test for `./mold --help`. Important symbols/config: output must contain `Usage`. Dependencies/integration: CLI plumbing only. Risks/study notes: minimal but useful to catch startup/argument-parser regressions.

## `sources/mold/test/hidden-archive.sh`
Purpose: checks a hidden undefined reference in an executable can bind to an archive member rather than a DSO definition. Important symbols/config: hidden `foo` declaration in `d.o`, shared `c.so` also defines `foo`, archive `b.a` defines `foo`; executable runs successfully. Dependencies/integration: resolution respects hidden visibility’s non-interposable semantics. Risks/study notes: ordering matters because the hidden ref should not resolve via the DSO.

## `sources/mold/test/hidden-undef.sh`
Purpose: verifies hidden undefined references are rejected when only a DSO definition exists. Important symbols/config: executable object declares hidden `foo`; linking against `a.so` alone must fail with `undefined symbol: foo`. Dependencies/integration: visibility-aware undefined resolution. Risks/study notes: counterpart to `hidden-archive.sh`.

## `sources/mold/test/hidden-weak-undef.sh`
Purpose: ensures hidden weak undefined symbols are not exported in a DSO dynsym. Important symbols/config: `foo` is weak+hidden undefined, `bar` calls it; dynsym should contain only `bar`. Dependencies/integration: tests import/export filtering for weak hidden refs. Risks/study notes: hidden undefineds can still exist internally without becoming ABI.

## `sources/mold/test/icf-gcc-except-table.sh`
Purpose: regression that safe ICF can fold duplicate `.gcc_except_table` sections emitted by GCC templates. Important symbols/config: template `X<T>::raise()` instantiated twice; link with `-icf=safe --print-icf-sections` should report removal of `.gcc_except_table` from `a.o`. Dependencies/integration: C++ EH metadata + safe ICF interaction. Risks/study notes: targets with EH/branch peculiarities are skipped.

## `sources/mold/test/icf-safe.sh`
Purpose: tests `-icf=safe` refuses to merge address-taken identical functions but can merge when addresses are unused. Important symbols/config: identical `foo1/2/3`; first executable compares addresses and expects `0 0`, second just calls them and must run. Dependencies/integration: distinguishes safe semantic equivalence from byte identity. Risks/study notes: includes an s390x compiler quirk guard for relocation kinds.

## `sources/mold/test/icf-small.sh`
Purpose: tiny smoke test for `-icf=all` on a trivial `_start`. Important symbols/config: one function-section object, direct mold link. Dependencies/integration: mostly crash/acceptance coverage. Risks/study notes: no explicit assertion beyond successful link.

## `sources/mold/test/icf.sh`
Purpose: tests aggressive `-icf=all` merges truly identical functions even when pointer equality is observed, but not different bodies. Important symbols/config: `foo1` and `foo2` identical, `foo3` semantically different; runtime expects `1 0`. Dependencies/integration: functional runtime check of all-ICF behavior. Risks/study notes: skipped on PPC64 where function pointers target descriptors.

## `sources/mold/test/ifunc-address-equality-exported.sh`
Purpose: checks function-address equality for an exported IFUNC referenced through a shared library helper. Important symbols/config: exe defines IFUNC `foo` resolved to `real_foo`, DSO provides `get_foo`; runtime expects printed pointers identical and output `foo`. Dependencies/integration: IFUNC + export + inter-DSO function-pointer canonicalization. Risks/study notes: Clang is skipped due to a known miscompile.

## `sources/mold/test/ifunc-address-equality.sh`
Purpose: similar address-equality regression for local and imported IFUNC references without a DSO export boundary. Important symbols/config: IFUNCs `foo` and `bar`, helper functions `get_foo/get_bar`; runtime checks each pair of pointers match and there is no `TEXTREL`. Dependencies/integration: tests canonical IFUNC call/address handling in executable links. Risks/study notes: `TEXTREL` absence is a key correctness signal.

## `sources/mold/test/ifunc-alias.sh`
Purpose: verifies an IFUNC symbol used as data (`bar2 = bar`) resolves to the same runtime address as direct function reference. Important symbols/config: `bar` is IFUNC resolving to `foo`; PIE and non-PIE executables both print equal pointers. Dependencies/integration: covers IFUNC alias materialization into data relocations. Risks/study notes: data-vs-call resolution consistency is the focus.

## `sources/mold/test/ifunc-dlopen.sh`
Purpose: checks `dlsym` of an IFUNC in the main process matches direct call behavior. Important symbols/config: executable does `dlopen(NULL)` and `dlsym("foo")`, DSO defines IFUNC `foo`; runtime must print `foo foo` and equal-ish addresses. Dependencies/integration: IFUNC with dynamic loader symbol lookup. Risks/study notes: validates loader+linker contract, not just static relocations.

## `sources/mold/test/ifunc-dso.sh`
Purpose: verifies shared objects can export IFUNC symbols correctly. Important symbols/config: `c.so` contains IFUNC `foobar`, dynsym type must read `IFUNC`/OS-specific equivalent, executable calling it prints “Hello world”. Dependencies/integration: shared-library IFUNC ABI regression. Risks/study notes: symbol-type display varies by toolchain/readelf version.

## `sources/mold/test/ifunc-dynamic.sh`
Purpose: tests local static IFUNC resolution in dynamically linked executables under lazy and eager binding. Important symbols/config: static IFUNC `foobar` resolves to `real_foobar`; both `-z lazy` and `-z now` executables run. Dependencies/integration: local IFUNC relocation/binding timing coverage. Risks/study notes: guards against mode-specific resolver breakage.

## `sources/mold/test/ifunc-export.sh`
Purpose: checks a shared library exports a global IFUNC correctly in dynsym. Important symbols/config: `foobar` defined as IFUNC, `readelf --dyn-syms` must show global default IFUNC. Dependencies/integration: metadata-only counterpart to runtime IFUNC tests. Risks/study notes: no consumer link here; pure export-type regression.

## `sources/mold/test/ifunc-funcptr.sh`
Purpose: validates function-pointer use of an IFUNC-returned function across PIE and non-PIE. Important symbols/config: `foo` IFUNC returns `real_foo` that returns `3`; helper `get_foo()` returns pointer, main calls through it. Dependencies/integration: checks IFUNC-to-function-pointer plumbing in both relocation models. Risks/study notes: complements address-equality tests with actual indirect call correctness.

## `sources/mold/test/ifunc-noplt.sh`
Purpose: tests IFUNC calls from `-fno-plt` code. Important symbols/config: IFUNC `foo` resolves to `hello`; PIE and non-PIE executables must print “Hello world”. Dependencies/integration: covers no-PLT call sequences with IFUNC relocations. Risks/study notes: this path often differs materially from standard PLT calls.

## `sources/mold/test/ifunc-static-pie.sh`
Purpose: checks IFUNC support in `-static-pie`. Important symbols/config: IFUNC `foo` resolves to `hello`, executable linked static PIE and run. Dependencies/integration: tough combination of static relocation processing and PIE semantics. Risks/study notes: guarded by both `-static-pie` and IFUNC support probes.

## `sources/mold/test/ifunc-static.sh`
Purpose: checks IFUNC support in fully static executables. Important symbols/config: same `foo -> hello` pattern as static PIE, but `-static`. Dependencies/integration: end-to-end static loader/startup relocation regression. Risks/study notes: static IFUNC support is often platform-sensitive.

## `sources/mold/test/image-base.sh`
Purpose: validates `--image-base` for normal and very high addresses. Important symbols/config: hello-world non-PIE linked at `0x8000000`; section `.interp` address is checked, and on x86-64/aarch64 a `_start` executable is linked at `0xffffffff80000000`. Dependencies/integration: tests virtual-address layout control. Risks/study notes: checks use section addresses as a proxy for global image placement.

## `sources/mold/test/init-array-priorities.sh`
Purpose: verifies GNU constructor/destructor priorities map to runtime order. Important symbols/config: constructors at priorities `1000`, `10000`, and default; destructors likewise; runtime must print `21348756`. Dependencies/integration: skipped on musl because it lacks GNU priority semantics. Risks/study notes: concise study case for init/fini priority ordering.

## `sources/mold/test/init-in-dso.sh`
Purpose: ensures `-init,foo` on an executable is ignored when `foo` comes from a DSO input. Important symbols/config: shared `a.so` defines `foo`, exe linked with `-init,foo`; dynamic section must not show `(INIT)`. Dependencies/integration: resolution scope for init symbol must be local-to-output, not imported. Risks/study notes: negative case for overly permissive init lookup.

## `sources/mold/test/init.sh`
Purpose: checks `-init` emits DT_INIT only when the named symbol exists in the output. Important symbols/config: object defines `foo`; first exe with `-init,foo` has `(INIT)`, second with nonexistent symbol does not. Dependencies/integration: init-tag creation logic. Risks/study notes: silent ignore on missing symbol is part of observed behavior.

## `sources/mold/test/initfirst.sh`
Purpose: verifies `-z initfirst` sets the `INITFIRST` dynamic flag on a DSO. Important symbols/config: shared `b.so`, `readelf --dynamic` must show `Flags:.*INITFIRST`. Dependencies/integration: metadata-only test. Risks/study notes: no runtime ordering exercised.

## `sources/mold/test/interpose.sh`
Purpose: verifies `-z interpose` sets the `INTERPOSE` dynamic flag on a DSO. Important symbols/config: shared `b.so` from simple `foo`. Dependencies/integration: DT_FLAGS/DT_FLAGS_1-style metadata coverage. Risks/study notes: runtime interposition semantics are not tested here.

## `sources/mold/test/invalid-version-script.sh`
Purpose: checks invalid version-script patterns are diagnosed. Important symbols/config: malformed script `foo[12;` must trigger `invalid version pattern`. Dependencies/integration: version-script parser error reporting. Risks/study notes: important distinction from syntax errors like unclosed comments tested elsewhere.

## `sources/mold/test/issue646.sh`
Purpose: regression for C++ exception handling with derived exception types and iostream output. Important symbols/config: class `Foo : std::runtime_error`, `do_throw()`, `catch (const Foo&)`, expected `error: exception`. Dependencies/integration: real-world bug repro flavor rather than minimal EH smoke. Risks/study notes: useful because RTTI/typeinfo and EH tables all participate.

## `sources/mold/test/large-alignment-dso.sh`
Purpose: checks DSOs can handle extremely aligned function sections. Important symbols/config: `hello` and `world` functions aligned to `32768` in custom sections, `greet()` calls both; consumer executable must run. Dependencies/integration: large section alignment across shared-library layout. Risks/study notes: skips i686, likely due to address-space/layout constraints.

## `sources/mold/test/large-alignment.sh`
Purpose: same large-alignment runtime regression for an executable. Important symbols/config: aligned `.hello`/`.world` function sections, runtime prints “Hello world”. Dependencies/integration: ensures oversized alignment does not make executable unrunnable. Risks/study notes: comments note kernel may ignore exact alignment, so runtime success is the main criterion.

## `sources/mold/test/large-max-page-size-strip.sh`
Purpose: checks outputs using a large max page size remain strip-able and runnable. Important symbols/config: PIE linked with `-zmax-page-size=0x200000`, then stripped. Dependencies/integration: combines layout flag with post-link binary-tooling compatibility. Risks/study notes: ARM32 strip is skipped due to tool crashes.

## `sources/mold/test/large-max-page-size.sh`
Purpose: basic runtime smoke test for `-zmax-page-size=0x200000` on a PIE. Important symbols/config: hello-world executable runs. Dependencies/integration: baseline for huge page alignment layout. Risks/study notes: no readelf assertion here; complements stricter `z-max-page-size.sh`.

## `sources/mold/test/large-text.sh`
Purpose: checks very large `.text` sections do not break linking/execution. Important symbols/config: assembler `foo` with `.space 20*1024*1024`; separate C `main` prints hello. Dependencies/integration: large-address/layout robustness. Risks/study notes: good stress test for offset/relocation calculations.

## `sources/mold/test/library.sh`
Purpose: tests `--library` option spelling with space and `=` forms. Important symbols/config: shared `libfoobar.so`, executable linked via `-Wl,--library,foobar` and `--library=foobar`, with rpath. Dependencies/integration: alternative driver interface for `-l`. Risks/study notes: purely argument-parsing/lookup behavior.

## `sources/mold/test/link-order.sh`
Purpose: checks `--as-needed` respects input order between shared and static libraries. Important symbols/config: both `libfoo.so` and `libfoo.a` exist; when `.so` appears before `.a`, exe keeps DT_NEEDED, reversed order resolves from archive and omits DT_NEEDED. Dependencies/integration: classic link-order semantics regression. Risks/study notes: useful study file for symbol resolution ordering.

## `sources/mold/test/linker-script-defsym.sh`
Purpose: tests simple linker-script symbol assignment (`bar = foo;`) in a shared object. Important symbols/config: `foo()` returns `42`, script aliases `bar`, consumer calls `bar()`. Dependencies/integration: linker script as input file, not only via `-T`. Risks/study notes: confirms script-defined aliases are callable function symbols.

## `sources/mold/test/linker-script-error.sh`
Purpose: checks linker-script parser reports unclosed comments cleanly. Important symbols/config: broken script `VERSION { ver_x /*`; error must mention `unclosed comment`. Dependencies/integration: parser diagnostics regression. Risks/study notes: separate from version-script semantic errors.

## `sources/mold/test/linker-script-group-as-needed.sh`
Purpose: validates `GROUP(AS_NEEDED(...))` linker scripts used as archives/libraries. Important symbols/config: script archive `libscript.a` wraps `libB.so`; exe linked via `-lscript` and `-l:libscript.a` must run without pulling unnecessary deps. Dependencies/integration: script parsing plus archive-name lookup. Risks/study notes: odd stray `$AR` line appears inert in provided snippet.

## `sources/mold/test/linker-script-relocatable.sh`
Purpose: checks linker scripts work as inputs to relocatable links. Important symbols/config: script `INPUT(a.o b.o)` fed to `./mold --relocatable`; resulting object links and runs. Dependencies/integration: combines script expansion with `-r`. Risks/study notes: TSAN build skipped due to unrelated cleanliness issue.

## `sources/mold/test/linker-script.sh`
Purpose: basic `GROUP(...)` linker script acceptance in three forms: positional input, `-T`, and `--script`. Important symbols/config: script wraps one object with `main`; all linked executables run. Dependencies/integration: baseline linker-script entry points. Risks/study notes: shows mold treats simple group scripts both as input and as controlling script.

## `sources/mold/test/linker-script2.sh`
Purpose: checks `INPUT(-lfoo)` inside a script respects `-L` search paths. Important symbols/config: archive `libfoo.a` in nested directory, script references `-lfoo`, final executable links. Dependencies/integration: library search from within script contents. Risks/study notes: helps distinguish script-relative vs search-path resolution.

## `sources/mold/test/linker-script3.sh`
Purpose: verifies plain `INPUT(a.o)` in a script can resolve through command-line `-L` paths. Important symbols/config: `a.o` lives under `$t/foo`, script is elsewhere, final executable links with `-L$t/foo`. Dependencies/integration: object lookup from script text. Risks/study notes: path resolution semantics matter.

## `sources/mold/test/linker-script4.sh`
Purpose: checks a `VERSION { ... }` linker script provided as an input file creates expected version definitions. Important symbols/config: script names `ver_x`; shared object version info must show index 2 with name `ver_x`. Dependencies/integration: script-as-input versioning path. Risks/study notes: minimal symbol content; version-node creation is the target.

## `sources/mold/test/linker-script5.sh`
Purpose: tests that scripts can resolve relative `INPUT(a.o)` against the script’s own directory. Important symbols/config: `b.script` and `a.o` both live under `$t/foo`; executable links without extra `-L`. Dependencies/integration: script-relative path handling. Risks/study notes: this differs intentionally from `linker-script3.sh`.

## `sources/mold/test/linker-script6.sh`
Purpose: same as the previous test but with leading blank lines in the script. Important symbols/config: `b.script` begins with whitespace then `INPUT(a.o)`. Dependencies/integration: parser robustness plus script-relative lookup. Risks/study notes: whitespace handling regression.

## `sources/mold/test/lto-archive.sh`
Purpose: checks archive member extraction still works for GCC LTO objects and unused members remain excluded. Important symbols/config: archive contains `hello` and `howdy`; main calls only `hello`, runtime prints hello, `nm` must not show `howdy`. Dependencies/integration: archive semantics through LTO plugin. Risks/study notes: gated to default `cc` plus `-flto` support.

## `sources/mold/test/lto-archive2.sh`
Purpose: smoke test that an archive containing a `-flto=auto` object doesn’t break a link that does not need it. Important symbols/config: archive with empty LTO object, trivial `main`, final link succeeds. Dependencies/integration: archive scanning/unclaimed LTO object handling. Risks/study notes: weak assertion but useful crash regression.

## `sources/mold/test/lto-archive3.sh`
Purpose: checks duplicate symbol handling across multiple archives containing the same LTO object does not spuriously fail when only one copy is needed. Important symbols/config: two archives each hold same `foo` LTO object, main calls `foo`. Dependencies/integration: archive extraction and LTO resolution interplay. Risks/study notes: success implies proper one-definition extraction behavior.

## `sources/mold/test/lto-archive4.sh`
Purpose: regression for spurious duplicate-symbol errors when pre-LTO archive extraction becomes unnecessary after LTO codegen emits the symbol itself. Important symbols/config: `asm_sym` defined via inline asm in LTO object, separate archive member also defines it; final link must succeed. Dependencies/integration: symbol claiming/re-resolution around LTO backend. Risks/study notes: comments explain the real ARM/libgcc-style scenario.

## `sources/mold/test/lto-comdat.sh`
Purpose: checks LLVM LTO handles duplicated COMDAT globals correctly. Important symbols/config: handcrafted LLVM IR defines COMDAT global `@foo` in two bitcode files; consumer prints `42`. Dependencies/integration: clang/LLVM-only path, bitcode-level COMDAT merging. Risks/study notes: useful for ABI/tooling because COMDAT dedup is core to template/inline semantics.

## `sources/mold/test/lto-dso.sh`
Purpose: verifies LTO can produce shared-library exports. Important symbols/config: `foo` compiled with `-flto -fPIC`; `nm -D` must show `T foo` or `D foo` on PPC64V1. Dependencies/integration: shared-library LTO pipeline. Risks/study notes: PPC64 function descriptors require special expectation.

## `sources/mold/test/lto-gcc.sh`
Purpose: broad GCC LTO coverage including normal, FAT objects, and `-fno-use-linker-plugin`. Important symbols/config: `exe1` runs hello, verbose link of FAT object must show `-fwpa`, and fallback mode `exe3` also runs. Dependencies/integration: tests plugin discovery and driver option forwarding. Risks/study notes: helpful for understanding slim vs fat GCC LTO object handling.

## `sources/mold/test/lto-llvm.sh`
Purpose: minimal Clang/LLVM LTO smoke test. Important symbols/config: one bitcode object containing `main`, final executable runs directly. Dependencies/integration: LLVM plugin integration baseline. Risks/study notes: host-arch restricted.

## `sources/mold/test/lto-llvm2.sh`
Purpose: checks LLVM LTO option forwarding via both `-mllvm` and `-plugin-opt`, including unknown-option diagnostics. Important symbols/config: `exe1/2` should link, `exe3/4` must fail with “Unknown command line argument”. Dependencies/integration: driver-to-plugin argument plumbing. Risks/study notes: important for advanced optimization/debug users.

## `sources/mold/test/lto-mixed-gcc-fat.sh`
Purpose: regression for mixed LLVM IR and GCC FAT LTO object links. Important symbols/config: Clang-built `main.o`, GCC FAT `foo.o`; final executable runs. Dependencies/integration: GCC FAT objects should degrade to regular ELF when LLVM plugin is active. Risks/study notes: comments state the precise intended fallback behavior.

## `sources/mold/test/lto-mixed-gcc-slim-archive.sh`
Purpose: regression that unreferenced GCC slim LTO archive members do not abort a Clang LTO link. Important symbols/config: Clang `main` doesn’t use archive `foo`, final executable runs. Dependencies/integration: archive scanning must ignore incompatible unclaimed LTO members. Risks/study notes: subtle mixed-plugin robustness case.

## `sources/mold/test/lto-no-plugin.sh`
Purpose: verifies direct mold invocation without an LTO plugin reports inability to handle bitcode cleanly. Important symbols/config: one normal object and one Clang LTO object; error must mention `unable to handle this LTO object file`. Dependencies/integration: explicit negative case for plugin-less usage. Risks/study notes: good diagnostic contract.

## `sources/mold/test/lto-nostdlib.sh`
Purpose: checks `-flto -nostdlib` still produces a valid `_start` executable. Important symbols/config: LTO object defines `_start`, final symbol table must show it. Dependencies/integration: LTO without CRT/libc. Risks/study notes: useful for freestanding consumers.

## `sources/mold/test/lto-unclaimed.sh`
Purpose: ensures fake/unclaimed bitcode inside an archive does not trigger “not claimed by plugin” failure. Important symbols/config: archive contains `BC\xc0\xde` fake LLVM bitcode; link with real `main` under `-flto` should succeed. Dependencies/integration: robustness against nonparticipating archive members. Risks/study notes: explicitly targets noisy plugin diagnostics.

## `sources/mold/test/lto-version-script.sh`
Purpose: tests version scripts still control exports for LTO-built shared libraries. Important symbols/config: LTO object defines `foo` and `bar`, script exports only `foo`; `nm -D` must reflect that. Dependencies/integration: combines symbol internalization with version-script export policy. Risks/study notes: architecture-specific symbol-type handling on PPC64 again.

## `sources/mold/test/main-in-dso.sh`
Purpose: checks a DSO defining `main` can satisfy the executable entry expectation. Important symbols/config: shared `b.so` contains `main`, executable object is empty; both PIE and non-PIE consumers run and print hello. Dependencies/integration: unusual but valid symbol resolution path. Risks/study notes: skipped on PPC64 due to descriptor semantics.

## `sources/mold/test/many-input-sections.sh`
Purpose: stress test linker scalability with 100,000 input sections. Important symbols/config: assembler-generated `.data.N` sections plus small C `main`; executable must run. Dependencies/integration: section-table and memory-management stress. Risks/study notes: good canary for quadratic behavior.

## `sources/mold/test/many-input-sections2.sh`
Purpose: stress test relocatable linking with 100,000 named sections and symbols. Important symbols/config: source also defines absolute `foo = 0x1000`; resulting relocatable object must retain `.data.100000`, symbol `x100000`, `ABS foo`, and not misclassify `x68966` as ABS. Dependencies/integration: relocatable section/symbol indexing stress. Risks/study notes: catches off-by-one/index-classification bugs.

## `sources/mold/test/many-output-sections.sh`
Purpose: verifies mold tolerates very large numbers of output sections in a shared object. Important symbols/config: 100,000 `.fooN` sections with globals, plus one consumer referring to `foo100000`; link must not emit `too many output sections`. Dependencies/integration: output-section allocator scalability. Risks/study notes: negative assertion targets an internal limit.

## `sources/mold/test/mcmodel-large.sh`
Purpose: checks `-mcmodel=large` static non-PIE executables link and run. Important symbols/config: hello-world object compiled `-static -mcmodel=large`. Dependencies/integration: large code model layout/relocation support. Risks/study notes: gated by compiler support.

## `sources/mold/test/mergeable-strings.sh`
Purpose: tests linker string merging across translation units for several string encodings, but only if the system default linker already supports it. Important symbols/config: compares pointer equality for narrow, wide, UTF-16, UTF-32 strings across two objects. Dependencies/integration: runtime pointer-identity check; second stage uses mold only if control linker succeeds. Risks/study notes: intentionally conditional because merging is treated as optional feature.

## `sources/mold/test/missing-but-ok.sh`
Purpose: ensures unused undefined globals in object files do not block direct mold link when never referenced. Important symbols/config: assembler exports `_start` and declares global `foo` label name only; link succeeds. Dependencies/integration: negative-space test around undefined diagnostics. Risks/study notes: simple but clarifies that mere global names aren’t unresolved references.

## `sources/mold/test/missing-error.sh`
Purpose: basic undefined-symbol diagnostic test. Important symbols/config: `main` calls undefined `foo`; error log must contain `undefined symbol: foo` and an origin line `>>> ...a.o`. Dependencies/integration: user-facing error formatting. Risks/study notes: origin tracing is as important as the primary message.

## `sources/mold/test/mold-wrapper.sh`
Purpose: tests `mold-wrapper.so` LD_PRELOAD interception of various `exec*` calls targeting `/usr/bin/ld`. Important symbols/config: helper shell script echoes argv/env; C test program invokes `execl`, `execlp`, `execle`, `execv`, `execvp`, `execvpe`; environment variable `MOLD_PATH` selects replacement. Dependencies/integration: wrapper library integration and process-spawning hooks. Risks/study notes: skips ASAN/TSAN-related environments because LD_PRELOAD interception conflicts with them.

## `sources/mold/test/mold-wrapper2.sh`
Purpose: checks `./mold -run` arranges `LD_PRELOAD` to include `mold-wrapper.so`. Important symbols/config: `bash -c 'echo $LD_PRELOAD'` output must mention wrapper. Dependencies/integration: command-runner path for wrapper deployment. Risks/study notes: minimal metadata smoke test compared with full `mold-wrapper.sh`.

## `sources/mold/test/nmagic.sh`
Purpose: verifies `-nmagic` changes layout enough to reduce `_end` compared with default. Important symbols/config: freestanding `_start` executable with and without `-nmagic`; compares `end` symbol numeric values. Dependencies/integration: layout/segment-packing semantics. Risks/study notes: indirect check rather than program-header inspection.

## `sources/mold/test/no-allow-shlib-undefined-circular.sh`
Purpose: checks `--no-allow-shlib-undefined` diagnoses unresolved circular shared-library dependencies. Important symbols/config: `libfoo.so` ends up needing `baz` from nowhere after a circular `foo`/`bar` setup; final link must report `libfoo.so: ... undefined symbol: baz`. Dependencies/integration: DSO undefined-reference validation across dependency graph. Risks/study notes: skipped on FreeBSD.

## `sources/mold/test/no-allow-shlib-undefined-hidden.sh`
Purpose: ensures hidden symbols in static objects do not count as satisfying DSO undefined references under `--no-allow-shlib-undefined`. Important symbols/config: hidden `foo` in `a.o`, `libbar.so` calls `foo`; final executable link must fail with `undefined symbol: foo`. Dependencies/integration: visibility-aware shared-lib undefined checking. Risks/study notes: comments clearly explain the runtime rationale.

## `sources/mold/test/no-allow-shlib-undefined-lto.sh`
Purpose: regression that LTO internalization does not cause false `--no-allow-shlib-undefined` failures when another DSO really provides the symbol. Important symbols/config: hidden `foo` in LTO object, `libbar.so` calls `foo`, `libfoo.so` defines it; link should succeed. Dependencies/integration: import/export recomputation after LTO. Risks/study notes: comments document the prevailing-def/internalization sequence being guarded.

## `sources/mold/test/no-allow-shlib-undefined-symver.sh`
Purpose: checks versioned DSO undefined references are validated against matching non-default symbol versions. Important symbols/config: `libfoo.so` defines `foo@VER_1.0`, `libbar.so` references that via `.symver`, final link with both DSOs must succeed under `--no-allow-shlib-undefined`. Dependencies/integration: versioned symbol resolution in DSO validation. Risks/study notes: useful for understanding how versym/verneed participate in undefined checks.

## `sources/mold/test/no-allow-shlib-undefined.sh`
Purpose: baseline `--no-allow-shlib-undefined` behavior. Important symbols/config: with both `libfoo` and `libbar`, link succeeds; with only `libbar`, link fails on undefined `foo`. Dependencies/integration: direct policy regression. Risks/study notes: simplest form of the more complex variants.

## `sources/mold/test/no-allow-shlib-undefined2.sh`
Purpose: checks `--no-allow-shlib-undefined` responds to actual provider contents, not stale link metadata. Important symbols/config: after building working setup, `libfoo.so` is replaced by an empty DSO; linking against `-lfoo -lbar` must fail. Dependencies/integration: validation must inspect current DSO definitions. Risks/study notes: catches bugs where DT_NEEDED alone is treated as sufficient.

## `sources/mold/test/no-allow-shlib-undefined3.sh`
Purpose: tests `--no-allow-shlib-undefined` in a transitive DSO graph and with/without explicit provider presence on the link line. Important symbols/config: `libbaz -> libbar -> libfoo`; after replacing `libfoo` with empty DSO, linking only `-lbar -lbaz` succeeds but adding `-lfoo` should expose undefined `foo`. Dependencies/integration: explicit vs transitive dependency validation distinction. Risks/study notes: nuanced policy test.

## `sources/mold/test/no-allow-shlib-undefined4.sh`
Purpose: smoke test for mixed DSO graph where one shared library has unresolved refs satisfied by another, but the final executable itself links successfully without special flags. Important symbols/config: `libbar` needs `f1` from `libfoo`, `libbaz` also calls `f1`; executable calls `f2` and `f3`. Dependencies/integration: broader shared-link scenario baseline. Risks/study notes: no explicit assertions beyond successful link/run absence.

## `sources/mold/test/no-eh-frame-header.sh`
Purpose: checks `--no-eh-frame-hdr` suppresses `.eh_frame_hdr`. Important symbols/config: executable linked with `--thread-count=1 -O0`; `readelf -WS` must not show the header and program runs. Dependencies/integration: unwind header generation toggle. Risks/study notes: single-threaded link may improve determinism for this metadata check.

## `sources/mold/test/no-object-file.sh`
Purpose: verifies mold does not crash when final output contains no extracted object members. Important symbols/config: archive with only unused `foo`; direct `./mold -o exe a.a` should succeed. Dependencies/integration: extreme edge case for empty outputs. Risks/study notes: resulting executable is intentionally meaningless.

## `sources/mold/test/no-quick-exit.sh`
Purpose: smoke test for `-no-quick-exit` option acceptance. Important symbols/config: ordinary hello-world executable linked with flag, runtime must succeed. Dependencies/integration: likely CLI compatibility coverage. Risks/study notes: no metadata assertion, so this mostly guards parsing/regression.

## `sources/mold/test/no-undefined-version.sh`
Purpose: checks version scripts assigning versions to nonexistent symbols emit diagnostics. Important symbols/config: script wants `foo` under `ver_x`, object has only `main`; linker output must mention symbol not found. Dependencies/integration: version-script validation/error formatting. Risks/study notes: opposite of `--undefined-version` behavior covered elsewhere.

## `sources/mold/test/no-warnings.sh`
Purpose: tests warning suppression precedence relative to `-warn-common` and `-fatal-warnings`. Important symbols/config: duplicate common `foo`; `-w` and `--no-warnings` suppress warning text, and `-w` also cancels fatal warnings. Dependencies/integration: warning-policy compatibility with lld/GNU ld expectations. Risks/study notes: explicitly notes lld parity.

## `sources/mold/test/nocopyreloc.sh`
Purpose: checks normal copy relocations work, and `-z nocopyreloc` rejects non-PIC data accesses needing them. Important symbols/config: shared vars `foo`/`bar`, non-PIC main prints values; second link with `-z,nocopyreloc` must fail asking to recompile with `-fPIC`. Dependencies/integration: copy relocation policy. Risks/study notes: many arch skips because copy-reloc behavior varies.

## `sources/mold/test/noinhibit-exec.sh`
Purpose: validates `-noinhibit-exec` still produces output despite link errors. Important symbols/config: first failing shared link with `-require-defined=no-such-sym` emits error; second adds `-noinhibit-exec` and still writes output while reporting the error. Dependencies/integration: linker error policy/output inhibition. Risks/study notes: useful for build workflows wanting partial artifacts.

## `sources/mold/test/non-canonical-plt.sh`
Purpose: checks function-address equality when DSOs return their own function pointers and another object returns an imported pointer. Important symbols/config: `foo`, `bar`, `baz` return addresses; runtime expects `1 1 1`, dynsym entries for `foo`/`bar` should have zero value. Dependencies/integration: PLT canonicalization/non-canonical entry avoidance. Risks/study notes: subtle dynamic linking ABI behavior.

## `sources/mold/test/nostdlib.sh`
Purpose: verifies a freestanding direct mold link omits dynamic-linking sections. Important symbols/config: `_start` object linked alone; output must lack `.dynsym` and `.dynstr`. Dependencies/integration: no-CRT/no-libc baseline. Risks/study notes: simplest static freestanding output shape check.

## `sources/mold/test/oformat-binary.sh`
Purpose: tests `--oformat=binary` map generation and omission of ELF-only sections. Important symbols/config: `_start` object linked at `0x4000` with `-Map`; map must show `.text` at `0x4000` and omit `.strtab`, `.shstrtab`, `.symtab`, `.comment`. Dependencies/integration: raw-binary output mode. Risks/study notes: good ABI/tooling relevance for firmware-style outputs.

## `sources/mold/test/omagic.sh`
Purpose: checks `--omagic` creates a single writable/executable load segment in static non-PIE output. Important symbols/config: static hello-world; `readelf -lW` must show one `LOAD` and `RWE`. Dependencies/integration: classic OMAGIC layout semantics. Risks/study notes: security-relaxed mode; deliberately collapses text/data separation.

## `sources/mold/test/pack-dyn-relocs-android.sh`
Purpose: validates Android-style packed dynamic relocations, with and without RELR split. Important symbols/config: PIE with repeated pointers to `x/y/z`; `llvm-readelf` must show `ANDROID_RELA?` section/tags and optionally `.relr.dyn` with `android+relr`. Dependencies/integration: ABI/binary-tooling-heavy test requiring `llvm-readelf`. Risks/study notes: comments note some architectures show generic “Unknown” relocation names, so the test checks counts/tags instead.

## `sources/mold/test/package-metadata.sh`
Purpose: tests emission and decoding of `.note.package` JSON metadata. Important symbols/config: plain JSON string and URL-escaped form should both appear as `{"foo":"bar"}`; invalid escape `foo%x` must error. Dependencies/integration: ELF note payload encoding/validation. Risks/study notes: metadata channel for supply-chain/build info.

## `sources/mold/test/physical-image-base.sh`
Purpose: validates `--physical-image-base` separately from virtual image base and custom section ordering. Important symbols/config: hello-world non-PIE linked with virtual `0x200000` and physical `0x800000`; segment headers and synthetic `__phys_start_foo` are inspected, then a second layout uses `--section-order`. Dependencies/integration: low-level ELF p_paddr/p_vaddr control. Risks/study notes: especially ABI/binary-tooling relevant.

## `sources/mold/test/pie.sh`
Purpose: basic PIE smoke test. Important symbols/config: `-fPIE` object linked `-pie`; file header must identify PIE/shared-object style and runtime prints hello. Dependencies/integration: baseline position-independent executable support. Risks/study notes: simple but foundational.

## `sources/mold/test/plt-dso.sh`
Purpose: checks PLT/interposition behavior when a DSO calls another symbol that the executable overrides. Important symbols/config: DSO `hello()` calls `world()`, executable defines its own `world()`; runtime must print `Hello WORLD`. Dependencies/integration: classic symbol interposition across PLT entries. Risks/study notes: good dynamic-linking study example.

## `sources/mold/test/plt-symbols.sh`
Purpose: verifies linker emits local `$plt` symbols for shared-library PLT entries. Important symbols/config: DSO from object where `foo` calls undefined `bar`; symbol table must include local `bar$plt`. Dependencies/integration: symbol-table synthetic entry coverage. Risks/study notes: relevant to debuggers/profilers reading symbol tables.

## `sources/mold/test/pltgot.sh`
Purpose: tests taking the address of an imported function from PIC code in an executable. Important symbols/config: `foo()` passes `hello` function pointer to `ignore`, then main calls `hello()` from a DSO. Dependencies/integration: GOT/PLT function address materialization. Risks/study notes: runtime doesn’t print pointer equality, just ensures call path is valid.

## `sources/mold/test/preinit-array.sh`
Purpose: checks PREINIT_ARRAY dynamic tags are emitted only when needed. Important symbols/config: freestanding `_start` executable should have no PREINIT_ARRAY entry; second executable with `.preinit_array` section must have one. Dependencies/integration: synthetic dynamic tag generation based on section presence. Risks/study notes: preinit applies only to executables.

## `sources/mold/test/print-dependencies.sh`
Purpose: verifies `--print-dependencies` prints a symbol-resolution dependency line. Important symbols/config: `b.o` references `foo`, `a.o` defines it; linker stdout must match `b.o.*a.o.*foo`. Dependencies/integration: diagnostic/trace output feature. Risks/study notes: useful for link graph introspection tooling.

## `sources/mold/test/protected-dynsym.sh`
Purpose: ensures protected symbols remain visible in symbol tables even after `-strip-all`, for both common and non-common definitions. Important symbols/config: protected `foo` in shared libraries `c.so` and `e.so`; `readelf --symbols` must still show `PROTECTED foo`. Dependencies/integration: stripping must preserve dynsym ABI info. Risks/study notes: covers both `-fcommon` and `-fno-common` storage classes.

## `sources/mold/test/protected.sh`
Purpose: runtime test of `protected` visibility semantics. Important symbols/config: DSO defines protected `foo`, `bar` calling `foo`, and `baz` returning itself; executable defines interposing `foo` and `baz`. Runtime expects `foo()` from exe, `bar()` still using DSO’s protected `foo`, and `baz == baz()` false. Dependencies/integration: strong demonstration of protected binding rules. Risks/study notes: excellent study file for protected vs default interposition.

## `sources/mold/test/push-pop-state.sh`
Purpose: tests `-push-state/-pop-state` scoping for `-as-needed` and `-static`. Important symbols/config: first executable should DT_NEEDED only `a.so`, not `b.so`; if static is supported, a nested `-static` state is shown to revert after pop. Dependencies/integration: stateful option stack handling. Risks/study notes: confirms CLI state does not leak across boundaries.

## `sources/mold/test/range-extension-thunk.sh`
Purpose: checks linker-generated range-extension thunks for far calls between low/high-address sections. Important symbols/config: `.low` functions `fn1/fn2`, `.high` functions `fn3/fn4`, custom section starts `0x10000000`/`0x20000000`; both `-O0` and `-O2` binaries must run. Dependencies/integration: architecture-specific branch-range relaxation/thunk generation. Risks/study notes: many target skips document where this mechanism differs or QEMU is unreliable.

## `sources/mold/test/range-extension-thunk2.sh`
Purpose: stress test for thunk generation in a large call graph with many huge spacing functions. Important symbols/config: functions `f0`..`f19` interleave `.space` fillers of 1MB and 8MB; runtime must print the full expected walk. Dependencies/integration: exercises repeated long-range call stitching. Risks/study notes: a good synthetic model for branch-range exhaustion.

## `sources/mold/test/range-extension-thunk3.sh`
Purpose: scale test for many PLT/call relocations into a huge shared library. Important symbols/config: DSO defines 10,000 functions, executable calls all 10,000. Dependencies/integration: high-volume thunk/PLT range handling. Risks/study notes: less explicit than the custom-address thunk tests but valuable for scale.

## `sources/mold/test/range-extension-thunk4.sh`
Purpose: ensures no unnecessary `hello$thunk` symbol is emitted for ordinary DSO calls. Important symbols/config: simple PIC DSO `hello`, executable calls it; final symtab must not contain `hello$thunk`. Dependencies/integration: negative case for thunk synthesis. Risks/study notes: skipped on PPC because thunk conventions differ.

## `sources/mold/test/relative-vtables.sh`
Purpose: checks compatibility with Clang’s experimental relative C++ ABI vtables. Important symbols/config: `Base`/`Derived`, `create()`, virtual `name()`; runtime must print `Derived`. Dependencies/integration: host-arch/Clang-only ABI feature coverage. Risks/study notes: important for modern C++ binary compatibility on supported toolchains.

## `sources/mold/test/relax-got-load.sh`
Purpose: tests GOT-load relaxation and `--no-relax` differences. Important symbols/config: PIC `hello()` loads `msg`; both relaxed and non-relaxed executables run, and on selected architectures disassemblies must differ. Dependencies/integration: relocation relaxation pipeline. Risks/study notes: comment notes x86 still relaxes GOTPCRELX even with `--no-relax`.

## `sources/mold/test/reloc-rodata.sh`
Purpose: currently disabled (`exit` immediately), but source indicates it was meant to test PIE rejection of relocations against read-only data from non-PIC code. Important symbols/config: `int * const bar = &foo` in non-PIC object; expected error mentions recompiling with `-fPIC`. Dependencies/integration: dormant test, not executed as provided. Risks/study notes: study value is limited unless re-enabled.

## `sources/mold/test/relocatable-archive.sh`
Purpose: checks `-r` with archive inputs extracts only needed members. Important symbols/config: archive contains `foo`, `bar`, `baz`; relocatable output linked from `d.o` referencing `foo` should include `foo`/`bar` but not `baz`. Dependencies/integration: archive extraction semantics under relocatable linking. Risks/study notes: TSAN skip again reflects mold build cleanliness, not script logic.

## `sources/mold/test/relocatable-c++.sh`
Purpose: tests relocatable linking of C++ objects containing templates and constructors. Important symbols/config: `baz()` instantiates `Foo<int>` and `Bar<int>`, later linked with definitions of `hello/world`; final runtime prints “Hello world”. Dependencies/integration: `-r` with C++ codegen artifacts. Risks/study notes: good proof that relocatable outputs preserve needed C++ semantics.

## `sources/mold/test/relocatable-compressed-debug-info.sh`
Purpose: checks relocatable links preserve compressed debug info well enough for final executable to run. Important symbols/config: both inputs compiled `-g3 -gz`; merged object `c.o` links into a working exe. Dependencies/integration: compressed debug-section merge path under `-r`. Risks/study notes: weaker than the non-compressed debug test because it doesn’t inspect DWARF.

## `sources/mold/test/relocatable-debug-info.sh`
Purpose: validates relocatable linking preserves readable DWARF info. Important symbols/config: inputs with `-g`, object dump warnings from Clang cause skip, merged `c.o` must link/run and `objdump --dwarf=info` on it must not warn. Dependencies/integration: debug-info relocation/merge correctness. Risks/study notes: directly inspects consumer-tool complaints.

## `sources/mold/test/relocatable-exception.sh`
Purpose: checks C++ exception handling survives a relocatable link step. Important symbols/config: `foo()` throws/catches int, merged with `main` under `./mold --relocatable`, final executable runs. Dependencies/integration: unwind/EH metadata preservation through `-r`. Risks/study notes: target skips reflect problematic unwind environments.

## `sources/mold/test/relocatable-many-sections.sh`
Purpose: stress test relocatable linking with 80,000 sections. Important symbols/config: huge assembler object plus simple C `main`, merged via `./mold -r`, final executable prints hello. Dependencies/integration: scale coverage for `-r`. Risks/study notes: complements non-relocatable many-section tests.

## `sources/mold/test/relocatable-merge-sections.sh`
Purpose: verifies `--relocatable-merge-sections` merges function sections in relocatable output, while default `-r` preserves them separately. Important symbols/config: object compiled `-ffunction-sections` with `foo` and `bar`; first output keeps `.text.foo/.text.bar`, second omits them. Dependencies/integration: optional section coalescing in relocatable mode. Risks/study notes: affects downstream linker granularity and GC potential.

## `sources/mold/test/relocatable-mergeable-sections.sh`
Purpose: checks mergeable string sections remain merged correctly through relocatable linking. Important symbols/config: assembler emits two `.rodata.str1.1` entries `Hello` and `World`; merged object should show them at offsets `0` and `7`. Dependencies/integration: mergeable-section handling under `-r`. Risks/study notes: good ABI/tooling relevance for SHF_MERGE/SHF_STRINGS.

## `sources/mold/test/relocatable.sh`
Purpose: minimal relocatable-link smoke test. Important symbols/config: `hello()` and `main`, merged object `c.o`, final executable runs. Dependencies/integration: baseline `-r` functionality. Risks/study notes: simplest end-to-end relocatable case.

## `sources/mold/test/relro-alignment.sh`
Purpose: validates `PT_GNU_RELRO` ends on a page boundary under relro layouts. Important symbols/config: runtime code introspects program headers via `__ehdr_start` and prints `Aligned`; tested for plain `-z relro` and with `-z separate-loadable-segments`. Dependencies/integration: combines runtime ELF parsing with layout policy. Risks/study notes: very ABI-focused and architecture-gated.

## `sources/mold/test/relro.sh`
Purpose: checks `-z relro` emits `GNU_RELRO`, both with lazy and now binding, while `-z norelro` omits it. Important symbols/config: hello-world executable trio. Dependencies/integration: standard hardening flag coverage. Risks/study notes: runtime behavior is trivial; metadata is the target.

## `sources/mold/test/repro.sh`
Purpose: tests `-repro` and `MOLD_REPRO=1` creation of reproducibility tarballs. Important symbols/config: resulting `exe.repro.tar` must include copied object, `response.txt`, and `version.txt` mentioning mold. Dependencies/integration: packaging side-effect feature for bug reports/repro cases. Risks/study notes: important tooling support rather than linker semantics.

## `sources/mold/test/require-defined.sh`
Purpose: verifies `-require-defined` forces archive extraction or errors if symbol is absent. Important symbols/config: archive contains `foobar`; without option it stays out, with option it appears in symtab, and requiring `xyz` fails. Dependencies/integration: command-line root-set control. Risks/study notes: similar in spirit to `-u/--undefined` but with stricter validation.

## `sources/mold/test/response-file-quoting.sh`
Purpose: tests response-file quoting and backslash handling. Important symbols/config: first response file includes a path with quotes/backslashes and should work; second uses `\foo\bar` and error message should normalize to `foobar`. Dependencies/integration: command parser/escaping semantics. Risks/study notes: particularly relevant on Windows-like path syntaxes.

## `sources/mold/test/response-file.sh`
Purpose: basic response-file support test. Important symbols/config: response file contains quoted object paths for `b.o` and `c.o`; direct mold shared link should succeed. Dependencies/integration: argument expansion baseline. Risks/study notes: simple but important for large build-system command lines.

## `sources/mold/test/response-file2.sh`
Purpose: checks nested response-file expansion. Important symbols/config: `rsp2` contains `@rsp1`, where `rsp1` names `b.o`; link should succeed. Dependencies/integration: recursive response parsing. Risks/study notes: guards against one-level-only expansion.

## `sources/mold/test/retain-symbols-file.sh`
Purpose: tests `--retain-symbols-file` filtering of final symbol table. Important symbols/config: file lists `foo` and `baz`, but since `foo` is static and unused, only `baz` remains visible; `bar` and `main` are stripped from symbols. Dependencies/integration: symbol-table retention control. Risks/study notes: applies to output symbol visibility, not section liveness.

## `sources/mold/test/reverse-sections.sh`
Purpose: checks `--reverse-sections` reverses constructor section ordering across object files. Important symbols/config: six static objects with constructors printing `foo1`..`foo6`; default order is source order, reversed link outputs `foo5 foo6 foo3 foo4 foo1 foo2`. Dependencies/integration: section ordering feature with runtime-visible effect. Risks/study notes: good illustration of constructor ordering sensitivity.

## `sources/mold/test/rodata-name.sh`
Purpose: tests output section naming/classification for various mergeable read-only input section names. Important symbols/config: inputs include `.rodata.str1.1`, `.rodata.foo`, `.rodata.x`, `.rodata.cst8`, and `.rodatabaz`; final executable should place contents into `.rodata.str1.1`, `.rodata.str4.4`, `.rodata.cst8`, and keep `.rodatabaz`. Dependencies/integration: merge-section naming heuristics. Risks/study notes: architecture skips highlight assembler grammar/alignment sensitivities.

## `sources/mold/test/rosegment.sh`
Purpose: checks `--rosegment`/`--no-rosegment` affect segment grouping of `.interp` and `.text`. Important symbols/config: default and `--rosegment` should not show `.interp .* .text` together, `--no-rosegment` should. Dependencies/integration: program-header layout policy. Risks/study notes: useful for loader/security layout discussions.

## `sources/mold/test/rpath.sh`
Purpose: tests RPATH/RUNPATH path collection and deduplication. Important symbols/config: first executable combines `-rpath` and `-R` values into `/foo:/bar:/no/such/directory:/`; second deduplicates repeated `/foo`. Dependencies/integration: dynamic-path string normalization. Risks/study notes: confirms `-R` aliases `-rpath` here.

## `sources/mold/test/run-clang.sh`
Purpose: verifies `mold-wrapper.so` can transparently redirect Clang when it thinks it is invoking `/usr/bin/ld`. Important symbols/config: `LD_PRELOAD` and `MOLD_PATH` point to mold/wrapper, Clang links with `-fuse-ld=/usr/bin/ld`, output `.comment` must mention mold. Dependencies/integration: wrapper integration with external compiler driver. Risks/study notes: skips ASAN because LD_PRELOAD clashes.

## `sources/mold/test/run.sh`
Purpose: broad test of `mold-wrapper.so` and `./mold -run` behavior across compiler-driver and linker-wrapper scenarios. Important symbols/config: LD_PRELOAD-wrapped `$CC` should stamp mold into `.comment`; `mold -run` must set `MOLD_PATH` and redirect various `ld*` names/scripts selectively. Dependencies/integration: process-wrapper orchestration and name-based interception. Risks/study notes: many path-based cases make this a key integration test for wrapper tooling.

## `sources/mold/test/section-align.sh`
Purpose: verifies `--section-align` sets output section alignment and rejects non-power-of-two values. Important symbols/config: `.foo` section alignment set to `0x2000` then `256`; `3` must error. Dependencies/integration: explicit output-section alignment control. Risks/study notes: metadata/validation feature with ABI implications.

## `sources/mold/test/section-attributes.sh`
Purpose: checks output section flags are the union of contributing input section attributes. Important symbols/config: three `.foobar` inputs marked `"aw"`, `"a"`, and `"ax"`; final output section should be `WAX`. Dependencies/integration: section-flag merge semantics. Risks/study notes: relevant to correct output permissions.

## `sources/mold/test/section-order.sh`
Purpose: exercises the rich `--section-order` language: absolute placements, keywords (`EHDR`, `PHDR`, `TEXT`, etc.), synthetic symbols, alignment modifiers, and backward-address errors. Important symbols/config: custom `.fn1/.fn2` sections, several explicit order expressions, and assertions on section addresses and generated symbols like `ehdr_start`, `phdr_start`, `text_start`. Dependencies/integration: one of the most feature-dense layout tests. Risks/study notes: essential study file for mold’s section-order DSL.

## `sources/mold/test/section-start.sh`
Purpose: tests `--section-start` for assigning absolute addresses to named sections. Important symbols/config: functions in `.fn1`/`.fn2` should print their own addresses matching assigned starts under two orderings, and PT_LOADs must remain sorted by `p_vaddr`. Dependencies/integration: direct section-placement control plus segment sorting. Risks/study notes: skipped on PPC64 and LoongArch due to ABI/range issues.

## `sources/mold/test/separate-debug-file-sort.sh`
Purpose: checks `--separate-debug-file` output keeps debug string ordering sane across mixed DWARF32/DWARF64 inputs. Important symbols/config: `exe.dbg` is locked via `flock`, `.debug_line_str` is inspected so `a.c` precedes `b.c` if both appear. Dependencies/integration: separate-debug packaging plus debug-section sorting. Risks/study notes: relies on `MOLD_DEBUG=1` for stable map/debug behavior.

## `sources/mold/test/separate-debug-file.sh`
Purpose: broad regression for `--separate-debug-file`, with and without build IDs and with compressed debug sections. Important symbols/config: executable gets `.gnu_debuglink`, companion `.dbg` file must be GDB-usable, free of internal PHDR/EHDR leaks or corrupt symbols, and compressed when requested. Dependencies/integration: strong binary-tooling/debugger interoperability test. Risks/study notes: comments reference prior corruption issue `#1535`.

## `sources/mold/test/shared-abs-sym.sh`
Purpose: tests runtime binding of absolute symbols exported from shared libraries. Important symbols/config: two DSOs define absolute `foo = 3` and `foo = 5`; after swapping the on-disk library copy, existing executables should print updated addresses in both PIE and non-PIE cases. Dependencies/integration: dynamic lookup of STT_NOTYPE/ABS-like symbols. Risks/study notes: marked flaky on FreeBSD.

## `sources/mold/test/shared.sh`
Purpose: basic shared-library linking semantics: unresolved dynsym exports, consumer resolution, and omission of unused DSO-local symbols from executable symtab. Important symbols/config: DSO defines `fn1` and `fn3`, leaves `fn2` undefined; executable defines `fn2`, calls `fn1`, runtime prints hello, and final exe should not expose `fn3`. Dependencies/integration: classic DSO/exe interplay. Risks/study notes: good introductory shared-link test.

## `sources/mold/test/shuffle-sections-seed.sh`
Purpose: tests deterministic seeded `-shuffle-sections`. Important symbols/config: two large object files; output with seed `42` must differ from unshuffled but match another `42` build, while seed `5` differs again. Dependencies/integration: randomized layout feature with reproducibility controls. Risks/study notes: strong seed-determinism assertion.

## `sources/mold/test/shuffle-sections.sh`
Purpose: basic unseeded `-shuffle-sections` regression. Important symbols/config: output should still run but differ from unshuffled binary. Dependencies/integration: layout randomization feature. Risks/study notes: probabilistic in theory, but large function count lowers accidental equality chance.

## `sources/mold/test/soname.sh`
Purpose: checks `-soname` populates DSO SONAME only when requested. Important symbols/config: shared `b.so` first has no soname, then with `-soname,foo` has `Library soname: [foo]`. Dependencies/integration: DT_SONAME metadata baseline. Risks/study notes: simple but fundamental dynamic-link contract.

## `sources/mold/test/sort-debug-info-compressed.sh`
Purpose: verifies compressed DWARF32 debug info sorts before DWARF64 in final output regardless of input order. Important symbols/config: one object with zlib-compressed DWARF32, one with zstd-compressed DWARF64; map files must list `/a.o:(.debug_info)` before `/b.o:(.debug_info)` in both link orders. Dependencies/integration: debug-section sorting independent of compression format. Risks/study notes: `MOLD_DEBUG=1` aids deterministic introspection.

## `sources/mold/test/sort-debug-info-merged.sh`
Purpose: checks debug-info sorting still works when one input is itself a relocatable merge of mixed DWARF sizes. Important symbols/config: `c.o` is a merged object from DWARF64 and DWARF32 inputs; final maps must place `/c.o:(.debug_info)` before `/d.o:(.debug_info)` regardless of link order. Dependencies/integration: merged debug-unit sorting. Risks/study notes: TSAN skip as elsewhere.

## `sources/mold/test/sort-debug-info.sh`
Purpose: baseline debug-info sorting test for DWARF32 before DWARF64 plus ordered `.debug_line_str` content and optional GDB usability. Important symbols/config: `a.c` and `b.c` compiled with different DWARF sizes; map files and line-string dumps are inspected in both link orders. Dependencies/integration: debug-section ordering affects debugger/tool stability. Risks/study notes: optional GDB check only runs natively.

## `sources/mold/test/spare-program-headers.sh`
Purpose: tests `--spare-program-headers=N` reserves extra `NULL` program headers. Important symbols/config: executables built with `0`, `1`, and `5` spare headers; `readelf -Wl` counts `NULL` entries. Dependencies/integration: ELF header capacity planning feature. Risks/study notes: useful for post-link binary patchers.

## `sources/mold/test/start-lib.sh`
Purpose: checks `-start-lib/-end-lib` treat enclosed objects like an archive for extraction purposes. Important symbols/config: `foo` inside start-lib is unreferenced and omitted; following ordinary `b.o` defining `bar` remains present. Dependencies/integration: command-line library grouping semantics. Risks/study notes: matches GNU ld convenience-lib behavior.

## `sources/mold/test/start-stop-symbol.sh`
Purpose: validates synthetic `__start_foo`/`__stop_foo` symbols for archive-contained sections, with and without GC. Important symbols/config: archive member defines `data` in section `foo`; main prints slice `[__start_foo,__stop_foo)` and `data`, both should be “section foo”. Dependencies/integration: start/stop symbol synthesis plus archive extraction and GC roots. Risks/study notes: practical example of section-range iteration.

## `sources/mold/test/start-stop.sh`
Purpose: basic `--start-stop` feature smoke test. Important symbols/config: executable from trivial `main` should contain `__start_text` and `__stop_text`. Dependencies/integration: global start/stop symbol synthesis for standard sections. Risks/study notes: contrasts with selective synthetic symbols in other tests.

## `sources/mold/test/static-archive.sh`
Purpose: tests tracing and extraction from a normal static archive, including long member names. Important symbols/config: archive `d.a` contains `long-long-long-filename.o` and `b.o`; `--trace` output must mention each member, runtime prints `8`. Dependencies/integration: archive table handling and trace output. Risks/study notes: long filenames matter because archive formats have special encodings.

## `sources/mold/test/static-pie.sh`
Purpose: checks static PIE links and runs, with and without relaxation. Important symbols/config: `-fPIE` hello-world object, executables `exe1` and `exe2` under `--no-relax`. Dependencies/integration: static PIE plus relaxation toggle. Risks/study notes: useful hardening/freestanding combination coverage.

## `sources/mold/test/stdout.sh`
Purpose: verifies linker can write output binary to stdout. Important symbols/config: `$CC ... -o - > $t/exe`, then chmod/run; build-id enabled. Dependencies/integration: stream-output path. Risks/study notes: relevant for tool pipelines and wrappers.

## `sources/mold/test/strip-debug.sh`
Purpose: checks `--strip-debug` removes debug sections but keeps non-debug symbols like `bar`. Important symbols/config: object compiled `-g` with static `foo`, global `bar`, `main`; final executable should lack `.debug_info` yet retain `bar` symbol. Dependencies/integration: selective stripping feature. Risks/study notes: distinct from full stripping.

## `sources/mold/test/strip.sh`
Purpose: tests full `-strip-all` on a direct mold link. Important symbols/config: assembler object with `_start`, `foo`, `bar`, local `.L.baz`; unstripped output shows symbols, stripped output shows none. Dependencies/integration: symbol-table removal. Risks/study notes: local-label expectations vary on RISC-V/LoongArch and are skipped accordingly.

## `sources/mold/test/stt-common.sh`
Purpose: checks handling of ELF `STT_COMMON` symbols from assembler with `--elf-stt-common=yes`. Important symbols/config: common `foo`/`bar`, defined `baz`; final runtime prints `0 5 42` and output contains a `.common` `NOBITS` section. Dependencies/integration: common-symbol resolution plus section materialization. Risks/study notes: good ABI-level coverage beyond compiler-default common handling.

## `sources/mold/test/symbol-rank.sh`
Purpose: tests symbol precedence between strong, weak, common, and archive-provided definitions. Important symbols/config: objects/archives define `a`, `b`, `c`, weak/undef/common variants; runtime expects `0 0 0 5`, proving local weak/strong/common ranking outcomes. Dependencies/integration: core symbol-resolution algorithm regression. Risks/study notes: dense but valuable study case.

## `sources/mold/test/symbol-version-as-needed.sh`
Purpose: checks `--as-needed` works correctly with versioned symbol references. Important symbols/config: `libfoo.so` exports `foo@ver1` and `foo@@ver2`, object references `foo@ver2`; executable should keep needed DSO and print `foo2`. Dependencies/integration: versioned symbol selection influences as-needed retention. Risks/study notes: uses `.symver` on both producer and consumer sides.

## `sources/mold/test/symbol-version-lto.sh`
Purpose: verifies symbol versioning survives LTO in a shared library. Important symbols/config: LTO object aliases `foo_1` to `foo@@VER1`, version script exports `foo`; final symbol table must show `foo@@VER1`. Dependencies/integration: versioning plus LTO backend. Risks/study notes: small but important cross-feature regression.

## `sources/mold/test/symbol-version-multi.sh`
Purpose: checks multiple `.symver` aliases for one implementation produce both non-default and default versions. Important symbols/config: `foo@TEST1` and `foo@@TEST2`, version script defines `TEST1/2/3`; dynsym should show both aliases. Dependencies/integration: multiple-version alias materialization. Risks/study notes: version script includes an unused node `TEST3`, showing it doesn’t interfere.

## `sources/mold/test/symbol-version.sh`
Purpose: baseline symbol-versioning regression for three versions of `foo`, with `bar()` referencing default `foo`. Important symbols/config: `foo@VER1`, `foo@VER2`, `foo@@VER3`; final symbol table must show all three. Dependencies/integration: core `.symver` + version-script handling. Risks/study notes: strong introductory example.

## `sources/mold/test/symbol-version2.sh`
Purpose: tests version script interacts correctly with `.symver` aliases and original symbol names. Important symbols/config: `foo@TEST` and `bar@TEST` created from `foo`/`bar1`; version script explicitly globals only `foo`; final dynsym should contain `foo@TEST`, `bar@TEST`, and the original `bar1`, but no `foo@@TEST`. Dependencies/integration: nuanced export selection. Risks/study notes: shows aliases can escape script patterns differently from originals.

## `sources/mold/test/symbol-version3.sh`
Purpose: checks a plain symbol gets default version assignment from script while extra `.symver` aliases coexist. Important symbols/config: `foo`, `foo@TEST2`, `foo@TEST3`; version script defines `TEST1 { global: foo; }`. Dependencies/integration: version-node precedence/defaulting. Risks/study notes: final plain unversioned `foo` must disappear in dynsym.

## `sources/mold/test/symbol-version4.sh`
Purpose: runtime check for versioned symbols across two DSOs. Important symbols/config: `c.so` provides `foo` plus extra versions, `f.so` provides `bar` plus versioned aliases and calls `foo`; executable calling plain `foo` and `bar` prints `foo bar`. Dependencies/integration: multi-DSO versioned symbol resolution. Risks/study notes: shows default versions interoperate across library boundaries.

## `sources/mold/test/symbol-version5.sh`
Purpose: checks a reference to `foo@VERSION` can bind across two libraries where one has plain `foo` and one has versioned `foo@@VERSION`. Important symbols/config: `libfoo.so` plain `foo`, `libbar.so` versioned `foo`, consumer references `foo@VERSION`; link succeeds. Dependencies/integration: version selection in presence of multiple providers. Risks/study notes: interesting negative/positive ambiguity case.

## `sources/mold/test/symtab-dso.sh`
Purpose: ensures executable symbol table still shows unresolved library references like `puts`. Important symbols/config: hello-world executable, `nm` must show `U puts`. Dependencies/integration: ordinary symtab content sanity. Risks/study notes: not about dynsym; about user-visible `nm` output.

## `sources/mold/test/symtab-section-symbols.sh`
Purpose: checks final symbol table includes local section symbols. Important symbols/config: executable from simple `main`; `readelf -s` must show `SECTION LOCAL DEFAULT`. Dependencies/integration: symtab completeness regression. Risks/study notes: section symbols matter to debuggers and post-link tools.

## `sources/mold/test/symtab.sh`
Purpose: tests local/global symbol visibility and version-script localization in final symtab. Important symbols/config: assembler locals `local1/local2`, globals `foo/bar/this_is_global`, and `module_local` made local by version script; `readelf --symbols` must reflect each binding. Dependencies/integration: symtab binding and version-script localization. Risks/study notes: direct mold invocation avoids driver noise.

## `sources/mold/test/synthetic-symbols.sh`
Purpose: extensive regression for linker-synthesized symbols and their precedence over user-defined names. Important symbols/config: checks `__ehdr_start`, `__executable_start`, `__dso_handle`, `_end/end`, `_etext/etext`, `_edata/edata`, and `__start_foo/__stop_foo`; second half defines conflicting user symbols and verifies some are overridden while plain aliases like `end`/`etext` remain user data. Dependencies/integration: central synthetic-symbol behavior test. Risks/study notes: especially useful for ABI/tooling consumers relying on these well-known symbols.

## `sources/mold/test/sysroot-linker-script.sh`
Purpose: checks `--sysroot` rewrites absolute paths inside linker scripts. Important symbols/config: script `INPUT(/foo/bar/libfoo.a)` under sysroot `$t/`; consumer calls `foo()`. Dependencies/integration: sysroot expansion within script contents, not just command-line `-L`. Risks/study notes: architecture skips reflect toolchain path quirks.

## `sources/mold/test/sysroot.sh`
Purpose: validates `--sysroot` with `-L=...`, absolute `-L/...`, and `$SYSROOT` substitutions, and that relative non-sysrooted paths fail. Important symbols/config: archive under `$t/foo/bar/libfoo.a`, several successful and failing link forms. Dependencies/integration: search-path rewriting logic. Risks/study notes: good compact reference for supported sysroot syntaxes.

## `sources/mold/test/sysroot2.sh`
Purpose: tests sysroot resolution in nested linker scripts using both `=`-prefixed and plain absolute paths. Important symbols/config: top-level `a.script` uses `INPUT(=/foo/x.o)`, inner `b.script` under sysroot uses `INPUT(/foo/y.o)`; executable links under two sysroot spellings. Dependencies/integration: combined script/sysroot path normalization. Risks/study notes: comments are implicit in file structure.

## `sources/mold/test/tail-call.sh`
Purpose: runtime smoke test for optimized tail-call sequences across linked objects, with an extra RISC-V disassembly check. Important symbols/config: `add2()` tail-calls `add1()`, main prints `42`; on RISC-V objdump should contain compressed jump `bfed`. Dependencies/integration: linker must preserve/relax branch forms correctly. Risks/study notes: architecture-specific codegen expectation is narrow.

## `sources/mold/test/tbss-only.sh`
Purpose: checks outputs with TBSS and a large aligned data.rel.ro section still link/run. Important symbols/config: thread-local `foo` and aligned `bar` in `.data.rel.ro.bar`; trivial `main`. Dependencies/integration: TLS+BSS layout edge case. Risks/study notes: mainly crash/layout regression.

## `sources/mold/test/textrel.sh`
Purpose: verifies mold can produce a working non-PIE executable with text relocations where the system linker also succeeds. Important symbols/config: function pointer `fn` placed in `.text` initialized to `puts`; runtime hello-world should work under system linker and mold. Dependencies/integration: text-relocation compatibility baseline. Risks/study notes: skips if system-linked output itself fails.

## `sources/mold/test/textrel2.sh`
Purpose: checks PIE handling of text relocations, including RELR-packed relative relocations. Important symbols/config: function pointer `p` in `.text` points to `hello`; system-linked variants serve as control, mold-linked PIEs with and without `-z pack-relative-relocs` must run. Dependencies/integration: textrel plus RELR path. Risks/study notes: several control/skip steps account for host toolchain variability.

## `sources/mold/test/thin-archive.sh`
Purpose: tests tracing and extraction from thin archives, including relative and absolute member paths. Important symbols/config: thin archive contains long filename, `b.o`, and absolute-path `c.o`; `--trace` output must mention members, runtime prints `15`. Dependencies/integration: thin-archive path resolution/trace formatting. Risks/study notes: complements normal static-archive coverage.

## `sources/mold/test/thread-count.sh`
Purpose: smoke test for thread-control CLI options. Important symbols/config: links same program with `-no-threads`, `-thread-count=1`, `-threads`, `-threads=1`, and `--threads=1`. Dependencies/integration: parser/acceptance coverage for thread options. Risks/study notes: no behavioral assertion beyond success.

## `sources/mold/test/tls-alignment-multi.sh`
Purpose: tests TLS alignment correctness across main thread and spawned thread for mixed `.tdata` and aligned `.tbss`. Important symbols/config: `_Thread_local int x` and 64-byte-aligned `_Thread_local int y`; `test()` prints address modulo 64 in main and child thread, both must be `0`. Dependencies/integration: runtime TLS layout under dynamic loading/thread creation. Risks/study notes: explicitly targets global-dynamic-like glibc behavior.

## `sources/mold/test/tls-common.sh`
Purpose: checks assembler `.tls_common` symbols link and run. Important symbols/config: `.tls_common foo,4,4`, C11 consumer prints `foo=0`, and output must contain `.tls_common` section. Dependencies/integration: TLS common symbol materialization. Risks/study notes: gated by assembler support.

## `sources/mold/test/tls-df-static-tls.sh`
Purpose: verifies DSOs using `initial-exec` TLS get the `STATIC_TLS` dynamic flag, regardless of relaxation. Important symbols/config: shared object from `bar()` reading static TLS `foo`; both relaxed and non-relaxed links inspected. Dependencies/integration: DSO TLS model metadata. Risks/study notes: runtime not exercised; this is about loader requirements.

## `sources/mold/test/tls-dso.sh`
Purpose: runtime test for TLS variables shared between a DSO and executable. Important symbols/config: DSO defines `_Thread_local bar` and imports `foo`; executable defines `foo`, imports `bar`, and all getters must see `5 3 5 3 5 3`. Dependencies/integration: cross-module TLS resolution. Risks/study notes: straightforward shared TLS ABI coverage.

## `sources/mold/test/tls-gd-dlopen.sh`
Purpose: checks global-dynamic TLS in a dlopened DSO works for large TLS blocks. Important symbols/config: static TLS array `foo[10000]`, exported `get_foo`, executable uses `dlopen`/`dlsym` and expects `3 0 5`. Dependencies/integration: TLS dynamic allocation through `dlopen`. Risks/study notes: large array ensures nontrivial TLS image sizing.

## `sources/mold/test/tls-gd-noplt.sh`
Purpose: tests global-dynamic TLS access from `-fno-plt` code across executable and DSOs, with and without relaxation. Important symbols/config: TLS vars `x1`..`x6` spread across main and two DSOs; runtime prints `1 2 3 4 5 6`. Dependencies/integration: TLS GD model plus no-PLT call sequences and mixed relaxation. Risks/study notes: rich cross-feature interaction.

## `sources/mold/test/tls-gd-to-ie.sh`
Purpose: checks GD-to-IE TLS relaxation in DSOs and under `-z nodlopen`, with and without `--no-relax`. Important symbols/config: shared object with GD model locals/globals `x1/x2/x3`, executable calls `foo()` and expects `1 2 3` in four build variants. Dependencies/integration: TLS model relaxation policy. Risks/study notes: `-z nodlopen` can enable stronger assumptions.

## `sources/mold/test/tls-gd.sh`
Purpose: broad GD TLS test matrix across optimization levels, shared-vs-static links, and relaxation toggles. Important symbols/config: executable and two DSOs share/access `x1`..`x6`; all variants must print `1 2 3 4 5 6`. Dependencies/integration: central global-dynamic TLS regression suite. Risks/study notes: static and dynamic cases make it a key reference.

## `sources/mold/test/tls-ie.sh`
Purpose: tests `initial-exec` TLS inside a DSO used by an executable, with and without relaxation. Important symbols/config: DSO has IE `foo`/`bar`, executable has TLS `baz`; runtime prints `0 0 3 5 7`. Dependencies/integration: IE TLS model correctness across modules. Risks/study notes: demonstrates independent TLS storage for DSO/exe variables.

## `sources/mold/test/tls-irregular-start-addr.sh`
Purpose: checks TLS still works when `.tdata` starts at irregular addresses and with/without relaxation. Important symbols/config: `_Thread_local char x1 = 42`, section starts at `0x100001` and `0x10000f`; all PIE variants must print `42`. Dependencies/integration: TLS offset calculation robustness. Risks/study notes: valuable for custom linker-script/section-placement scenarios.

## `sources/mold/test/tls-large-alignment.sh`
Purpose: verifies large TLS alignment (256 bytes) is preserved in executables and DSOs. Important symbols/config: `_Thread_local int x = 42`, `_Alignas(256) _Thread_local int y[]`; main prints `&x % 256` plus contents, expecting `0 42 1 2 3`. Dependencies/integration: TLS alignment across static and shared layouts. Risks/study notes: alignment check uses `x`, not `y`, but still validates block placement outcome.

## `sources/mold/test/tls-large-static-image.sh`
Purpose: tests large static TLS images in a normal executable. Important symbols/config: `_Thread_local int x[] = {1,2,3,[10000]=5}`, main prints selected elements including zero-filled gap. Dependencies/integration: TLS image sizing/zero-fill. Risks/study notes: large sparse TLS array stresses layout and initialization.

## `sources/mold/test/tls-ld-noplt.sh`
Purpose: tests local-dynamic TLS from `-fno-plt` code, with and without relaxation. Important symbols/config: external TLS `foo`, static TLS `bar`, helper address getters; runtime prints `3 5 3 5`. Dependencies/integration: LD TLS model plus no-PLT sequences. Risks/study notes: complements optimized/non-optimized `tls-ld.sh`.

## `sources/mold/test/tls-ld.sh`
Purpose: baseline local-dynamic TLS matrix across optimization levels and relaxation toggles. Important symbols/config: `foo` external TLS, `bar` static TLS, main reads both via addresses and direct access; all four variants print `3 5 3 5`. Dependencies/integration: local-dynamic TLS correctness. Risks/study notes: foundational for TLS relaxation work.

## `sources/mold/test/tls-le-error.sh`
Purpose: ensures local-exec TLS in a shared object is rejected. Important symbols/config: `foo` is static local-exec TLS in PIC object, shared link must fail with relocation/recompile-with-`-fPIC` message. Dependencies/integration: TLS model legality enforcement. Risks/study notes: negative ABI check.

## `sources/mold/test/tls-le.sh`
Purpose: tests local-exec TLS in executables, with and without relaxation. Important symbols/config: external `foo`, static `bar`, main prints `3 5 3 5`. Dependencies/integration: LE TLS model runtime correctness. Risks/study notes: unlike `tls-le-error.sh`, executable context is allowed.

## `sources/mold/test/tls-nopic.sh`
Purpose: checks GD-style TLS references from non-PIC code in a non-PIE executable. Important symbols/config: external TLS `foo`, static TLS `bar`; runtime prints `3 5 3 5`. Dependencies/integration: TLS access model without PIC. Risks/study notes: shows model annotations do not force PIC-only usage here.

## `sources/mold/test/tls-pic.sh`
Purpose: basic PIC executable TLS test with global-dynamic model annotations. Important symbols/config: external TLS `foo = 3`, static TLS `bar = 5`; runtime prints `3 5 3 5`. Dependencies/integration: straightforward GD TLS baseline. Risks/study notes: simpler counterpart to the matrix tests.

## `sources/mold/test/tls-small-alignment.sh`
Purpose: checks small-alignment TLS still works when preceded by odd non-TLS input. Important symbols/config: dummy `.text` byte object, `_Thread_local char x = 42`, executable and DSO consumer variants both print `42`. Dependencies/integration: TLS placement robustness with unusual preceding sections. Risks/study notes: complements large-alignment tests.

## `sources/mold/test/tlsdesc-dlopen.sh`
Purpose: checks TLSDESC model works for dlopened DSOs with large TLS blocks. Important symbols/config: same large `foo[10000]` pattern as GD dlopen test, compiled with `$tlsdesc_opt`; `dlopen`/`dlsym` consumer expects `3 0 5`. Dependencies/integration: TLSDESC relocation/runtime loader path. Risks/study notes: gated by `supports_tlsdesc`.

## `sources/mold/test/tlsdesc-import.sh`
Purpose: tests executable import of TLSDESC-mode TLS variables from a DSO. Important symbols/config: DSO defines `foo=5` and `bar`, executable writes `bar=7` then prints `5 7`. Dependencies/integration: imported TLSDESC access. Risks/study notes: compact dynamic TLS import example.

## `sources/mold/test/tlsdesc-initial-exec.sh`
Purpose: checks TLSDESC relocations can relax away to non-TLSDESC forms when initial-exec assumptions hold, and remain when `--no-relax` is used. Important symbols/config: DSO defines TLS `foo=5`, executable and helper read it; both variants print `5 5 5`, but objdump dynamic relocs should omit vs include `TLS_DESC`. Dependencies/integration: TLSDESC relaxation observability. Risks/study notes: very binary-tooling relevant.

## `sources/mold/test/tlsdesc-local-dynamic.sh`
Purpose: tests TLSDESC with local-dynamic TLS model. Important symbols/config: external TLS `foo`, static TLS `bar=5`; executable sets `foo=42` and expects `42 5` with and without `--no-relax`. Dependencies/integration: TLSDESC plus local-dynamic lowering. Risks/study notes: mirrors non-TLSDESC local-dynamic coverage.

## `sources/mold/test/tlsdesc-static.sh`
Purpose: checks TLSDESC works in static executables. Important symbols/config: main writes/reads TLS `foo`, static link prints `42` under relaxed and non-relaxed modes. Dependencies/integration: static TLSDESC relocation path. Risks/study notes: rare but important configuration.

## `sources/mold/test/tlsdesc.sh`
Purpose: broad TLSDESC regression covering executable-only and shared-library cases, with and without relaxation. Important symbols/config: external TLS `foo`, DSO/exe TLS `bar`/`baz`; all variants print `42 3 5`. Dependencies/integration: core TLSDESC functionality matrix. Risks/study notes: central reference for TLSDESC behavior.

## `sources/mold/test/trace-symbol-symver.sh`
Purpose: checks `--trace-symbol` accepts versioned symbol names. Important symbols/config: shared object exports `foo@VER1`/`VER2`/`VER3`; both library build and executable link trace `'foo@VER1'`. Dependencies/integration: trace facility plus symbol-version lookup. Risks/study notes: runtime success is secondary to trace acceptance.

## `sources/mold/test/trace-symbol.sh`
Purpose: basic `-y/--trace-symbol` output regression. Important symbols/config: `a.o` references `foo`, `b.o` defines `foo`, `c.so` defines `baz`; log must show each reference/definition line. Dependencies/integration: trace diagnostics for both objects and DSOs. Risks/study notes: useful for debugging symbol resolution.

## `sources/mold/test/trace.sh`
Purpose: checks `-trace` prints input file names. Important symbols/config: simple hello-world object; log must contain `/a.o`. Dependencies/integration: coarse link-trace feature. Risks/study notes: simplest trace coverage.

## `sources/mold/test/undefined-glob-gc-sections.sh`
Purpose: tests `--undefined-glob='foo*'` roots archive members even under `--gc-sections`. Important symbols/config: archive has `foo`, `foobar`, `baz`; final symtab should keep `foo` and `foobar` only. Dependencies/integration: pattern-rooting plus section GC. Risks/study notes: complements non-GC glob test.

## `sources/mold/test/undefined-glob.sh`
Purpose: checks `--undefined-glob` extracts archive members matching a pattern. Important symbols/config: without option none of `foo/foobar/baz` appear; with `foo*`, `foo` and `foobar` are included but `baz` is not. Dependencies/integration: glob-based undefined root set. Risks/study notes: static-link only via `test_cflags -static`.

## `sources/mold/test/undefined.sh`
Purpose: tests `-u/--undefined` root extraction on a freestanding static link. Important symbols/config: archive has `foo` and `bar`; bare link includes neither, `-u foo` pulls only `foo`, adding `--undefined=bar` pulls both. Dependencies/integration: classic undefined-root behavior. Risks/study notes: direct mold invocation avoids CRT noise.

## `sources/mold/test/undefined2.sh`
Purpose: same undefined-root behavior using `-undefined foo` spelling. Important symbols/config: archive contains `ndefined` and `foo`; final symtab should include only `foo`. Dependencies/integration: alternate GNU-compatible option spelling. Risks/study notes: slight typo-looking symbol name `ndefined` is intentional control.

## `sources/mold/test/unknown-section-type.sh`
Purpose: verifies unsupported ELF section types are rejected cleanly. Important symbols/config: assembler creates `.my_section` with type `0x80000000`; linker must error `unsupported section type: 0x80000000`. Dependencies/integration: input validation for unusual section headers. Risks/study notes: good crash-prevention regression.

## `sources/mold/test/unresolved-symbols.sh`
Purpose: checks `-unresolved-symbols=` modes and warning/error combinations for executable unresolved refs. Important symbols/config: `main` calls undefined `foo`; default/report-all fail, `ignore-all` succeeds and omits dynsym `foo`, `report-all + --warn-unresolved-symbols` prints warning, `ignore-in-object-files` suppresses, `ignore-in-shared-libs` still errors. Dependencies/integration: unresolved-symbol policy matrix. Risks/study notes: naming of modes is subtle; this file is a strong reference.

## `sources/mold/test/unresolved-symbols2.sh`
Purpose: checks unresolved-symbol policy in a shared object under `-z defs`. Important symbols/config: PIC object defines `bar()` calling undefined `foo`; link with `--unresolved-symbols,ignore-in-object-files` should succeed and dynsym must contain `UND foo`. Dependencies/integration: DSO unresolved handling override. Risks/study notes: shows `-z defs` can be relaxed selectively.

## `sources/mold/test/use-android-relr-tags.sh`
Purpose: validates standard DT_RELR tags vs legacy Android DT_ANDROID_RELR tags under `--use-android-relr-tags`. Important symbols/config: PIE built with `--pack-dyn-relocs=relr`; first output must have standard `RELR/RELRSZ/RELRENT`, second must have raw `0x6fffe000/1/3` tags and no standard tags, third reverts. Dependencies/integration: ELF dynamic-tag ABI compatibility. Risks/study notes: highly tooling/loader relevant.

## `sources/mold/test/verbose.sh`
Purpose: smoke test for `--verbose` link mode. Important symbols/config: hello-world object linked with output discarded. Dependencies/integration: CLI acceptance/output path. Risks/study notes: no assertions on exact verbose content.

## `sources/mold/test/version-script-search-paths.sh`
Purpose: checks `-version-script,a.ver` searches `-L` paths. Important symbols/config: `a.ver` stored under `$t/foo/bar`; shared object version info must include `ver_x`. Dependencies/integration: version-script file lookup via library search paths. Risks/study notes: uncommon but GNU-compatible convenience behavior.

## `sources/mold/test/version-script.sh`
Purpose: baseline version-script behavior for a shared object. Important symbols/config: script `ver_x { global: *; };`; version info should contain base node `c.so` and version node `ver_x`. Dependencies/integration: core version-node emission. Risks/study notes: simplest positive case.

## `sources/mold/test/version-script10.sh`
Purpose: tests bracket wildcard matching in version scripts. Important symbols/config: pattern `foo[12]` under `VER1`; `foo1` and `foo2` get `@@VER1`, `foo3` does not. Dependencies/integration: pattern engine regression. Risks/study notes: complements richer glob tests later.

## `sources/mold/test/version-script11.sh`
Purpose: checks local patterns can hide names even when `global: *` is present. Important symbols/config: script `VER_X1 { global: *; local: b*; };`; `foo` exported/versioned, `bar` and `baz` hidden. Dependencies/integration: precedence of local over broad global. Risks/study notes: small but semantic-rich.

## `sources/mold/test/version-script12.sh`
Purpose: tests precedence between `global: *`, explicit global wildcard, and later `local` patterns. Important symbols/config: globals `xyz` and `*foo_*`, locals `*foo*`; resulting dynsym keeps `xyz` and `foo_bar`, hides plain `foo`-like matches such as `foo123`. Dependencies/integration: pattern-precedence edge case. Risks/study notes: comments are absent, so output expectations define semantics.

## `sources/mold/test/version-script13.sh`
Purpose: verifies exact local name matches do not overmatch prefixes. Important symbols/config: script localizes `foo` only; `foobar` stays exported, `foo` is hidden. Dependencies/integration: exact vs glob behavior. Risks/study notes: important for intuitive script matching.

## `sources/mold/test/version-script14.sh`
Purpose: wildcard and character-class matching in `global` patterns with `local: *` default hide. Important symbols/config: same pattern as `dynamic-list3.sh`; only matching symbols become exported. Dependencies/integration: shared matcher with export/dynamic list facilities. Risks/study notes: compact reference for bracket syntax.

## `sources/mold/test/version-script15.sh`
Purpose: tests negated character-class syntax (`[^...]` and `[!...]`) in version scripts. Important symbols/config: only certain names like `azZ`, `czZ`, `azZ_`, `czZ_` should export. Dependencies/integration: parser and glob matcher edge semantics. Risks/study notes: escaping `]` inside negated classes is explicitly exercised.

## `sources/mold/test/version-script16.sh`
Purpose: checks `extern "C++"` patterns in version scripts can match C++ symbols. Important symbols/config: script exports any C++ symbol matching `*foo*`; object defines `foobar()`, which should appear in dynsym. Dependencies/integration: demangled C++ pattern matching in version scripts. Risks/study notes: even though object is compiled with `$CC`, symbol naming still matters.

## `sources/mold/test/version-script17.sh`
Purpose: tests version scripts applied to executables can hide globals, with and without `--undefined-version`. Important symbols/config: plain executable linked with DSO initially exports `foo`; script `{ local: *; global: xyz; };` plus `--undefined-version` hides it, and script `{ local: *; };` also hides it. Dependencies/integration: version-script-like symbol visibility control on executables. Risks/study notes: this is about export suppression, not DSO version nodes.

## `sources/mold/test/version-script18.sh`
Purpose: regression for version-script precedence with C++ demangled patterns involving template arguments from another namespace. Important symbols/config: script globally matches `*libalpha::*` but localizes `*libbeta*`; instantiated `libalpha::foo<libbeta::Bar>` should still export. Dependencies/integration: precedence between overlapping demangled patterns. Risks/study notes: subtle but realistic template-name case.

## `sources/mold/test/version-script19.sh`
Purpose: checks `local: extern "C++" { foo*; };` hides matching C++ symbols only. Important symbols/config: `foobar()` should be absent from dynsym while `baz()` remains global. Dependencies/integration: C++ local pattern matching. Risks/study notes: mirror image of export-oriented C++ tests.

## `sources/mold/test/version-script2.sh`
Purpose: tests multiple version nodes assigning symbols `foo`, `bar`, `baz` in one DSO and propagating those versions into an executable’s dynamic references. Important symbols/config: nodes `ver1`, `ver2`, `ver3`; consumer calls all three and final exe dynsym should record `foo@ver1`, `bar@ver2`, `baz@ver3`. Dependencies/integration: versioned undefined references in executables. Risks/study notes: strong end-to-end version propagation example.

## `sources/mold/test/version-script20.sh`
Purpose: verifies more specific later version-script node can override broader earlier glob for the same symbol. Important symbols/config: `VER1 { foo*; }; VER2 { foo_x; };`; `foo_x` gets `@@VER2`, others `@@VER1`. Dependencies/integration: version assignment precedence by specificity/order. Risks/study notes: pairs with the next test reversing order.

## `sources/mold/test/version-script21.sh`
Purpose: inverse precedence test with specific node first, broad glob second. Important symbols/config: `VER1 { foo_x; }; VER2 { foo*; };`; `foo_x` remains `@@VER1`, others `@@VER2`. Dependencies/integration: confirms first specific match sticks. Risks/study notes: together with previous file, clarifies rule ordering.

## `sources/mold/test/version-script22.sh`
Purpose: checks a more specific glob `foo*bar*` overrides broader `foo*`. Important symbols/config: `foo_bar` should end up `@@VER2`. Dependencies/integration: overlapping-glob precedence. Risks/study notes: concise edge case.

## `sources/mold/test/version-script23.sh`
Purpose: tests escaping `?` in version-script patterns. Important symbols/config: assembler exports symbol literally named `foo?`, script pattern `foo\?` under `VER1`; dynsym should show `foo?@@VER1`. Dependencies/integration: escape handling in matcher/parser. Risks/study notes: rare but good parser regression.

## `sources/mold/test/version-script3.sh`
Purpose: version-script glob matching with `*` and multiple nodes. Important symbols/config: `foo` gets `ver1` via `f*o`, `bar`/`baz` get `ver2` via `b*`. Dependencies/integration: another end-to-end versioned reference test through an executable. Risks/study notes: useful for seeing glob expansion beyond exact names.

## `sources/mold/test/version-script4.sh`
Purpose: tests `extern "C++"` exact-name selection in version scripts. Important symbols/config: C++ object defines global `bar` and namespace `foo::bar`; script exports only `foo::bar`, localizes others. Dependencies/integration: demangled exact-name matching. Risks/study notes: clear C vs C++ namespace disambiguation example.

## `sources/mold/test/version-script5.sh`
Purpose: checks `extern "C"` blocks in version scripts match unmangled symbols from C++ compilations. Important symbols/config: C++-compiled object defines `foo` and `main`; script exports only `foo`. Dependencies/integration: language-mode pattern scopes. Risks/study notes: useful when mixing C++ compilation with C ABI exports.

## `sources/mold/test/version-script6.sh`
Purpose: tests linking one versioned DSO into another versioned DSO with `--undefined-version`. Important symbols/config: `c.so` exports `foo@VER_X1` and `bar@VER_X2`, `f.so` defines `baz@@VER_Y2` and references the imported versions. Dependencies/integration: versioned imports preserved through secondary shared link. Risks/study notes: dense but practical multi-DSO versioning case.

## `sources/mold/test/version-script7.sh`
Purpose: checks that a version script with `VER_X1 { *; };` versions only defined symbols, not undefined imports. Important symbols/config: DSO defines `bar()` and references `foo`; dynsym should show plain `foo` and `bar@@VER_X1`. Dependencies/integration: undefined symbols must not be spuriously versioned. Risks/study notes: good semantic guard.

## `sources/mold/test/version-script8.sh`
Purpose: wildcard `?` matching in version scripts. Important symbols/config: `?oo` matches `foo`, `b?r` matches `bar`, while `baz` stays hidden due to `local: *`. Dependencies/integration: single-character glob behavior. Risks/study notes: another matcher coverage point.

## `sources/mold/test/version-script9.sh`
Purpose: ensures empty `extern "C++" {}` blocks in version scripts do not break ordinary symbol assignments. Important symbols/config: script `VER1 { extern "C++" {}; foo; };`; `foo` should get `@@VER1`. Dependencies/integration: parser robustness around empty language blocks. Risks/study notes: low-level syntax corner case.

## `sources/mold/test/version.sh`
Purpose: tests version-reporting CLI flags `-v`, `--version`, `-V`, and driver `-Wl,--version/-v`. Important symbols/config: outputs must mention mold and supported emulations like `elf_x86_64`, while `--v` should not be treated as unknown. Dependencies/integration: user-facing version/compatibility reporting. Risks/study notes: mixes direct linker and compiler-driver behaviors.

## `sources/mold/test/versioned-undef.sh`
Purpose: runtime test for calls to multiple versioned undefined symbols, including default-version fallback. Important symbols/config: DSO exports `foo@VER1`, `foo@VER2`, `foo@@VER3`, `bar@@VER3`; executable references each version explicitly and expects `1 2 3 3 4`. Dependencies/integration: versioned symbol binding in executable consumers. Risks/study notes: musl skipped because GNU symbol versioning support is incomplete.

## `sources/mold/test/visibility.sh`
Purpose: checks hidden archive symbols do not leak into a shared object’s dynsym. Important symbols/config: archive contains hidden `foo` and global `bar`; shared object built with consumer of `bar` should not export `foo`. Dependencies/integration: visibility filtering across archive extraction. Risks/study notes: simple ABI-surface control regression.

## `sources/mold/test/warn-common.sh`
Purpose: baseline warning emission for duplicate common symbols. Important symbols/config: duplicate common `foo`; default link must not warn, `-warn-common` must. Dependencies/integration: warning generation toggle. Risks/study notes: paired with fatal/suppression tests.

## `sources/mold/test/warn-once.sh`
Purpose: checks `--warn-once` deduplicates repeated unresolved-symbol warnings. Important symbols/config: two PIC objects both reference undefined `foo`; log under `--warn-unresolved-symbols,--warn-once` must contain exactly one matching line. Dependencies/integration: diagnostic deduplication feature. Risks/study notes: useful for large links with noisy missing symbols.

## `sources/mold/test/warn-symbol-type.sh`
Purpose: verifies linker warns on symbol type mismatch against libc-provided names. Important symbols/config: data symbol `times` collides with libc function `times`; shared link must emit `warning: symbol type mismatch: times`. Dependencies/integration: ABI sanity diagnostics. Risks/study notes: practical collision example.

## `sources/mold/test/warn-unresolved-symbols.sh`
Purpose: tests warning-only unresolved-symbol behavior and precedence with `--error-unresolved-symbols`. Important symbols/config: undefined `foo`; default link errors, `-warn-unresolved-symbols` prints warning, adding `--error-unresolved-symbols` suppresses the warning expectation because it becomes fatal. Dependencies/integration: unresolved diagnostic policy. Risks/study notes: complements the richer `unresolved-symbols.sh`.

## `sources/mold/test/weak-export-dso.sh`
Purpose: checks DSOs preserve weak undefined symbols in dynsym, regardless of `-z defs`. Important symbols/config: weak undefined `foo()` in shared object `b.so` and `c.so`; dynsym should show `WEAK DEFAULT UND foo`. Dependencies/integration: weak import/export semantics for DSOs. Risks/study notes: `-z defs` does not force resolution of weak refs.

## `sources/mold/test/weak-export-dso2.sh`
Purpose: verifies a DSO that weakly references a symbol already provided by another linked DSO still records it as weak undefined, not strongly resolved. Important symbols/config: `b.so` defines `foo`, `d.so` contains weak `foo` reference in `main`; `readelf` on `d.so` should still show weak undefined `foo`. Dependencies/integration: DSO-to-DSO weak binding semantics. Risks/study notes: dynamic loader remains free to resolve at runtime.

## `sources/mold/test/weak-export-exe.sh`
Purpose: checks executables do not export weak undefined symbols in dynsym by default. Important symbols/config: weak `foo()` in `main`; dynsym should omit it and runtime prints fallback `3`. Dependencies/integration: contrast with DSO weak-export behavior. Risks/study notes: important for executable ABI cleanliness.

## `sources/mold/test/weak-undef-dso.sh`
Purpose: runtime test for weak undefined calls inside a DSO, with and without a provider from the executable. Important symbols/config: `bar()` calls weak `foo` or returns `-1`; first exe prints `bar=-1`, second with `foo()` defined prints `bar=5`. Dependencies/integration: dynamic weak binding. Risks/study notes: clear demonstration of weak runtime resolution.

## `sources/mold/test/weak-undef.sh`
Purpose: baseline weak undefined behavior in PIE and non-PIE executables. Important symbols/config: weak `foo()` in two mains, optional provider object `c.o`; outputs should be `-1` without provider and `2` with provider. Dependencies/integration: executable weak binding semantics. Risks/study notes: covers both PIC and non-PIC codegen.

## `sources/mold/test/weak-undef2.sh`
Purpose: checks a weak undefined reference in one object does not suppress a strong undefined error in another. Important symbols/config: `a.o` weakly references `foo`, `b.o` strongly references it via `bar()`; final link must still fail on undefined `foo`. Dependencies/integration: symbol resolution should consider strongest need. Risks/study notes: easy bug source if weak refs are mishandled globally.

## `sources/mold/test/weak-undef4.sh`
Purpose: tests archive extraction behavior with weak refs: a strong reference elsewhere should pull archive members, but a lone weak ref should not. Important symbols/config: `exe1` includes `a.o` calling `bar()` plus weak `foo`, archive provides `foo` and `bar`; `exe2` has only weak `foo`; outputs are `2` and `-1`. Dependencies/integration: weak refs do not root archive extraction. Risks/study notes: very instructive archive-resolution case.

## `sources/mold/test/weak-undef5.sh`
Purpose: checks `--as-needed` still retains a DSO if it can satisfy a weak undefined function used at runtime. Important symbols/config: weak `foo()` in executable, shared `libfoobar.so` defines `foo`; final executable must keep `NEEDED libfoobar` and print `2`. Dependencies/integration: as-needed handling of weak refs. Risks/study notes: subtle because weak refs are often treated as optional.

## `sources/mold/test/whole-archive.sh`
Purpose: baseline `--whole-archive` behavior on a static archive in a freestanding link. Important symbols/config: archive has `fn1/fn2`; ordinary link omits both, `--whole-archive` includes both, then `--no-whole-archive` before archive reverts to omission. Dependencies/integration: archive extraction policy and state toggling. Risks/study notes: classic linker semantics.

## `sources/mold/test/wrap-lto.sh`
Purpose: tests `-wrap` with LTO objects, including `__wrap_foo` and `__real_foo`. Important symbols/config: shared `a.so` defines `foo`, LTO object `b.o` defines `__wrap_foo`, `c.o` calls `__real_foo`; outputs should be `foo`, `wrap_foo`, and `foo` across variants. Dependencies/integration: symbol wrapping through LTO plugin. Risks/study notes: important because wrapping can interact badly with optimization/internalization.

## `sources/mold/test/wrap.sh`
Purpose: non-LTO baseline for `-wrap`. Important symbols/config: same `foo`/`__wrap_foo`/`__real_foo` structure as LTO test; outputs validate default, wrapped, and real-call paths. Dependencies/integration: core symbol wrapping semantics. Risks/study notes: direct comparison point for `wrap-lto.sh`.

## `sources/mold/test/z-cet-report.sh`
Purpose: checks `-z cet-report=warning|error` diagnostics for missing x86 CET GNU properties. Important symbols/config: bare `main` assembler object lacks IBT/SHSTK notes; warning mode logs both missing properties, error mode fails. Dependencies/integration: security-note validation. Risks/study notes: x86-specific hardening feature.

## `sources/mold/test/z-defs.sh`
Purpose: tests `-z defs`/`-no-undefined` enforcement for shared objects, and interaction with `--warn-unresolved-symbols`. Important symbols/config: DSO `a.o` defines `bar()` calling undefined `foo`; default and `-z undefs` succeed, `-z defs` and `-no-undefined` fail, warning mode under `-z defs` emits warning text. Dependencies/integration: core shared-link unresolved policy. Risks/study notes: one of the primary DSO policy tests.

## `sources/mold/test/z-dynamic-undefined-weak-exe.sh`
Purpose: checks `-z dynamic-undefined-weak` causes weak undefined symbols in executables to appear in dynsym. Important symbols/config: weak `fn()` in PIE executable; default dynsym omits it, flagged link includes it. Dependencies/integration: executable weak export policy toggle. Risks/study notes: complements DSO variants.

## `sources/mold/test/z-dynamic-undefined-weak.sh`
Purpose: tests how `-z dynamic-undefined-weak` and `-z nodynamic-undefined-weak` affect a DSO’s ability to bind weak undefined refs at runtime. Important symbols/config: `bar()` weakly references `foo`; when linked against executable defining `foo`, outputs should be `1` for default/dynamic modes and `0` for nodynamic. Dependencies/integration: runtime consequence of exporting weak undef dynsyms. Risks/study notes: concise, behaviorally rich test.

## `sources/mold/test/z-dynamic-undefined-weak2.sh`
Purpose: tests `-z dynamic-undefined-weak` on non-PIE code referencing weak undefined data by address. Important symbols/config: program prints `&foo`; if link succeeds it should be `(nil)`, otherwise error should suggest recompiling with `-fPIE`/`-fPIC`. Dependencies/integration: target/toolchain dependent edge case. Risks/study notes: acknowledges variability by accepting either correct runtime or expected link failure.

## `sources/mold/test/z-max-page-size.sh`
Purpose: validates `-z max-page-size` via both comma and concatenated spellings, with and without separate-loadable-segments. Important symbols/config: page sizes `65536` and `1048576`; program headers must show matching alignment. Dependencies/integration: segment alignment/layout control. Risks/study notes: complements simpler large-page runtime tests.

## `sources/mold/test/z-nodefaultlib.sh`
Purpose: checks `-z nodefaultlib` sets the `NODEFLIB` dynamic flag. Important symbols/config: hello-world executable, `readelf --dynamic` must show `Flags:.*NODEFLIB`. Dependencies/integration: metadata-only hardening/loader-policy flag. Risks/study notes: no runtime behavior asserted.

## `sources/mold/test/z-nodump.sh`
Purpose: verifies `-z nodump` sets the `NODUMP` dynamic flag on DSOs. Important symbols/config: baseline shared object lacks flag; flagged build includes it. Dependencies/integration: metadata toggle coverage. Risks/study notes: small but loader-policy relevant.

## `sources/mold/test/z-now.sh`
Purpose: smoke test for eager binding with `-z now`. Important symbols/config: executable calls `printf`/`puts` and runs successfully. Dependencies/integration: basic DF_BIND_NOW support. Risks/study notes: runtime-only, no direct metadata check.

## `sources/mold/test/z-origin.sh`
Purpose: checks `-z origin` sets ORIGIN-related flags. Important symbols/config: executable dynamic section must show `(FLAGS) ORIGIN` and `Flags:.*ORIGIN`. Dependencies/integration: loader flag emission. Risks/study notes: metadata-only.

## `sources/mold/test/z-pack-relative-relocs.sh`
Purpose: checks standard RELR packed relative relocations. Important symbols/config: system-link control may skip if unsupported; mold-linked PIE must run and dynamic section contain `RELR`, `RELRSZ`, `RELRENT`. Dependencies/integration: modern relocation compression ABI. Risks/study notes: counterpart to Android-specific packed-reloc tests.

## `sources/mold/test/z-rodynamic.sh`
Purpose: verifies `-z rodynamic` makes `.dynamic` read-only in section flags. Important symbols/config: default executable shows `.dynamic ... WA`, flagged build shows `.dynamic ... A`. Dependencies/integration: section-permission hardening. Risks/study notes: section flags, not program headers, are inspected.

## `sources/mold/test/z-sectionheader.sh`
Purpose: checks `-z nosectionheader` produces runnable output with stripped section-header table. Important symbols/config: hello-world executable should run; ELF header must report section-header size `0`. Dependencies/integration: ELF output minimization. Risks/study notes: binary-tooling relevance is high because many tools assume section headers exist.

## `sources/mold/test/z-separate-code.sh`
Purpose: tests separate-code/load-segment layout modes. Important symbols/config: executables linked with `-z separate-loadable-segments`, `-z separate-code`, and `-z noseparate-code`; all must run. Dependencies/integration: segment layout policy. Risks/study notes: musl is skipped for `noseparate-code` compatibility reasons.

## `sources/mold/test/z-stack-size.sh`
Purpose: verifies `-z stack-size=...` sets GNU_STACK size. Important symbols/config: executable’s `GNU_STACK` program header must show `0x900000 RW`. Dependencies/integration: stack segment metadata. Risks/study notes: does not inspect runtime RLIMIT behavior, only ELF header contents.

## `sources/mold/test/z-start-stop-visibility.sh`
Purpose: checks `-z start-stop-visibility=` controls export visibility of synthetic `__start_hello/__stop_hello` symbols. Important symbols/config: default and `hidden` builds should omit them from dynsym; `protected` build should include them. Dependencies/integration: synthetic symbol ABI surface control. Risks/study notes: section name `hello` is chosen to trigger start/stop generation.

## `sources/mold/test/zero-to-bss.sh`
Purpose: tests `--zero-to-bss` converts zero-initialized custom sections to `NOBITS` while leaving const data as `PROGBITS`. Important symbols/config: `.zero` array and `.const` const array; first build shows both PROGBITS, second converts only `.zero` and still runs. Dependencies/integration: space-saving output transformation. Risks/study notes: skipped on FreeBSD.

## `sources/mold/third-party/blake3/.cargo/config.toml`
Purpose: Cargo target-specific config for WASI tests. Important symbols/config: for `target.wasm32-wasip1`, `runner = "wasmtime"`. Dependencies/integration: lets `cargo test --target wasm32-wasip1` execute through Wasmtime in CI and local workflows. Risks/study notes: hardcodes runner availability; missing `wasmtime` would break target execution.

## `sources/mold/third-party/blake3/.github/workflows/build_b3sum.py`
Purpose: CI helper that builds `b3sum` for a target and renames the produced binary to platform-specific upload names. Important symbols/config: `ROOT`, `RUST_TARGET`, platform-based `original_exe_name`/`new_exe_name`, `cargo build --target ... --release`, and GitHub Actions `::set-output name=bin_path::...`. Dependencies/integration: used by tag-release workflow to produce release assets. Risks/study notes: uses deprecated `set-output` syntax and assumes only Windows/Darwin/Linux host platforms.

## `sources/mold/third-party/blake3/.github/workflows/ci.yml`
Purpose: main BLAKE3 CI matrix covering Rust library tests, `b3sum`, cross targets, WASM, C/CMake builds, MSRV, Miri, TBB bindings, and release-adjacent build sanity. Important symbols/config: global env `BLAKE3_CI`, `RUSTFLAGS=-D warnings`; extensive feature matrices (`rayon`, `mmap`, `pure`, `prefer_intrinsics`, `no_avx*`, `no_sse*`, `neon`, split stdlibs/toolchains) and many platform-specific jobs. Dependencies/integration: defines the project’s supported feature/target surface and exercises both Rust and C bindings. Risks/study notes: this is the authoritative compatibility map visible in the prompt; it also reveals undocumented/testing-only features are heavily relied on in CI.

## `sources/mold/third-party/blake3/.github/workflows/tag.yml`
Purpose: release workflow that publishes `b3sum` binaries on tag pushes. Important symbols/config: matrix over Linux/macOS/Windows with specific Rust targets, Python setup, optional `musl-tools`, then `build_b3sum.py` and `upload_github_release_asset.py`. Dependencies/integration: ties build helper and upload helper into GitHub Releases. Risks/study notes: release artifacts are named by host platform logic in the Python helper, not by Rust target alone.

## `sources/mold/third-party/blake3/.github/workflows/upload_github_release_asset.py`
Purpose: GitHub release asset uploader with retry and cleanup logic for flaky uploads. Important symbols/config: environment `GITHUB_TOKEN`, `GITHUB_TAG`, `GITHUB_REPOSITORY`; `RETRIES = 10`; creates release if absent, then retries `release.upload_asset(asset_path)` and deletes partially uploaded assets on failure. Dependencies/integration: used by tag workflow to make binary publishing resilient. Risks/study notes: comments document a real GitHub API flake where failed uploads can still leave hidden duplicate assets.

## `sources/mold/third-party/blake3/Cargo.toml`
Purpose: crate manifest for the core `blake3` library. Important symbols/config: package version `1.8.2`; public features include `std`, `neon`, `wasm32_simd`, `rayon`, `mmap`, `zeroize`, `traits-preview`, and internal/testing features like `pure`, `prefer_intrinsics`, `no_sse*`, `no_avx*`, `no_neon`; dependencies include `arrayref`, `arrayvec`, `constant_time_eq`, optional `digest`, `memmap2`, `rayon-core`, `serde`, `zeroize`, and build-dependency `cc`. Dependencies/integration: central feature surface used by the Rust library, `b3sum`, and CI matrix. Risks/study notes: comments explicitly separate stable public features from unstable/internal testing knobs; that distinction matters when reasoning about compatibility.

## `sources/mold/third-party/blake3/b3sum/Cargo.lock`
Purpose: lockfile for the `b3sum` binary crate. Important symbols/config: pins CLI/runtime deps such as `clap 4.5.37`, `anyhow 1.0.98`, `rayon-core 1.12.1`, `wild`, plus the local `blake3 1.8.2`. Dependencies/integration: ensures reproducible builds for the CLI tool and indirectly documents the exact dependency graph used in release/testing contexts. Risks/study notes: host/target support crates like `windows-sys`, `wasi`, `rustix` show the binary’s portability surface.

## `sources/mold/third-party/blake3/b3sum/Cargo.toml`
Purpose: manifest for the `b3sum` CLI. Important symbols/config: version `1.8.2`; local path dependency on `blake3` with features `mmap` and `rayon`; CLI deps `anyhow`, `clap` with `derive`/`wrap_help`, `hex`, `rayon-core`, `wild`; feature pass-throughs `neon`, `prefer_intrinsics`, `pure`. Dependencies/integration: this crate is the command-line front end packaged by the release workflows. Risks/study notes: CLI always enables mmap+rayon support from the library unless built `--no-default-features` in tests.

## `sources/mold/third-party/blake3/b3sum/src/main.rs`
Purpose: full `b3sum` CLI implementation for hashing files/stdin and verifying checksum files. Important symbols/config: `Inner` derives `clap::Parser` with modes `--keyed`, `--derive-key`, `--length`, `--seek`, `--num-threads`, `--no-mmap`, `--raw`, `--tag`, `--check`, `--quiet`; `Args` wraps parsed state and constructs a base `blake3::Hasher`; `hash_path` chooses stdin, plain file IO, or `update_mmap_rayon`; output paths are `write_hex_output` and `write_raw_output`; checksum verification uses `parse_check_line`, `split_untagged_check_line`, `split_tagged_check_line`, `unescape`, `check_for_invalid_characters`, `check_one_line`, and `check_one_checkfile`; `main` builds a Rayon thread pool and exits with status based on `files_failed`. Dependencies/integration: depends on `anyhow` for error handling, `clap` for CLI parsing, `rayon-core` for thread-pool control, `wild` for Windows glob expansion, and the local `blake3` crate for hashing/XOF/TLS-like mmap helpers. Risks/study notes: security-sensitive parsing intentionally prefers false negatives over false positives in `--check` mode, forbidding ambiguous paths (`\0`, replacement char, Windows backslashes after unescaping); raw mode is single-input only; keyed mode consumes stdin for the key and forbids `-` file inputs.
