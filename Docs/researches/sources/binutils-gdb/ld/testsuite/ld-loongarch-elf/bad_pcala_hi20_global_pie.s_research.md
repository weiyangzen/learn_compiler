# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/bad_pcala_hi20_global_pie.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26681.s`
Purpose: ELF note/section-link test with `_start`, `.unused1`, and `.gnu.note1`; dependency is the linker’s handling of SHT_NOTE plus SHF_LINK_ORDER-style section association to `.unused1`. Integration role is a minimal reproducer for note retention/discard logic; risk/study point is how orphaned executable sections and linked note sections interact during GC or section ordering.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26907.s`
Purpose: tiny object with `.text`, `.data`, and explicit `%nobits` `.bss`; symbols are `_start` plus anonymous 64-bit data words. It exercises ELF section-type/segment creation for empty BSS-like input; study the distinction between allocatable initialized data and trailing NOBITS sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26936a.s`
Purpose: defines hidden thunk `__x86.get_pc_thunk.bx` in legacy `.gnu.linkonce.t.*`; key attributes are global+hidden+function. It is a COMDAT/linkonce dedup input for x86 thunk folding; risk is mismatched legacy linkonce vs modern section-group handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26936b.s`
Purpose: main text object exporting many entry aliases plus a COMDAT thunk section `.text.__x86.get_pc_thunk.bx`. Depends on linker coalescing of duplicate startup names and COMDAT selection; study how this interacts with companion thunk definitions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26936c.s`
Purpose: second COMDAT definition of `__x86.get_pc_thunk.bx` in `.text.__x86.get_pc_thunk.bx`; same signature as the copy in `pr26936b.s`. Integration role is duplicate COMDAT candidate input; risk is wrong winner selection or duplicate symbol diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26978a.s`
Purpose: weak symbol-versioning case where `foo` is assigned default version `foo@@@v1`; symbol body is a 128-bit `.octa`. It targets assembler/linker parsing of triple-`@` default-version syntax on weak definitions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26978b.s`
Purpose: companion versioned definition using `foo_v1` aliased to non-default `foo@v1`. Together with `pr26978a.s`, it tests symbol version table construction and default/non-default coexistence.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26979a.s`
Purpose: protected data-symbol relocation case: `.protected foo`, then `.dc.a foo` in `.data`. It checks whether protected self-references are resolved locally instead of through dynamic indirection.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26979b.s`
Purpose: protected versioned symbol input where `foo_v1` is exposed as `foo@v1` and referenced from `.data`. Study point is combined handling of `STV_PROTECTED` and versioned aliases in relocations.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26979c.s`
Purpose: defines default-version symbol `foo@@@v1` without body content. It exists to complete the symbol-version set used by the companion protected-reference tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27128.s`
Purpose: defines `foo` and mangled `_Zrm1XS_`, then applies `.symver ... ,remove` to each default version. It exercises versioned-definition emission where the base symbol should be removed from the public table after version alias creation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27259.s`
Purpose: two `.stack_sizes` sections keyed to labels `live` and `dead`, plus a note referencing `live` and a tiny `_start`. It tests whether link-order/uniqued metadata tied to live code survives while dead metadata is discarded.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27590.s`
Purpose: split `.gnu.debuglto_.debug_macro` sections, one plain and one COMDAT `wm4`; the first points at the second via `.dc.a`. Role is LTO debug-section merging/relocation coverage; risk is broken COMDAT dedup in debug-only sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27825-1a.s`
Purpose: exports `_start` and defines local aliases `bar`, `bar.1`, `bar.2` at the same address. It is a symbol-table/local-label collision test, especially around dotted suffix names.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27825-1b.s`
Purpose: companion object defining the same `bar`/`bar.1`/`bar.2` labels without `_start`. Integration role is duplicate-symbol conflict coverage between local/global-like assembler names.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27825-2a.s`
Purpose: exports `_start` and `bar` in `.text`. It is a simpler baseline for symbol-name collision tests with companion inputs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27825-2b.s`
Purpose: second plain `bar` definition without `_start`. It pairs with `pr27825-2a.s` to drive duplicate-definition behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr27825-2c.s`
Purpose: separate object defining only dotted labels `bar.1` and `bar.2`. Study point is whether dotted labels are treated as independent user symbols during duplicate checks.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr28158-1.c`
Purpose: single global data definition `int foo = 0;`. It supplies a non-TLS/non-function symbol for relocation-model tests driven by companion assembly.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr28158-2.S`
Purpose: startup-like `main` reading external `foo` via RIP-relative access on x86-64 or absolute on 32-bit. It tests how the linker resolves a plain global data reference under target-specific code models.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr28348a.c`
Purpose: weak function definition `foo`. It is the weak provider half of a versioning/override scenario.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr28348b.c`
Purpose: strong `foo` plus `asm(".symver foo,foo@VERS_2.0")`, creating a versioned alias. Integration role is to test weak-vs-versioned resolution order.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr28348c.c`
Purpose: calls external `foo` from `main`. It is the runtime probe for whichever weak/versioned definition the linker binds.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr28597.s`
Purpose: simple function `foo` that jumps to `bar@PLT`. It isolates PLT relocation generation for a tail call.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29072-a.s`
Purpose: minimal `main` plus `.note.GNU-stack` marked executable (`"x"`). It tests PT_GNU_STACK propagation from input notes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29072-b.s`
Purpose: plain function `foo` with no stack note. It likely combines with `pr29072-a.s` to see whether executable-stack demand wins.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29259.s`
Purpose: one root data label `.L1` referenced from four separately aligned data sections. It stresses section layout/alignment and repeated relocations to a section-start symbol.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29377a.c`
Purpose: protected-visibility function `foo`. It is the provider side for testing address-taking of protected functions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29377b.c`
Purpose: stores `foo` into function pointer `foo_p` in `main`. The key question is whether `&foo` resolves locally for protected visibility without PLT indirection.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29435.s`
Purpose: aligns `foo` to `0x8000` then emits one byte. It is a large-alignment/orphan-placement stress case for linker layout and segment padding.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29655a.c`
Purpose: hidden implementation `fun`, public alias `fun_public`, and callback identity check in `call_callback`. It tests whether aliasing and visibility preserve function-pointer equality at runtime.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29655b.c`
Purpose: PIC-only driver calling `fun_public` directly and through `call_callback`. Dependency is `-fPIC`; role is to expose any PLT/canonical-function-pointer mismatch.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr29797.c`
Purpose: local `ifunc` definition `foo` resolved by `resolve_foo` to `foo_impl`, then called from `main`. It tests static/local IFUNC dispatch and ordinary call lowering in the executable.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr30508.s`
Purpose: exports multiple conventional entry symbols, emits a word in `.text`, then another in executable section `.foo`. It is a section-to-segment/orphan handling baseline with many canonical start names.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr30791a.s`
Purpose: functions `a`/`b` each emit addresses into `__patchable_function_entries` tied to labels in separate text sections. It targets linker treatment of patchable-function metadata across split input sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr30791b.s`
Purpose: companion object for `c`/`d` mirroring the patchable-function pattern from `pr30791a.s`. Together they stress merging/order of patchable entry sections across files.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr30791c.s`
Purpose: same metadata pattern as `pr30791a.s` but all in the default `.text`. It serves as a control for section-splitting effects.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr30791d.s`
Purpose: second default-`.text` patchable-entry object for `c`/`d`. It completes the control pair for comparison against split-section behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr31482a-no-lto.c`
Purpose: `main` calls external `foo`. It is a no-LTO driver for function-resolution/whole-program optimization regression coverage.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr31482b-no-lto.c`
Purpose: defines `func` and `bar`, with `bar` calling `func`. It supplies extra callable bodies to test section GC or symbol interposition without LTO.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr31482c-no-lto.c`
Purpose: overrides `abort` to print `PASS` and exit, and defines `foo` to call it. This makes runtime binding observable without crashing.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr31482d-no-lto.c`
Purpose: alternate provider defining `func` and `foo` as empty bodies. It is the competing object for link-order/GC behavior in the same scenario.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr32341.s`
Purpose: multi-section skeleton with entry symbols, `.rodata`, `.bss`, ABI note, compiler ident, and GNU-stack note. It is a compact regression case for ELF section/program-header synthesis and note retention.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr32690.h`
Purpose: shared declarations for large aligned data, many functions, and three integer vars. Important config is `struct data1` aligned to 128 and large object sizes, which drive segment/alignment layout tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr32690a.c`
Purpose: large driver touching `d1`, `d2`, `c1`, `var0..2`, calling `func0`..`func421`, and printing `PASS` only if expected values and `argv[0]` match one of four `PT_*` names. It depends on `pr32690.h` and companion definitions; study point is stress on symbol table, relocation count, and segment naming/runtime invocation by different linked images.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr32690b.c`
Purpose: defines the huge data objects and empty `func0`..`func421` bodies referenced by `pr32690a.c`. Integration role is bulk symbol/provider input stressing layout, alignment, and large symbol tables.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr33291a.s`
Purpose: mergeable constant object `foo` in `.rodata.cst8,"aM"` with entity size 8. It tests linker handling of SHF_MERGE constant sections with symbolized objects.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr33291b.s`
Purpose: mergeable one-byte constant object `bar` in `.rodata.cst1,"aM"`. It pairs with `pr33291a.s` to exercise differing merge granularities.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr33409a.c`
Purpose: returns weak alias `array` from `foo`, calls `bar`, then prints `p[0]`. It tests whether a weak alias to an array object remains valid across call boundaries and symbol references.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr33409b.c`
Purpose: defines backing array `__array = {"PASS", NULL}` and weak alias `array`. Key dependency is GCC alias support for objects; risk is incorrect alias binding or copy relocation behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr33409c.c`
Purpose: trivial `bar` definition. It exists so the main test includes another TU and call edge while preserving the alias pointer.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr33599.map`
Purpose: version script exporting `foo` and `bar` in `VERS_1`, localizing everything else. It drives the version resolution expectations of the companion assembly.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr33599.s`
Purpose: mutually referring objects `foo`/`bar` with base aliases versioned via `.symver foo_base,foo@` and `bar_base,bar@@`. It tests circular versioned data references under a version script; risk is malformed default/base version bookkeeping.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr349-1.s`
Purpose: creates executable allocatable section `.abcxyz`. It is half of a same-name/different-flags section merge test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr349-2.s`
Purpose: creates non-alloc/non-exec `.abcxyz` with the same name. Study point is how ld diagnoses or reconciles incompatible section flags across inputs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr9676-1.c`
Purpose: weak `foo` in `.gnu.linkonce.t.1`, plus `bar` calling external `foo2`. It tests hidden/weak linkonce dedup semantics with inter-TU calls.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr9676-2.c`
Purpose: hidden weak `foo` in the same linkonce section and strong `foo2`. It supplies the alternate body/visibility that should affect coalescing and relocation model.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr9676-3.c`
Purpose: third independent weak `foo` in the same linkonce section. It increases duplicate-definition pressure for the test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr9676-4.c`
Purpose: calls `foo()` then returns `bar()`. It is the runtime/user-facing root ensuring both the coalesced weak symbol and `bar` remain referenced.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr9679-1.c`
Purpose: plain strong `foo`. It is the baseline provider for a hidden-weak/self-call comparison.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr9679-2.c`
Purpose: hidden weak `foo` plus `bar()` returning `foo()`. It checks whether hidden weak definitions can satisfy local calls without dynamic indirection.

## `sources/binutils-gdb/ld/testsuite/ld-elf/preinit.c`
Purpose: defines three preinit callbacks in `.preinit_array` and a no-op `main`. It depends on loader startup order; study how ld preserves preinit array layout/alignment in the final ELF.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-1_needed-1.s`
Purpose: emits `.note.gnu.property` with property type `0xb0008000` and payload `0x3`. It is raw-property input for merge/validation logic, especially “needed” style AND-mask semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-and-1.s`
Purpose: GNU property note with type `0xb0007fff` and value `0x3`. It serves as one operand in AND-style property merging.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-and-2.s`
Purpose: same AND-merge property type but value `0x101`. Role is second merge operand with partially overlapping bits.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-and-3.s`
Purpose: same property type with value `0x1001`. It broadens merge coverage for higher-bit combinations.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-and-empty.s`
Purpose: same AND-merge property type with zero payload. It checks empty/zero-value behavior in merge reduction.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-or-1.s`
Purpose: GNU property note of OR-merge type `0xb000ffff` with value `0x3`. It supplies one operand for OR aggregation tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-or-2.s`
Purpose: same OR-merge property type with value `0x101`. It is another operand for combined-bit accumulation checks.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-or-3.s`
Purpose: same OR-merge property type with value `0x1001`. It tests propagation of higher bits in OR merges.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-or-empty.s`
Purpose: zero-valued OR property operand. Study point is whether empty contributors are ignored cleanly.

## `sources/binutils-gdb/ld/testsuite/ld-elf/property-seal-1.s`
Purpose: emits a GNU property note with property type `3` and zero-length payload. It targets validation/serialization of flag-like zero-sized properties.

## `sources/binutils-gdb/ld/testsuite/ld-elf/provide-hidden-1.s`
Purpose: defines global `foo` and a self-pointer in `.data`. It is baseline input for linker-script `PROVIDE_HIDDEN` interactions with real definitions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/provide-hidden-2.s`
Purpose: same as above but marks `foo` `.internal`. It tests internal visibility effects on provided/hidden symbol creation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/provide-hidden-3.s`
Purpose: defines `bar` referring to undefined `foo`. This drives linker-script synthesis of `foo` when only references exist.

## `sources/binutils-gdb/ld/testsuite/ld-elf/provide-hidden-4.s`
Purpose: like `provide-hidden-3.s` but declares `.internal foo` before use. Study point is whether visibility on an undefined referenced symbol affects provided-hidden semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/rdynamic-1.c`
Purpose: defines function `rdynamic` and trivial `main`. It is a minimal source for checking `-rdynamic` export behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/rel.c`
Purpose: section `auto` pointer plus `eight()` using linker-generated `__start_auto`/`__stop_auto` to count elements. It tests synthesized start/stop symbols and relocations into custom sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/relmain.c`
Purpose: returns `eight() - 8` from `main`; success means section arithmetic resolved as expected. It is the runtime probe for `rel.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/reloc-discard.s`
Purpose: data relocation against undefined `foo` with no symbol definition. It is likely used to test relocation cleanup when the containing section is discarded.

## `sources/binutils-gdb/ld/testsuite/ld-elf/relro1.s`
Purpose: emits `.text`, `.data`, and `.data.rel.ro` with common start symbols. It is a compact RELRO segment construction test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/relro2.s`
Purpose: function `x` tail-jumps to `foo@PLT`. It adds a dynamic relocation/call edge to the RELRO scenario.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain1.s`
Purpose: comprehensive SHF_GNU_RETAIN matrix across BSS/data/text/global/local/section-local names, plus discardable peers and `_start`. It directly tests ld GC retention rules, explicit discard overrides, and interaction with local section symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain2.map`
Purpose: expected-map regex proving even retained `.text.fnretain1` can be explicitly discarded by script rules. Study point is precedence: linker-script discards beat SHF_GNU_RETAIN.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain3.s`
Purpose: retained data section `bar` points at non-retained function `foo`. It tests retention closure through relocations: keeping a retained section should keep its referenced section live.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain4.s`
Purpose: retained orphan section `.orphaned_section` plus `_start`. It checks that SHF_GNU_RETAIN prevents GC even when no linker-script pattern matches the section.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain5.map`
Purpose: expected map snippet ensuring `libretain5.a` was actually loaded. It guards against false positives in the archive-retention test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain5lib.s`
Purpose: retained function `foo` in archive member contains undefined reference `undefined_sym`. If ld wrongly pulls retained sections from an unused archive member, link should fail; this file detects that.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain5main.s`
Purpose: only `_start`; no references into the archive. It is the consumer side proving SHF_GNU_RETAIN alone must not force archive extraction.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain6lib.s`
Purpose: archive member with normal `bar`, retained `retain_from_lib`, and discardable `discard_from_lib`. It supports testing whether a retained main-program section can pull only needed definitions from an archive.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain6main.s`
Purpose: retained data `retained_var` references undefined `bar`, plus `_start`. It checks that archive extraction still follows relocation needs from retained live sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain7.s`
Purpose: places `_start` in retained `.text,"axR"`. It is a minimal root test for start-section retention and flag propagation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/sec-to-seg1.s`
Purpose: `.rodata` with two strings. It is one half of section-to-segment packing/alignment tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/sec-to-seg2.s`
Purpose: second `.rodata` input with four strings. Combined with `sec-to-seg1.s`, it stresses rodata concatenation and segment mapping.

## `sources/binutils-gdb/ld/testsuite/ld-elf/seg.s`
Purpose: emits executable sections `boot`, `reset`, and `.text` with known words. It is a simple segment-mapping fixture for custom section-to-segment placement.

## `sources/binutils-gdb/ld/testsuite/ld-elf/simple.s`
Purpose: smallest `.text` and `.data` example. It serves as a baseline ELF link input.

## `sources/binutils-gdb/ld/testsuite/ld-elf/size-1.s`
Purpose: contains text/data/bss plus TLS `.tdata`/`.tbss` of known sizes. It is a size-accounting test for ordinary and TLS segments.

## `sources/binutils-gdb/ld/testsuite/ld-elf/size-2.s`
Purpose: smaller text and TLS-only payload with GNU-stack note. It pairs with `size-1.s` for aggregate size calculations.

## `sources/binutils-gdb/ld/testsuite/ld-elf/sizeof.s`
Purpose: custom section `scnfoo` and object `bar` storing `__stop_scnfoo` plus assembler `.sizeof.(scnfoo)`. It tests linker-provided section boundary symbols against built-in section-size pseudo-ops.

## `sources/binutils-gdb/ld/testsuite/ld-elf/stack.s`
Purpose: minimal entry aliases `start`/`_start` in `.text`. It is a baseline for stack-related linker-script or note tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/start.s`
Purpose: canonical entry aliases `start`, `_start`, `__start`, `main`, `_main` at one address. It exists to satisfy target-specific start-symbol discovery paths.

## `sources/binutils-gdb/ld/testsuite/ld-elf/startof.s`
Purpose: same as `sizeof.s` but stores `__start_scnfoo` and `.startof.(scnfoo)`. It validates section start pseudo-ops against linker-generated boundary symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/strtab.s`
Purpose: defines many similarly prefixed globals `x`..`xxxxxx`. It is a string-table layout/dedup regression case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/symbol1ref.s`
Purpose: data relocation to `symbol1`. It consumes the companion warning symbol.

## `sources/binutils-gdb/ld/testsuite/ld-elf/symbol1w.s`
Purpose: function `symbol1` plus `.gnu.warning.symbol1` string. It tests ld’s special warning-section emission when `symbol1` is referenced.

## `sources/binutils-gdb/ld/testsuite/ld-elf/symbol2ref.s`
Purpose: data relocation to `Foo`. It is the consumer side for generic `.gnu.warning` object-symbol warnings.

## `sources/binutils-gdb/ld/testsuite/ld-elf/symbol2w.s`
Purpose: object `Foo` stored inside `.gnu.warning`. Unlike `symbol1w.s`, the warning carrier is itself a normal object symbol, testing alternate warning-section form.

## `sources/binutils-gdb/ld/testsuite/ld-elf/symbol3.s`
Purpose: common symbol `badsym`, with HPUX syntax variant support. It is baseline data for warning/common-symbol handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/symbol3w.s`
Purpose: relocates to `badsym` and defines `.gnu.warning.badsym`. Integration role is common-symbol warning emission coverage.

## `sources/binutils-gdb/ld/testsuite/ld-elf/symbolic-func.s`
Purpose: function `fun` and pointer `fun_ptr` in `.data.rel.ro` initialized to `fun`. It tests symbolic/local resolution of function-address relocations in read-only-after-relocation data.

## `sources/binutils-gdb/ld/testsuite/ld-elf/table.s`
Purpose: empty `.gcc_except_table` section. It is a corner case for empty allocatable exception metadata.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tbss.s`
Purpose: large aligned `.bss` and `.tbss` objects `bss`/`tbss`. It checks TLS BSS placement and alignment relative to normal BSS.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tbss1.s`
Purpose: startup symbols plus both `.bss` and large `.tbss`. It makes the object linkable as an executable while exercising PT_TLS sizing.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tbss2.s`
Purpose: startup symbols plus one-byte `.tbss`. It is a minimal TLS BSS size/alignment case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tbss3.s`
Purpose: startup symbols plus 1024-byte aligned unnamed-local `.tbss`. It targets location/alignment of anonymous TLS sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tbss4.s`
Purpose: writable `.gcc_except_table`, aligned `.tbss`, data byte, and `_start`; comments explain it is crafted so PT_TLS and neighboring PT_LOAD alignment can shift `.tbss`. It is a nuanced segment-layout regression for TLS placement.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tdata1.s`
Purpose: startup symbols plus large `.data` and large `.tdata`. It is the initialized-data counterpart to the TBSS sizing tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tdata2.s`
Purpose: startup symbols plus one-byte `.tdata`. It checks minimal initialized TLS layout.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tdata3.s`
Purpose: startup symbols plus `.tdata` and aligned `.tbss`. It tests combined initialized/uninitialized TLS packing.

## `sources/binutils-gdb/ld/testsuite/ld-elf/textrel.map`
Purpose: expected warning regex for “dynamic relocation in read-only section”. It validates that the linker reports textrels.

## `sources/binutils-gdb/ld/testsuite/ld-elf/textrel.s`
Purpose: `.rodata` pointer `pfoo` initialized to symbol `foo` in the same read-only section. It intentionally forces a relocation against RO data, provoking textrel diagnostics in some modes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tls_common.s`
Purpose: startup symbols plus `.tls_common foo,4,4`. It exercises common-TLS symbol allocation and PT_TLS creation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/tls_gc.s`
Purpose: startup symbols plus tiny `.tbss.var`. It is a TLS section-GC corner case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/undefweak-1a.s`
Purpose: COMDAT weak function `foo`, weak alias `bar = foo`, and `baz` storing `foo`’s address. It tests undefined/weak COMDAT semantics and whether alias/reference survive group selection.

## `sources/binutils-gdb/ld/testsuite/ld-elf/undefweak-1b.s`
Purpose: second COMDAT definition of weak `foo`, `_start = foo`, and relocation to external `baz`. Combined with `undefweak-1a.s`, it stresses cross-group weak references and start-symbol aliasing.

## `sources/binutils-gdb/ld/testsuite/ld-elf/unknown2.s`
Purpose: unknown note section `.note.foo`, large `.data`, and tiny `.rodata`. It tests linker treatment of unfamiliar note types alongside allocatable sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/var1.s`
Purpose: entry symbols plus three separately aligned data objects `var1`/`var2`/`var3` in unique sections. It is a layout/sort/alignment regression for named data-section ordering.

## `sources/binutils-gdb/ld/testsuite/ld-elf/ver_def.s`
Purpose: object `new_foo` versioned as `foo@@ver_foo`. It is a minimal versioned-definition emitter for version-script tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/weak-dyn-1a.s`
Purpose: symbol `foo` declared both global and weak, plus strong `bar`, both bound to the same byte. It targets dynsym selection rules for weak-vs-strong/exported objects.

## `sources/binutils-gdb/ld/testsuite/ld-elf/weak-dyn-1b.s`
Purpose: data relocation to `foo`. It forces the linker to materialize whatever dynamic/static binding `foo` receives.

## `sources/binutils-gdb/ld/testsuite/ld-elf/weakdef1.c`
Purpose: calls `bar`, checks `foo_alias == -1`, prints `PASS` on success. It is runtime validation for a weak-definition/alias test whose provider is outside this subset.

## `sources/binutils-gdb/ld/testsuite/ld-elf/wrap1.c`
Purpose: `main` calls `par()`. It is the simplest consumer for `--wrap=par` behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/wrap1a.c`
Purpose: real implementation `par` printing `"par"`. It is the wrapped target.

## `sources/binutils-gdb/ld/testsuite/ld-elf/wrap1b.c`
Purpose: defines `__real_par` and `__wrap_par`, each printing markers and chaining. It directly exercises ld’s symbol wrapping rewrite rules.

## `sources/binutils-gdb/ld/testsuite/ld-elf/wrap2.h`
Purpose: shared ABI header declaring `struct ops { void (*loaded)(void); }` and external instance `impl`. It defines the data-layout contract for struct wrapping tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/wrap2a.c`
Purpose: provides `impl.loaded = loaded` with a silent local callback. It is the real object intended to be wrapped/replaced.

## `sources/binutils-gdb/ld/testsuite/ld-elf/wrap2b.c`
Purpose: defines wrapped replacement `__wrap_impl` with `loaded` printing `PASS`, then calls `impl.loaded()`. It tests object-symbol wrapping, not just function wrapping.

## `sources/binutils-gdb/ld/testsuite/ld-elf/zlibbegin.rS`
Purpose: regex expectation matching compressed `.debug_*` section headers. It verifies section flags/type after debug-section compression in one mode.

## `sources/binutils-gdb/ld/testsuite/ld-elf/zlibnormal.rS`
Purpose: same expectation pattern as `zlibbegin.rS` for another compression mode. It is an output oracle, not code.

## `sources/binutils-gdb/ld/testsuite/ld-elfcomm/common-1.s`
Purpose: references common symbol `foobar` and declares `.comm foobar,30,4`. It tests ordinary common-symbol allocation with relocations.

## `sources/binutils-gdb/ld/testsuite/ld-elfcomm/common-2.s`
Purpose: same pattern but uses `.tls_common foobar,30,4`. It contrasts normal common and TLS common symbol handling.

## `sources/binutils-gdb/ld/testsuite/ld-elfcomm/common1a.c`
Purpose: defines `foo1`/`foo2` arrays with large explicit alignments 64 and 128. It is a common/alignment layout stress input.

## `sources/binutils-gdb/ld/testsuite/ld-elfcomm/common1b.c`
Purpose: defines `dummy1`, `foo1`, and `foo2`, using `__used__` on `dummy1` for older GCCs. It creates initialized counterparts to the aligned common declarations.

## `sources/binutils-gdb/ld/testsuite/ld-elfcomm/dummy.s`
Purpose: placeholder file with no real code. It is test harness filler.

## `sources/binutils-gdb/ld/testsuite/ld-elfcomm/sort-common.s`
Purpose: declares commons with alignments 1/2/4/8/16. It targets linker sorting/allocation order for common symbols by alignment.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/pr33577-unversioned.c`
Purpose: unversioned `foo()` that calls `bar()` and returns 0. It is one provider side for choosing between unversioned and versioned implementations.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/pr33577-versioned.c`
Purpose: strong `foo()` returns 1; `foo_base()` calls `bar()` and is aliased to base version `foo@`. It creates a library with both default and base-version semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/pr33577.map`
Purpose: version script exporting only `foo` in `VERS_1`. It constrains the versioned-provider test above.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/pr33577a.c`
Purpose: `main` calls `foo()` and prints `PASS` if result is 0. It validates binding to the unversioned/base implementation.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/pr33577b.c`
Purpose: `main` prints `PASS` if `foo()` returns 1. It validates binding to the default version.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers.h`
Purpose: helper macros to emit `.symver` references with target-specific symbol prefixes, including AIX/ppc64 function-descriptor quirks. It is foundational build glue for many versioning tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers1.c`
Purpose: defines several hidden implementation functions and versions them all onto `show_foo` variants, with optional error-injection blocks `DO_TEST10/11/12`. It is the central positive/negative symbol-version-definition testcase; study default vs historical version nodes and assembler syntax failures.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers1.map`
Purpose: version script creating `VERS_1.1`, `VERS_1.2`, and `VERS_2.0`, exporting only `show_bar1/show_bar2` while localizing `hide_*`. It defines the node graph used by `vers1.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers15.c`
Purpose: defines three local functions and aliases them to `show_foo@`, `show_foo@VERS_1.1`, and default `show_foo@@VERS_1.2`, then prints observed results. It tests that explicit versioned references resolve to the intended implementation.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers16.c`
Purpose: defines `show_bar` and calls external `show_foo`. It is consumer side for a version-script case where only `show_bar` is exported from one object.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers16.map`
Purpose: version script exporting `show_bar` in `VERS_1.1`. It drives cross-object version-node creation.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers16a.c`
Purpose: defines plain `show_bar` returning 1 and `show_foo` calling it. It is the provider counterpart to `vers16.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers17.c`
Purpose: simple `show_foo()` returning 99. It is minimal input for version-script behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers17.map`
Purpose: single-node script exporting `show_foo` in `VERS_2.0`. It covers bare version-node creation.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers18.c`
Purpose: like `vers1.c` but each hidden implementation is declared `#pragma weak` before versioning. It tests weak definitions combined with versioned aliases and node assignment.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers18.map`
Purpose: version-node hierarchy matching `vers18.c` while exporting nothing. It checks whether weak versioned definitions still create nodes correctly.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers19.c`
Purpose: calls external `show_foo()` and prints its integer result. It is a small consumer for version-resolution cases.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers2.c`
Purpose: shared-library function `show_xyzzy()` prints `show_foo()` result. It tests versioned symbol references from one shared object to another.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers2.map`
Purpose: version script exporting `show_xyzzy` in `VERS_XXX_1.1`. It scopes the shared-library entry point.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers20.c`
Purpose: single global object `show_foo`. It checks object-symbol versioning, not functions.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers20.map`
Purpose: exports `show_foo` in `VERS_1.1` and localizes all else. It is the version-script half of the object-symbol test.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers21.c`
Purpose: creates versioned compatibility aliases `_old_foo`, weak `_old_bar`, and `_old_foobar` to `foo@VERS.0`, `bar@VERS.0`, and `foobar@VERS.0`, while also defining modern symbols. It tests versioned aliases across function and object symbols with weak definitions.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers21.map`
Purpose: single node `VERS.0` exporting `bar`, `foo`, `foobar`. It underpins `vers21.c`’s compatibility aliases.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers22.c`
Purpose: function `foo()` calls external `bar()`. It is consumer half of a test where only a versioned old `bar` may exist.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers22.map`
Purpose: version script exporting only `bar` in `VERS.0`. It forces reference/version compatibility behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers22a.c`
Purpose: defines only `_old_bar` and versions it to `bar@VERS.0`. It is a non-default historical provider.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers22b.c`
Purpose: defines unversioned `bar()`. Used with `vers22a.c` to explore versioned and unversioned coexistence.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers23.c`
Purpose: `main` calls `bar()` and `foo()`. It is the executable root for a mixed versioned/unversioned provider scenario.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers23a.c`
Purpose: defines `foo()` and old-version `_old_bar -> bar@VERS.0`. It contributes one side of symbol availability.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers23a.map`
Purpose: version script exporting both `bar` and `foo` in `VERS.0`. It scopes the mixed provider.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers23b.c`
Purpose: defines plain `bar()`. It competes or complements the historical `bar@VERS.0` from `vers23a.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers23b.map`
Purpose: version script exporting only `bar` in `VERS.0`. It is likely applied to the alternate provider object.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers24.map`
Purpose: script exporting object `x` and function `foo` in `VERS.0`. It supports relocation/versioning checks on a global variable.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers24a.c`
Purpose: defines `x = 12` and aliases it to `x@VERS.0`. It checks whether `.symver` on data symbols affects internal relocations.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers24b.c`
Purpose: `foo()` assigns `x = 24`. Together with `vers24a.c`, it tests whether same-DSO references become dynamic relocations against the versioned alias.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers24c.c`
Purpose: single-file variant of the `x@VERS.0` plus `foo()` assignment test. It is the tighter control case for internal relocation rewriting.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers25a.c`
Purpose: trivial `foo()`. It is a provider for version-script behavior when another linked file is empty.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers25a.map`
Purpose: exports `foo` in `VERS.0`. It is the expected version boundary for the trivial provider.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers25b.c`
Purpose: empty translation unit. It helps test whether version nodes are emitted only when needed.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers26a.c`
Purpose: defines `foo()`. It is the strong provider for a weak-reference executable.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers26a.map`
Purpose: exports `foo` in `VERS.0`. It constrains the weak-reference test.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers26b.c`
Purpose: weak declaration of `foo` and guarded call in `ref()`. It tests that versioned weak references behave like ordinary weak references when absent/present.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers27a.c`
Purpose: trivial `foo()`. It is one provider in hidden/versioned symbol tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers27a.map`
Purpose: exports `foo` in `VERS.0`. It sets version visibility expectations.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers27b.c`
Purpose: defines `foo()` and marks it hidden via raw asm. It checks interaction between hidden visibility and version-script export attempts.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers27c.c`
Purpose: empty file. It is harness filler for hidden/versioning scenarios.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers27d1.c`
Purpose: defines `foo()` and versions it to `foo@VERS.0`. It is an explicit historical-version provider.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers27d2.c`
Purpose: `ref()` calls `foo()`. It creates a local reference needing resolution against the versioned symbol.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers27d3.c`
Purpose: `_start`, `__start`, `start` chain calls to `foo()` and `ref()`. It provides an executable-style root without libc.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers28a.c`
Purpose: trivial `foo()`. Baseline provider for weak+version-script interactions.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers28b.c`
Purpose: `#pragma weak foo` plus definition. It checks whether a weak-defined exported symbol is versioned correctly.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers28b.map`
Purpose: exports `foo` in `VERS.0`. It constrains the weak export.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers28c.c`
Purpose: `bar()` calls external `foo()`. It is the consumer side of the weak-export scenario.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers29.c`
Purpose: minimal function `show()`. It is a default-versioning baseline.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers3.c`
Purpose: main program printing `show_foo()` result. It is the executable consumer for the basic shared-library versioning tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers30.c`
Purpose: defines several C symbols, with `baz` assembled as `extern`. It feeds a version script using `extern "C"` matching and symbol renaming edge cases.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers30.map`
Purpose: version script exporting `foo`, `info`, `global`, and symbol name `extern`, while localizing `local`, `bar`, and `*`. It tests parser support for C++-style `extern "C"` blocks in scripts.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers31.c`
Purpose: defines two mangled C++ template instantiations directly by symbol name. It is source input for version-script demangling/matching tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers31.map`
Purpose: version script exporting only the demangled signature `"void f<int [3], char>(int (*) [3], char)"`. It checks exact C++ name matching.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers32.map`
Purpose: concise single-node script `VERS_1 { foo; };`. It is a parser/format baseline.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers32a.c`
Purpose: trivial `foo(void) {}` provider for the tiny version-script case.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers32b.c`
Purpose: empty TU. It helps verify no extra symbols interfere with the simple script.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers4.c`
Purpose: executable defining `foo@@VERS_2.0` via `new_foo`, then calling `foo()` from `main`. It tests whether an application’s own versioned definition creates a version node only when exported.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers5.c`
Purpose: defines `foo@`, `foo@VERS_1.1`, `foo@VERS_1.2`, and `foo@@VERS_1.2` in one TU. It is a negative case ensuring ld diagnoses multiple definitions of the same version namespace.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers6.c`
Purpose: declares four local aliases bound to `show_foo` at different versions and prints their values. It is a consumer-side version selection check.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers7.c`
Purpose: executable calling hidden-style `hide_a` and exported `show_b`. It validates version scripts that force one symbol local and one global.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers7.map`
Purpose: script exporting `show_b` and localizing `hide_a` in `VERS_1`. It directly drives the visibility split used by `vers7a.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers7a.c`
Purpose: internal functions versioned as `hide_a@@VERS_1` and `show_b@@VERS_1`. It tests that a version script can still force `hide_a` local even though it is defined/versioned.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers8.map`
Purpose: same node hierarchy as `vers1.map` but wrapped in an explicit `VERSION { ... }` block. It checks alternate script syntax parsing.

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers9.c`
Purpose: references `old_foo1()` while defining `foo@`, `foo@VERS_1.1`, and `foo@@VERS_1.2`. It proves that a reference to `foo@VERS_1.2` plus a default definition `foo@@VERS_1.2` is not a multiple definition.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/alias.c`
Purpose: strong object `strongsym` and two weak aliases `weaksym1/weaksym2`. It is the provider side for weak-alias address identity tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/aliasmain.c`
Purpose: prints dereferenced `psym1`, `psym2`, and `strongsym`. It validates that references through weak aliases still land on the strong storage.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/bar.c`
Purpose: strong `foo()` prints `"strong foo"` and `foobar()` calls it. It is the strong-overrides-weak testcase half.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/bar1a.c`
Purpose: `foobar()` checks that `bar()` and `foo()` return the same `deallocate_foo` address, then prints weak/strong based on value. It tests tentative/weak data symbol coalescing and address identity.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/bar1b.c`
Purpose: strong initialized `deallocate_foo = 0` with accessor `bar()`. It is one provider variant.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/bar1c.c`
Purpose: tentative/uninitialized `deallocate_foo` with accessor `bar()`. It is the competing common-symbol variant.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/foo.c`
Purpose: weak `foo()` definition via `#pragma weak`. It is the weak provider to be overridden by strong versions.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/foo1a.c`
Purpose: strong initialized `deallocate_foo = 0` with accessor `foo()`. It mirrors `bar1b.c` for address-equality tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/foo1b.c`
Purpose: tentative `deallocate_foo` with accessor `foo()`. It mirrors `bar1c.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/main.c`
Purpose: weak local `foo()` prints `"weak foo"` and `main` calls `foobar()`. It proves strong external `foo` should override the weak main-local one.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/main1.c`
Purpose: weak variable `deallocate_foo = 1` and call into `foobar()`. It is the executable root for weak-data override tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/size2a.s`
Purpose: defines strong `_start`/`__start` size 1 and weak `foo` size 1. It participates in weak/strong symbol-size resolution tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/size2b.s`
Purpose: weak `_start`/`__start` size 2 and weak `foo` size 2. Together with `size2a.s`, it checks size propagation when weak definitions are overridden.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/size_bar.c`
Purpose: `bar()` optionally emits more code when `SIZE_BIG` is defined. It creates same-name functions with different sizes for size-selection tests.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/size_foo.c`
Purpose: weak declaration of `bar()` and wrapper `foo()` calling it. It checks call behavior when `bar` may be absent or weakly resolved.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/size_main.c`
Purpose: trivial driver calling `foo()`. It is runtime root for the weak-size scenario.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/weakref1.c`
Purpose: stores `&weaksym1` in global pointer `psym1`. It tests relocation generation to a weak alias.

## `sources/binutils-gdb/ld/testsuite/ld-elfweak/weakref2.c`
Purpose: stores `&weaksym2` in pointer `psym2` placed in custom section `.data1`. It adds section-placement variation to the weak-reference case.

## `sources/binutils-gdb/ld/testsuite/ld-fastcall/export.s`
Purpose: exports fastcall-decorated symbol `@extern_fastcall_function@0`. It is a Windows/x86 calling-convention symbol-lookup test.

## `sources/binutils-gdb/ld/testsuite/ld-fastcall/import.s`
Purpose: `_start` calls `@extern_fastcall_function@0`. It verifies ld resolves decorated fastcall names correctly.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic1.s`
Purpose: FR-V FDPIC local-symbol relocation matrix covering GOT/GOTFUNCDESC/GOTOFF and function descriptors for local text/data labels. It is dense ABI tooling coverage for FDPIC relocation encodings and descriptor materialization.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic2.s`
Purpose: same FDPIC relocation matrix but using global symbols `GF*`/`GD*`. It contrasts local vs global binding behavior in relocation rewriting.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic3.s`
Purpose: same relocation matrix with all referenced globals marked hidden. It tests hidden-symbol relaxation/localization under FDPIC.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic4.s`
Purpose: same relocation matrix with all globals marked protected. It targets protected-visibility semantics in FDPIC relocations.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic5.s`
Purpose: FDPIC references to undefined/global-ish `UF*`/`UD*` symbols only. It is the unresolved/external-symbol coverage case.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic6.s`
Purpose: FDPIC relocation matrix for weak symbols `WF*`/`WD*`. Study point is how unresolved weak FDPIC references are encoded.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic7.s`
Purpose: local FDPIC matrix repeated with `+4` addends on text/data references. It checks addend propagation through descriptor/GOT relocations.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fdpic8.s`
Purpose: global-symbol FDPIC matrix with `+4` addends. It is the global counterpart to `fdpic7.s`.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fr450-linka.s`
Purpose: single `nop`; harness filler for FR450 multi-input link tests.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fr450-linkb.s`
Purpose: single `nop`; second filler object.

## `sources/binutils-gdb/ld/testsuite/ld-frv/fr450-linkc.s`
Purpose: single `nop`; third filler object.

## `sources/binutils-gdb/ld/testsuite/ld-frv/tls-1-dep.s`
Purpose: defines TLS object `x` in `.tbss`. It is the dependent/shared provider for FR-V TLS relocation tests.

## `sources/binutils-gdb/ld/testsuite/ld-frv/tls-1.s`
Purpose: exhaustive FR-V TLS relocation matrix against external `x`, global `i`, local `l`, and literal `0`, covering `gettlsoff`, TLSDESC, GOTTLSOFF, and TLSMOFF forms. It is core ABI coverage for FR-V TLS relocation resolution and relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-frv/tls-2.s`
Purpose: FR-V TLS matrix with explicit addends `+1/+2/+3/+4` and larger offsets `+4096/+65536`, optionally static TLS checks. It stresses range handling and addend encoding for TLS relocations.

## `sources/binutils-gdb/ld/testsuite/ld-frv/tls-3.s`
Purpose: FR-V TLS relocation tests against weak undefined `u`. It checks how unresolved weak TLS references are represented.

## `sources/binutils-gdb/ld/testsuite/ld-gc/abi-note.s`
Purpose: live `_start` plus `.note.ABI-tag`. It checks whether ABI note sections are preserved appropriately under `--gc-sections`.

## `sources/binutils-gdb/ld/testsuite/ld-gc/all-debug-sections.s`
Purpose: live and dead text sections plus corresponding split `.debug_info/.debug_aranges/.debug_line` side sections keyed to each function. It tests whether GC prunes per-function debug contributions associated with discarded code while retaining global debug containers.

## `sources/binutils-gdb/ld/testsuite/ld-gc/dummy.s`
Purpose: dummy file with only GNU-stack note. It is harness filler.

## `sources/binutils-gdb/ld/testsuite/ld-gc/gc.c`
Purpose: defines used and unused vars/functions, with inline asm aliases for `main` and `used_func`. It is a classic `--gc-sections` runtime test ensuring only reachable code/data survive, even on underscore-prefixed targets.

## `sources/binutils-gdb/ld/testsuite/ld-gc/libpersonality.s`
Purpose: weak `__gxx_personality_v0` and strong `__gxx_personality_v1`. It supports exception-frame GC tests where personalities referenced only by dead code should be discarded.

## `sources/binutils-gdb/ld/testsuite/ld-gc/noent.s`
Purpose: defines only `entry`, not `_start`. It is a no-entry-symbol GC/linker-script corner case.

## `sources/binutils-gdb/ld/testsuite/ld-gc/personality.s`
Purpose: dead functions `loseme`/`loseme2` carry different `.cfi_personality` references, while live `main` does not. It checks that GC drops dead EH/personality references and keeps only live unwind data.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr11218-1.c`
Purpose: shared-object-style function `foo_in_so()` calls unresolved symbol intended to fail only at runtime. It is part of a GC regression ensuring unresolved references inside unused/shared paths are not mis-handled at link time.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr11218-2.c`
Purpose: defines another unresolved caller `call_unresolved()` but `main()` only calls `foo_in_so()`. It explores GC/reachability and unresolved-symbol timing across multiple call sites.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr13683.c`
Purpose: `main` calls external `foo` then loops forever; `foo1`/`foo2`/`foo3` mutate `a`. It is a reachability/GC testcase where extra functions should be discardable despite global side-effect code existing.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr14265.c`
Purpose: places used ints in `.foo0.0/.foo1.0/.foo2.0` and compares linker-generated `__foo*_start/end` ranges. It tests synthetic boundary symbols for GC’d custom sections.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr18223.s`
Purpose: hidden `_init` in `.text._init`. It checks whether special init sections are preserved under GC.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr19161-1.c`
Purpose: indirect call through function pointer `p` and checks result `0x1234`. It is runtime consumer for a constructor-initialized pointer into a custom section.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr19161-2.c`
Purpose: array `a` in `my_section`, `dump()` reading `__start_my_section`, and constructor assigning `p = dump`. It tests that constructor and custom-section start symbol survive GC and initialization order.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr19167a.s`
Purpose: `_start` stores `__start__foo`, then defines section `_foo` with string prefix. It checks that synthetic start symbols keep the named section live.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr19167b.s`
Purpose: second `_foo` contributor with string suffix. It completes the merged-section content for the start-symbol test.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr20022a.s`
Purpose: object `bar` initialized to `__start__foo`, then defines `_foo` content. It tests start-symbol references from data, not entry code.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr20022b.s`
Purpose: `_start` stores both `__start__foo` and `bar`, then defines another `_foo`. It combines synthetic boundary references with ordinary symbol reachability.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr20306.c`
Purpose: `bar()` calls external `foo()`. It is a one-edge GC reachability probe.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr20882a.s`
Purpose: live `main` plus `.debug_info` relocation to hidden symbol `t.c.4903c230+2`. It tests GC/debug relocation resolution when the referenced debug-only anchor is in another object.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr20882b.s`
Purpose: defines hidden/global debug anchor `t.c.4903c230` and `.debug_abbrev` payload. It is the target of the cross-object debug relocation.

## `sources/binutils-gdb/ld/testsuite/ld-gc/pr20882c.s`
Purpose: independent `.debug_info` anchor `t.c.4903c231`. It expands the debug-only symbol set to catch accidental pruning.

## `sources/binutils-gdb/ld/testsuite/ld-gc/skip-map-discarded.map`
Purpose: negative expectation that discarded-section map output should not mention `_foo.*`. It validates map filtering behavior.

## `sources/binutils-gdb/ld/testsuite/ld-gc/skip-map-discarded.s`
Purpose: defines `__start` and a discardable `_foo` text section. It is the input whose omission from the discarded-section map is being checked.

## `sources/binutils-gdb/ld/testsuite/ld-gc/start.s`
Purpose: `_start` stores `__start__foo` then defines section `_foo`. It is the canonical GC-start-symbol retention testcase.

## `sources/binutils-gdb/ld/testsuite/ld-gc/start2.s`
Purpose: same as `start.s` but the synthetic start symbol is declared weak. It checks whether weak boundary references still keep the section.

## `sources/binutils-gdb/ld/testsuite/ld-gc/start3.s`
Purpose: `_start` references `foo` plus `__start_xx/__stop_xx`; two COMDAT groups each contribute `.text` and `xx`. It tests whether start/stop references keep only the selected group’s `xx` sections.

## `sources/binutils-gdb/ld/testsuite/ld-gc/start4.s`
Purpose: `_start` references `foo_xx` and `__start_xx/__stop_xx`; section `xx` appears twice with `unique` IDs. It checks GC behavior for SHF_LINK_ORDER/unique-section start-stop synthesis without COMDAT.

## `sources/binutils-gdb/ld/testsuite/ld-gc/stop.s`
Purpose: `_start` does not reference `_foo`; section `_foo` exists separately. It is likely the negative control for stop/start synthetic symbol behavior under GC.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/gcsection.s`
Purpose: H8/300H object with used and unused functions in separate text sections and `_start` calling only `_functionWeUse`. It is architecture-specific `--gc-sections` validation for per-function sections.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax-2.s`
Purpose: H8 address-relaxation matrix for byte/word/long loads/stores using 16-bit vs 32-bit addresses `foo`/`bar`. It checks linker relaxation based on absolute-address range.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax-3.s`
Purpose: H8S load matrix across symbolic addresses `s1`..`s10` spanning signed/unsigned 16-bit boundaries. It tests exactly which absolute addresses may relax from 32-bit to 16-bit encodings.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax-4.s`
Purpose: H8S bit-manipulation relaxation matrix over the same address-range cases, including register and immediate bit ops. It extends relaxation coverage beyond plain loads/stores.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax-5.s`
Purpose: H8S relaxation matrix for `ldc/stc` against `ccr`/`exr` using many absolute addresses. It targets another instruction family with address-size relaxation support.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax-6.s`
Purpose: one `mov.b r2l,@0xFFFFFFBD:32`. It is a focused regression for a specific negative-address relaxation edge.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax-7a.s`
Purpose: large H8S dispatch/table testcase mixing relaxable and non-relaxable indexed memory operands in `.text`. It stresses linker instruction rewriting in real code, with comments identifying where relaxation must and must not occur.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax-7b.s`
Purpose: defines the absolute constants and a `.rodata` table used by `relax-7a.s`, including opcode-like data that must not be rewritten. It guards against relaxation outside text sections.

## `sources/binutils-gdb/ld/testsuite/ld-h8300/relax.s`
Purpose: tiny control-flow program with branch and subroutine call. It is a simple branch-relaxation baseline.

## `sources/binutils-gdb/ld/testsuite/ld-i386/abs.s`
Purpose: i386 `enter` immediates expressed as symbol arithmetic around `zero`. It tests absolute-expression folding and 16-bit immediate range handling.

## `sources/binutils-gdb/ld/testsuite/ld-i386/align-branch-1.s`
Purpose: x86 PIC/TLS code with several branches before a `@tlsldm` sequence. It likely tests instruction alignment/branch-padding logic around multi-insn TLS relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/alloc.s`
Purpose: creates custom executable and writable sections plus `.bss`. It is a section-flag/alloc baseline for i386.

## `sources/binutils-gdb/ld/testsuite/ld-i386/branch1.s`
Purpose: uses `call *foo@GOT`, `call *bar@GOT`, and GOT-based jumps for local/global functions. It tests when GOT-indirect branches can be optimized or must remain indirect.

## `sources/binutils-gdb/ld/testsuite/ld-i386/call1.s`
Purpose: global `foo` and `_start` calling `*foo@GOT`. It is a minimal GOT-indirect call optimization testcase.

## `sources/binutils-gdb/ld/testsuite/ld-i386/call2.s`
Purpose: local `foo` and GOT-indirect call from `_start`. It contrasts local vs global function binding for GOT-call relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/call3.s`
Purpose: same surface form as `call1.s`; likely used under a different link mode or script. It is another control input for GOT call handling.

## `sources/binutils-gdb/ld/testsuite/ld-i386/combreloc.s`
Purpose: PIC prologue, GOT access to `_start`, PLT call to `foo`, plus pointers in `.data`, `__libc_subfreeres`, and `__libc_atexit`. It stresses combined relocation sorting/packing across standard and special sections.

## `sources/binutils-gdb/ld/testsuite/ld-i386/compressed1.s`
Purpose: large assembler output with `.debug_*`, `.debug_str` mergeable strings, and one function `foo`. It is a debug-section compression/link preservation testcase, especially for relocations and COMDAT-like debug records.

## `sources/binutils-gdb/ld/testsuite/ld-i386/copyreloc-lib.c`
Purpose: shared-library global `a_glob = 2`. It is the provider that may trigger a copy relocation in the executable.

## `sources/binutils-gdb/ld/testsuite/ld-i386/copyreloc-main.S`
Purpose: PIE-like `main` reads `a_glob@GOTOFF` via GOT-based PC thunk and returns nonzero if not 2. It validates copy-reloc or direct-access handling for data exported from a DSO.

## `sources/binutils-gdb/ld/testsuite/ld-i386/discarded1.s`
Purpose: `_start` uses `x@GOT(%ecx)` in `divl`, and defines data symbol `x`. It is likely paired with a discarded-section scenario to ensure relocations into discarded GOT optimizations are safe.

## `sources/binutils-gdb/ld/testsuite/ld-i386/dt-relr-1.s`
Purpose: uses `__ehdr_start@GOT` in text and data-pointer sections `.bar`/`.foo`. It is a DT_RELR packing testcase involving both ordinary data relocations and special linker-defined symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/dt-relr-2.s`
Purpose: like `dt-relr-1.s` but with multiple local/global functions and PLT calls. It increases relocation diversity for DT_RELR encoding tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/dummy.c`
Purpose: empty C file. Harness filler.

## `sources/binutils-gdb/ld/testsuite/ld-i386/dummy.s`
Purpose: dummy assembly file. Harness filler.

## `sources/binutils-gdb/ld/testsuite/ld-i386/emit-relocs.s`
Purpose: one `call foo@plt`. It is minimal input for `--emit-relocs` or relocation-reporting behavior.

## `sources/binutils-gdb/ld/testsuite/ld-i386/foo.s`
Purpose: defines symbol `foo` with one move instruction. It is a simple callable body for many i386 tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/gnu-tls-1.s`
Purpose: function `func` performs `foo@tlsgd` then calls `___tls_get_addr@PLT`. It is the baseline i386 General Dynamic TLS relocation testcase.

## `sources/binutils-gdb/ld/testsuite/ld-i386/gnu2-tls-1.s`
Purpose: `main` uses TLSDESC relocations `ld@TLSDESC` / `@TLSCALL` and adds `%gs:0`. It targets newer GNU2 TLS descriptor sequences on i386.

## `sources/binutils-gdb/ld/testsuite/ld-i386/got-1.s`
Purpose: `func` does `call *foo@GOT(%ebx)` then `jmp bar@PLT`. It checks GOT-call and PLT-jump relocation generation in one short function.

## `sources/binutils-gdb/ld/testsuite/ld-i386/got1a.S`
Purpose: `main` exercises many GOT call forms, both absolute and GOT-base-relative, then jumps to `myexit@GOT`. It is a broad runtime test for GOT entry resolution and callable function pointers.

## `sources/binutils-gdb/ld/testsuite/ld-i386/got1b.c`
Purpose: defines `foo()` printing its function name. It is one GOT-call target.

## `sources/binutils-gdb/ld/testsuite/ld-i386/got1c.c`
Purpose: defines `myexit()` forwarding to `exit`. It is the final GOT-call target in `got1a.S`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/got1d.S`
Purpose: defines `bar` and `plt`, each printing names via GOT-based `puts`, and includes PC thunk COMDATs. It completes the runtime-observable GOT call matrix.

## `sources/binutils-gdb/ld/testsuite/ld-i386/hidden1.s`
Purpose: `bar` computes `foo@GOTOFF(%ecx)` and `foo` is weak hidden. It tests whether hidden weak symbols are treated as local for GOTOFF relaxations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/hidden2.s`
Purpose: `bar` calls hidden weak `foo`. It checks branch/call handling to a possibly-undefined hidden weak function.

## `sources/binutils-gdb/ld/testsuite/ld-i386/hidden3.s`
Purpose: `bar` computes `foo@GOTOFF(%ecx)` with `foo` merely hidden, not weak. It is the stronger control case for local-address computation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ibt-plt-1.s`
Purpose: PIC function `foo` calling two PLT entries plus GNU property note `0xc0000002` with bit `0x1`. It tests IBT/CET property-driven PLT style selection.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ibt-plt-2.s`
Purpose: same code as `ibt-plt-1.s` but property value `0x0`. It is the “feature not requested” control.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ibt-plt-3.s`
Purpose: same PIC call sequence but no property note. It is the no-property baseline for IBT PLT generation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ifunc-1a.c`
Purpose: `main` calls external `check()`. It is the runtime driver for a multi-file IFUNC behavior test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ifunc-1b.S`
Purpose: `check` validates that `get_func1`, `func1@GOT`, direct call, and `call_func1/call_func2` all resolve as expected, then prints `PASS`. It is the core runtime assertion logic for local/global IFUNC GOT semantics.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ifunc-1c.S`
Purpose: helper functions `get_func1` and `call_func1` fetch/jump through `func1@GOT` using PC thunks. It isolates indirect access patterns to the IFUNC symbol.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ifunc-1d.S`
Purpose: defines two implementations, two resolvers, `func1`/`func2` as IFUNCs, and helpers for `func2`. It tests IFUNC resolution, GOT contents, and nested helper calls in one object.

## `sources/binutils-gdb/ld/testsuite/ld-i386/jmp1.s`
Purpose: global `foo` and `_start` jumping through `*foo@GOT`. It is the jump analogue of the GOT-call tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/jmp2.s`
Purpose: local `foo` with `_start` jumping via GOT. It contrasts local/global binding for GOT-indirect jump relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/lea1.s`
Purpose: section `my_section`, function `foo`, and GOT loads for `foo`, `bar`, `__start_my_section`, and `__stop_my_section`. It tests GOT treatment of regular, common, and linker-defined section-boundary symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ljmp.s`
Purpose: defines segment constants `seg1..seg4`, including overflow cases. It supplies operands for far jump relocation range tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ljmp1.s`
Purpose: uses valid far jumps `ljmp $seg1,$foo` and `ljmpw $seg2,$0`. It is the positive case for segment immediate relocation handling.

## `sources/binutils-gdb/ld/testsuite/ld-i386/ljmp2.s`
Purpose: same as `ljmp1.s` but with overflowing `seg3/seg4`. It should provoke relocation overflow diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load1.s`
Purpose: exhaustive arithmetic/logic/test instructions using `bar@GOT` and `foo@GOT`, both memory and absolute forms. It is a large GOT32X/load-relaxation matrix for object symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load2.s`
Purpose: local data `foo` and `addl foo@GOT, %ebx`. It is a focused GOT-add optimization case.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load3.s`
Purpose: same as `load2.s` but `foo` is global. It contrasts local/global behavior for GOT-load relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load4.s`
Purpose: global function `foo` and `movl foo@GOT, %eax`. It checks GOT access to function symbols specifically.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load5.s`
Purpose: local function `foo` with the same `movl foo@GOT, %eax`. It is the local-binding counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load6.s`
Purpose: arithmetic/logic matrix like `load1.s` but omits plain `movl`. It targets only transforms valid for certain instruction classes.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load7.map`
Purpose: version script exporting only `_start`. It constrains symbol visibility for the companion GOT-boundary-symbol test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load7.s`
Purpose: same as `lea1.s` but likely linked under hidden/localized visibility from `load7.map`. It checks whether localizing symbols changes GOT treatment of section-boundary symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load8.s`
Purpose: hand-placed `R_386_GOT32X` relocations on instructions that must not be transformed (`adc`, `imul`, `test`, `xchg`). It is a negative test for overly aggressive GOT32X relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/load9.s`
Purpose: `push` instructions using `bar@GOT`/`foo@GOT`, with optional non-PIC absolute form. It covers stack-push instruction variants in GOT relaxation logic.

## `sources/binutils-gdb/ld/testsuite/ld-i386/mov1.s`
Purpose: weak linker-defined boundary symbols and `_DYNAMIC` loaded via GOT. It checks that undefined weak section-boundary symbols are still representable through GOT relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/mov2.s`
Purpose: loads `foo@GOT+1`, `__start_my_section@GOT+1`, and `__stop_my_section@GOT+1`. It tests that addended GOT references are not misoptimized as plain addresses.

## `sources/binutils-gdb/ld/testsuite/ld-i386/mov3.s`
Purpose: same addended GOT references but absolute, not base-relative. It broadens the noncanonical-addressing cases.

## `sources/binutils-gdb/ld/testsuite/ld-i386/no-plt-check1a.S`
Purpose: PIC runtime checker ensuring `get_func`, `func@GOT`, stored `func_p`, and indirect calls all agree without PLT indirection, then prints `PASS`. It validates `-fno-plt` style semantics in PIC code.

## `sources/binutils-gdb/ld/testsuite/ld-i386/no-plt-check1b.S`
Purpose: non-PIC equivalent of the same no-PLT runtime checker, using absolute GOT references. It is the static-executable/control variant.

## `sources/binutils-gdb/ld/testsuite/ld-i386/no-plt-extern1a.S`
Purpose: PIC helpers `get_func`, `call_func`, and data pointer `func_p = func` stored in `.data.rel`. It supplies the externally referenced no-PLT machinery.

## `sources/binutils-gdb/ld/testsuite/ld-i386/no-plt-extern1b.S`
Purpose: non-PIC equivalents of `get_func`, `call_func`, and `func_p`. It supports the non-PIC checker.

## `sources/binutils-gdb/ld/testsuite/ld-i386/no-plt-func1.c`
Purpose: defines `func()` returning `0x12345678`. It is the runtime ground truth for all no-PLT checks.

## `sources/binutils-gdb/ld/testsuite/ld-i386/no-plt-main1.c`
Purpose: trivial driver calling `check()`. It is the executable root for the no-PLT scenario.

## `sources/binutils-gdb/ld/testsuite/ld-i386/no-tls.c`
Purpose: trivial `main`. It is a control executable for TLS-related link modes where no TLS should appear.

## `sources/binutils-gdb/ld/testsuite/ld-i386/nogot1.s`
Purpose: `foo` computes direct address of local `bar` without GOT. It is a baseline proving GOT-free local symbol addressing.

## `sources/binutils-gdb/ld/testsuite/ld-i386/nogot2.s`
Purpose: `_start` moves `_GLOBAL_OFFSET_TABLE_` directly into `%ecx`. It tests linker synthesis of GOT base symbols even without PIC prologue patterns.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pass.c`
Purpose: prints `PASS`. Harness utility.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pcrel16-2.s`
Purpose: uses `data16 xbegin` to labels far apart by 0x8000 bytes. It tests 16-bit PC-relative relocation range handling for transactional-memory-like xbegin encodings.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pcrel16.s`
Purpose: 16-bit code with far absolute jump expression after `.org` gaps. It is a PC-relative 16-bit relocation and layout edge case.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pcrel16abs.s`
Purpose: 16-bit jump using arithmetic over `SEGMENT_SIZE`, `RVECTOR`, and constants. It tests absolute expression evaluation into 16-bit control-flow relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pcrel8.s`
Purpose: 16-bit `jcxz` with large instruction padding before `fwd`. It deliberately drives an 8-bit PC-relative branch range boundary.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pie1.s`
Purpose: PIE-like `_start` computes `foo@GOTOFF(%eax)` where `foo` is weak. It checks GOTOFF handling for undefined weak symbols in PIE links.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt-lib.c`
Purpose: DSO-exported `foo()` returns 1 and `bar()` returns -1. It is the provider library for PLT/function-pointer tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt-main1.c`
Purpose: returns function pointer `bar` from `get_bar()`. It tests whether taking the address of an imported function matches later comparisons.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt-main2.c`
Purpose: initializes global `foo_ptr = foo`. It checks canonicalization of imported function addresses in data relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt-main3.c`
Purpose: `check_bar()` compares `get_bar()` with `bar` and calls both. It validates pointer equality and call correctness for one imported function.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt-main4.c`
Purpose: `check_foo()` compares `foo_ptr` with `foo` and calls both. It is the data-relocation analogue to `check_bar()`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt-main5.c`
Purpose: main driver calling both checkers and printing `OK`. It turns the PLT/function-pointer expectations into a single runtime verdict.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt-pic.s`
Purpose: PIC function `foo` calling `fn1@plt` and jumping to `fn2@plt`. It is a bare PLT usage sample.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt.s`
Purpose: non-PIC `_start` calling `fn1` and `fn2`. It is a baseline for PLT insertion/direct call rewriting.

## `sources/binutils-gdb/ld/testsuite/ld-i386/plt2.s`
Purpose: same as `plt.s` plus compares stack return address with `fn1`. It tests exact PLT call mechanics/return address placement.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pltgot-1.s`
Purpose: function `plt` calls `puts@GOT` then jumps `puts@PLT`. It contrasts GOT-indirect and PLT-direct entry paths for the same external symbol.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pltlib.s`
Purpose: local definitions of `fn1` and `fn2`. It is the target library/object for PLT tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr12570a.s`
Purpose: `foo` with CFI info tail-jumps to `bar@PLT`. It tests unwind info preservation when PLT jump relaxations occur.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr12570b.s`
Purpose: simple `foo` with CFI and `ret`. It is the control counterpart to `pr12570a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr12627.s`
Purpose: code in `.text16` references linker-defined `__bss16_start` and `__bss16_dwords`, plus `.bss16`. It checks special-section boundary symbol synthesis.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr12718.s`
Purpose: `_start` directly calls `foo`. It is a tiny call-relocation regression case.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr12921.s`
Purpose: heavily aligned text/data/common plus self-referential `local` object containing addresses. It stresses page alignment, large BSS, and relocation layout under alignment pressure.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr13302.s`
Purpose: `_start` and IFUNC `ifunc` share a jump table in `.data.rel.ro.local`. It tests self-referential IFUNC relocations in read-only-relocated data.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr14215.s`
Purpose: explicit `.got` space followed by data. It is a layout regression around GOT section placement/size.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17057.s`
Purpose: builds a TLSDESC address for `my_tls` then calls `foo@PLT`. It covers an interaction between TLS relocations and ordinary PLT calls.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17306a.s`
Purpose: defines data `foo = -1` and pushes `foo@GOT(%ebx)`. It is a GOT access on object data using `push`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17306b.s`
Purpose: loads `foo@GOT(%ebx)` into `%eax`. It complements the push-form test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17689a.c`
Purpose: string pointer `bar`, weak alias `bar_alias`, and `foo()` printing a supplied string. It sets up an alias-address runtime test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17689b.S`
Purpose: `main` prints `bar_alias@GOTOFF(%ebx)` and then through pointer `ptr = bar_alias`. It checks weak alias address materialization in PIC code and data relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17709a.s`
Purpose: protected data symbol `foo = 1`. It is provider side for protected data access tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17709b.s`
Purpose: `_start` loads `foo` directly into `%eax`. It checks whether protected data in the same linkage unit is accessed locally.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17935-1.s`
Purpose: global `foo` byte and global `bar` pointer to `foo`. It is a symbol-reference test with exported target.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr17935-2.s`
Purpose: local `foo` byte and global `bar` pointer to `foo`. It contrasts relocation behavior for local targets.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr18801.s`
Purpose: local `selector` declared as IFUNC-like symbol and `_start` calls through a function pointer loaded with its address. It tests relocations to STT_GNU_IFUNC symbols referenced as ordinary code pointers.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr18815.s`
Purpose: nearly identical to `pr18801.s`; likely linked in a different mode. It is another IFUNC-addressing control.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr18900a.c`
Purpose: `foo()` prints `OK`; `bar()` calls `foo()` and returns `&foo`. It makes function-address equality runtime-observable.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr18900b.c`
Purpose: calls `bar()`, `p1`, `p2`, `p3`, then checks returned pointer equals `p1`. It validates canonical function pointers across direct, stored, and returned references.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr18900c.c`
Purpose: defines global function pointer `p1 = &foo`. It supplies one relocation form for the canonical-address test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19031a.c`
Purpose: empty function `f`. It is the symbol whose address is retrieved in assembly helpers.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19031b.S`
Purpose: `g()` computes `f@GOT` via PC thunk; `h()` combines direct symbol `zed` and memory contents to recreate the same address. It tests GOT-vs-direct-address equivalence and relocation arithmetic.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19031c.c`
Purpose: prints `OK` if `h() == g()`. It is the runtime probe for the address-equivalence test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19175.s`
Purpose: `_start` loads `_text@GOT(%ecx)`. It tests special-section symbol references through GOT.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19319a.S`
Purpose: function `foo` loads `__start_my_section@GOT(%ecx)`; section `my_section` contains two words. It checks GOT materialization of section-start symbols from a non-entry function.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19319b.S`
Purpose: same boundary-symbol load in `_start`. It is the entry-point variant.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19539.s`
Purpose: `_start` plus `.prefix` section containing pointer to `foo`. It likely targets prefix-section orphan handling and relocations to undefined symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19609-1.s`
Purpose: weak `bar` used in `cmp`, `mov`, and `test` GOT loads from `%edx`. It tests GOT32X-style transformations on weak undefined data/function symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19609-2.s`
Purpose: weak `bar` called indirectly via `*bar@GOT(%edx)`. It isolates call behavior for weak GOT entries.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19615.s`
Purpose: `_start`, export `xyzzy`, and pointer to `xyzzy` in custom section `.xyzzy_ptr`. It likely tests that referenced exported symbols survive and are emitted despite section-only references.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19636-1.s`
Purpose: weak `func1/2/3` used through GOT, PLT, and indirect jump/call. It explores mixed relocation kinds for weak functions.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19636-2.s`
Purpose: one weak `func` referenced by GOT compare/jump, PLT call, immediate compare, and direct call. It is the concentrated single-symbol variant.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19636-3.s`
Purpose: data word initialized to weak `func`. It checks non-code relocations to weak function symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19636-4.s`
Purpose: plain start/main aliases emitting one word. It is likely a control input for symbol-export expectations in the weak-function tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19645.s`
Purpose: `bar` loads common symbol `foobar@GOT(%ebx)` and declares `.comm foobar,30,4`. It tests GOT handling for common symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19704a.c`
Purpose: weak `fun`; `main` calls it if non-null else prints `"Weak undefined"`. It is runtime validation of weak function resolution.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19704b.c`
Purpose: defines `fun()` printing `"Weak defined"`. It is the optional provider for the above runtime check.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19827a.S`
Purpose: `_start` stores address of `foo`, then defines `foo` in `.data`. It tests direct data-symbol relocation from text.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19827b.S`
Purpose: `.data` self-pointer to `foo` without definition. It creates an unresolved data relocation scenario.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr19939.s`
Purpose: IFUNC-like `selector` loads `foo@GOT` and immediate `bar`, while `bar` jumps to `selector@PLT`. It exercises circular-ish IFUNC/PLT/GOT relationships.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20117.s`
Purpose: common `DEBUGLEVEL` and `_start` containing literal bytes followed by `movl $DEBUGLEVEL@GOT, %ebp`. It is a regression for GOT relocations adjacent to raw opcode bytes.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20244-1.s`
Purpose: object symbols used in absolute-immediate forms like `movl $0, bar@GOT`, `cmpl $0, foo@GOT`. It tests GOT relocations appearing as immediates, not memory operands.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20244-2.s`
Purpose: same immediate/GOT patterns but `foo` and `bar` are IFUNCs and `_start` also calls/jumps through GOT. It extends the immediate-GOT handling to STT_GNU_IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20244-3a.c`
Purpose: main driver calling `check()`. It is root for a non-PIC IFUNC/no-PLT validation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20244-3b.S`
Purpose: non-PIC checker ensuring `get_func1`, `func1@GOT`, direct calls, and `call_func2` return correct values, then prints `PASS`. It validates IFUNC GOT semantics without PC thunks.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20244-3c.S`
Purpose: non-PIC helpers `get_func1`/`call_func1` using `func1@GOT`. It is the helper side of the above checker.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20244-3d.S`
Purpose: non-PIC IFUNC definitions/resolvers returning GOT addresses of implementations. It is the provider side for the non-PIC IFUNC checker.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20244-4.s`
Purpose: `_start` loads `ifunc@GOT`; `ifunc` is an IFUNC returning `0xbadbeef`. It checks data access to IFUNC GOT entries.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-1a.c`
Purpose: main driver calling `check()`. It is root for PIC IFUNC pointer-equality tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-1b.S`
Purpose: PIC checker comparing returned function pointers, stored `func1_p/func2_p`, and call results, with optional `CHECK_PLT` semantics. It validates canonical pointer values for IFUNCs under both PLT and GOT comparison modes.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-1c.S`
Purpose: PIC helpers for `func1` plus data object `func1_p = func1`, conditionally in `.rodata` or `.data.rel`. It tests whether IFUNC addresses stored in data match runtime-resolved callable addresses.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-1d.S`
Purpose: PIC IFUNC definitions, resolvers, helper getters, and stored pointer `func2_p`. It is the provider side for the PIC pointer-equality test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-2a.c`
Purpose: main driver for the non-PIC counterpart of the same IFUNC pointer-equality test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-2b.S`
Purpose: non-PIC checker mirroring `pr20253-1b.S`, using absolute GOT references. It covers the same semantics without PC-relative thunking.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-2c.S`
Purpose: non-PIC helpers for `func1` and stored pointer `func1_p`. It is the non-PIC helper side.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-2d.S`
Purpose: non-PIC IFUNC providers/resolvers and pointer `func2_p`. It closes the non-PIC pointer-equality scenario.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-3.s`
Purpose: IFUNC `foo`, entry aliases, and data word `foo - .`. It tests relocations to IFUNC symbols in arithmetic/data contexts.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-4.s`
Purpose: `_start` loads `__start@GOT(%eax)` and `.data` contains pointer to IFUNC `foo`. It combines section-boundary GOT access with IFUNC data relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20253-5.s`
Purpose: `_start` calls `*func1@GOT(%eax)` then compares `$func1`; `func1` is IFUNC. It tests whether immediate symbol values and GOT-resolved callable targets align for IFUNCs.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20515.s`
Purpose: `bar` jumps to hidden IFUNC `foo`. It checks that local hidden IFUNC calls/jumps are handled without inappropriate PLT usage.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr20830.s`
Purpose: CFI-marked `foo` calls `func@plt` then reads `func@GOT(%ebx)`. It tests coexistence of PLT and GOT references to the same symbol in one unwind-described function.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr21168a.c`
Purpose: checks that `bar()` returns `&foo` and `bar_ifunc()` returns `0xbadbeef`, then prints `PASS`. It is runtime validation for GOT loads of both ordinary data and IFUNCs.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr21168b.S`
Purpose: PIC helpers `bar` and `bar_ifunc` load `foo@GOT` and `ifunc@GOT` via indexed GOT-base computation; `ifunc` returns `0xbadbeef`. It tests raw GOT-entry consumption for data vs IFUNC symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr21997-1a.S`
Purpose: protected data `protected` and helpers returning its value and address via `@GOTOFF`. It tests that protected data in the same DSO resolves locally.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr21997-1b.c`
Purpose: compares `protected` and `&protected` with helper results, printing `PASS` on match. It is runtime proof of protected-data locality.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr21997-1c.S`
Purpose: PIC main that accesses `protected@GOT` and calls the helper functions. It checks protected-symbol treatment from an executable importing a DSO definition.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22001-1a.c`
Purpose: global `copy` plus helpers returning its value and address. It is the DSO/provider side of copy-relocation canonical-address testing.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22001-1b.c`
Purpose: prints `PASS` if imported `copy` and helper-derived values/addresses all agree. It is runtime validation for copy-relocated data symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22001-1c.S`
Purpose: PIC main checking `copy@GOT` against helper calls, using unique-section PC thunk COMDATs. It is assembly equivalent of the copy-relocation runtime test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22115-1.s`
Purpose: weak `__ehdr_start` loaded through GOT in `_start`. It tests special linker-defined symbol behavior when declared weak by the input.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22135.s`
Purpose: `_start` loads `foo@GOT(%ecx)` for global function `foo`. It is a minimal GOT reference to a function symbol.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22782.s`
Purpose: hidden TLS object `errno` accessed via `@indntpoff` then `%gs:(%eax)`. It tests the local-exec/initial-exec indirection form for hidden TLS data.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22842a.c`
Purpose: static `test()` with internal state and `foo(void (*bar)(void))` checking callback equality to `test`. It makes canonical function-pointer identity visible across callback passing.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22842b.S`
Purpose: PIC `main` computes `test`’s address indirectly through data symbol `bar = test - .`, doubles it via GOT-base math, and passes it to `foo@PLT`. It is a tricky PIC relocation/canonical-address regression.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr22929.s`
Purpose: IFUNC `foo` plus `.gnu.build.attributes` notes describing stack protector status over address ranges, and a mergeable constant section. It tests build-attribute notes coexisting with IFUNC symbols and read-only mergeable data.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr23189.s`
Purpose: `_start` loads `__hidden_sym@GOT(%eax)`. It targets linker behavior for an externally hidden special symbol.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr23194.map`
Purpose: version script `FOO` exporting `bar` and `foobar`. It supports a versioned/GOT/common-symbol regression.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr23194.s`
Purpose: `foo@FOO` loads `foobar@GOT(%ebx)`, `bar` jumps `*foo@GOT(%eax)`, and `foobar` is a common symbol. It tests GOT and PLT handling for versioned function symbols plus common data.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr23372a.s`
Purpose: GNU property note declaring `GNU_PROPERTY_X86_COMPAT_ISA_1_USED` with zero value. It is one operand in x86 property merge/validation tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr23372b.s`
Purpose: identical used-ISA property note, likely combined with `pr23372a.s` for multi-input merging. It is a duplicate contributor case.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr23372c.s`
Purpose: GNU property note declaring `GNU_PROPERTY_X86_COMPAT_ISA_1_NEEDED` with zero value. It tests merge behavior across “used” vs “needed” property types.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr23854.s`
Purpose: 16-bit-width arithmetic/test instructions using `bar@GOT`/`foo@GOT`. It is the word-sized companion to the larger GOT-relaxation matrices.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr26869.s`
Purpose: local label `foo` pushes `__ehdr_start@GOT(%ebx)`. It is a special-symbol GOT regression.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27193b.s`
Purpose: standalone COMDAT `__x86.get_pc_thunk.bx` definition aligned to 16 bytes. It is a support object for tests around thunk-group coalescing.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27491-1.s`
Purpose: weak `__start_xx/__stop_xx` loaded via GOT, with two unique `xx` sections. It tests synthesis and GOT materialization of boundary symbols over unique sections.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27491-2.s`
Purpose: same as above plus `leal bar1@got(%ebx)`. It combines boundary-symbol GOT usage with ordinary symbol GOT usage inside unique sections.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27491-3.s`
Purpose: same boundary-symbol GOT loads but second `xx` section is retained (`"aR"`). It tests start/stop synthesis when only some unique members are retained.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27491-4a.s`
Purpose: first file with weak boundary-symbol GOT loads and one `xx` unique section. It is paired with the retained second half below.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27491-4b.s`
Purpose: second `xx` unique section marked retained. Together with `4a`, it checks cross-file effects on synthesized boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27998a.s`
Purpose: hidden IFUNC `foo` resolved to `my_foo`, and `bar` computes `foo@GOTOFF`. It tests whether hidden IFUNC symbols can be treated as local addresses.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr27998b.s`
Purpose: same as `pr27998a.s` but `foo` is not hidden/global. It is the contrasting binding case.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr28387.s`
Purpose: `main` issues a TLSDESC call for `foo`, calls `bar@PLT`, and also stores pointer to `foo` in `.data`. It combines TLS descriptor relocations with ordinary data relocations to the same symbol name.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr28870.s`
Purpose: `_start` uses `foo@GOT(%ebx)` where `foo` is absolute-equated to 2. It checks GOT treatment for absolute symbols.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr28875a.c`
Purpose: protected function `internal_f`. It is the provider half of protected-function address tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr28875b.c`
Purpose: returns `(int)&internal_f` from `main`. It checks that taking the address of a protected function is linkable and locally consistent.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr28894.s`
Purpose: uses `foo@INDNTPOFF` and defines hidden TLS `foo`. It is a compact hidden-TLS relocation regression.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr30787.s`
Purpose: `foo` jumps to `bar@PLT` then computes `func@GOT(%ebx)`. It is a mixed PLT/GOT test in one function.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr33260-2.s`
Purpose: protected data `my_data` and PIC helper `my_func` loading `my_data@GOT`. It checks whether protected data still uses GOT indirection from PIC code in the same object/DSO.

## `sources/binutils-gdb/ld/testsuite/ld-i386/pr33260.s`
Purpose: protected function `my_func`, protected data `my_data`, and `vtable` storing both in `.data.rel`; helper `f` returns `vtable@GOTOFF`. It stresses relocations to protected symbols inside vtable-like data.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-6a.c`
Purpose: `property()` prints `PASS`. It is the callable function for a GNU property note test.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-6b.c`
Purpose: `main` calls `property()`. It provides executable context for the property-note input.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-6c.S`
Purpose: GNU property note declaring stack size `0xa00000`. It checks property propagation into the final executable alongside ordinary code.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-no-copy.S`
Purpose: GNU property note `GNU_PROPERTY_NO_COPY_ON_PROTECTED` with zero payload. It tests parsing/merging of no-payload x86 properties.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-stack.S`
Purpose: GNU property note declaring stack size `0x800000`. It is another stack-size property operand.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-unsorted-1.S`
Purpose: two separate `.note.gnu.property` notes, first NO_COPY then STACK_SIZE. It checks whether ld sorts/merges multiple property notes from one object.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-unsorted-2.S`
Purpose: one note containing NO_COPY then STACK_SIZE in unsorted order. It tests validation or normalization of property items inside a single note.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-1.S`
Purpose: note with STACK_SIZE, X86_ISA_1_USED=0xa, and X86_ISA_1_NEEDED=0x3. It is a composite x86 property-merge input.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-2.S`
Purpose: note with USED=0x3 and NEEDED=0xa. It is the complementary operand for merge/conflict testing.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-3.s`
Purpose: two property notes contributing USED/NEEDED bitmasks 0x3/0xa and 0x30/0xa0. It tests multi-note accumulation across the same object.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-4a.s`
Purpose: minimal `main` returning. It is code context for a separate property-note debug object.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-4b.s`
Purpose: debug info anchor plus NO_COPY_ON_PROTECTED property note. It tests that property notes survive and debug-only content does not interfere.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-empty.s`
Purpose: architecture-width-aware property note with type `0xc0000002` and zero payload value. It is the empty-feature baseline for x86 property merging.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-ibt.s`
Purpose: same property type with value `0x1`, representing IBT enablement. It is the positive operand for CET feature tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/property-x86-shstk.s`
Purpose: same property type with value `0x2`, representing shadow stack. It is the companion CET feature operand.

## `sources/binutils-gdb/ld/testsuite/ld-i386/protected1.s`
Purpose: protected function `foo`; `bar` computes `foo@GOTOFF`. It tests local-address computation for protected functions.

## `sources/binutils-gdb/ld/testsuite/ld-i386/protected2.s`
Purpose: protected `foo`; `bar` directly calls it. It checks call relocation handling for protected functions.

## `sources/binutils-gdb/ld/testsuite/ld-i386/protected3.s`
Purpose: protected data `foo`; `bar` loads `foo@GOT(%ecx)` then dereferences. It tests data access semantics for protected objects.

## `sources/binutils-gdb/ld/testsuite/ld-i386/protected4.s`
Purpose: protected `foo`; `bar` uses `foo@GOTOFF` but omits `ret`. It is a raw relocation-form test rather than functional code.

## `sources/binutils-gdb/ld/testsuite/ld-i386/protected5.s`
Purpose: `_start` uses `foo@GOTOFF` for protected function `foo`. It is the entry-point variant.

## `sources/binutils-gdb/ld/testsuite/ld-i386/protected6.s`
Purpose: protected data `foo`; `bar` computes `foo@GOTOFF`. It checks address, not dereference, semantics for protected objects.

## `sources/binutils-gdb/ld/testsuite/ld-i386/protected7.s`
Purpose: protected data `foo`, `bar` returns `foo@GOTOFF`, and note `NO_COPY_ON_PROTECTED`. It tests whether the property affects protected-data relocation policy.

## `sources/binutils-gdb/ld/testsuite/ld-i386/reloc.s`
Purpose: two custom sections hold relocations to `.text`, then `.text` jumps `_start@plt`. It is a generic relocation reporting/section-type interaction sample.

## `sources/binutils-gdb/ld/testsuite/ld-i386/report-reloc-1.s`
Purpose: IFUNC jump table in `.data.rel.ro.local` stores both `ifunc` and `_start`. It is a relocation-report testcase mixing IFUNC and normal function targets.

## `sources/binutils-gdb/ld/testsuite/ld-i386/start.s`
Purpose: `_start` jumps `foo` and includes GNU-stack note. It is a minimal executable skeleton.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tls-def1.c`
Purpose: defines `__thread int gd = 1;`. It is TLS provider data for GD access tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tls-gd1.S`
Purpose: PIC helpers `get_gd`, `set_gd`, `test_gd` using `gd@tlsgd` and `___tls_get_addr`, with thunk COMDATs. It is the runtime machinery for General Dynamic TLS access.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tls-ld1.S`
Purpose: PIC helpers `get_ld`, `set_ld`, `test_ld` using `ld@tlsldm` and `@dtpoff`, with local `.tbss ld`. It covers Local Dynamic TLS access and runtime mutation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tls-main1.c`
Purpose: runtime driver checking GD and LD getters/setters and printing `PASS`. It validates both TLS models end-to-end.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsbin.s`
Purpose: exhaustive executable-side i386 TLS relocation matrix covering IE, LE, hidden/local/global vars, direct `%gs` access, and GOT base setup. It is a major ABI regression file for TLS relaxation from IE/GD/LD to LE in executables.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsbin.td`
Purpose: expected `.tdata` dump regex for `tlsbin` links. It is an oracle verifying TLS data layout, not executable logic.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsbin2.td`
Purpose: second expected `.tdata` dump with same pattern, likely for an alternate source combination. It validates equivalent final TLS layout.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsbindesc.s`
Purpose: executable-side TLSDESC matrix with forced alignment, covering GD->IE/LE, LD->LE, IE via GOT, and direct `%gs` access. It is the descriptor-based counterpart to `tlsbin.s`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsbindesc.td`
Purpose: expected `.tdata` dump for the TLSDESC executable test. It checks the data layout stayed unchanged despite descriptor relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsbinpic.s`
Purpose: PIC/shared-object-style TLS relocation matrix covering GD, LD, IE, hidden/local/global, with one extra `@tlsgd(%ebx)` form. It exercises relaxation opportunities in shared objects where some symbols may later bind locally.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsbinpic2.s`
Purpose: similar PIC TLS matrix but calls `___tls_get_addr` through GOT and uses varied base registers. It checks noncanonical PIC register forms and GOT-call sequences.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsdesc.s`
Purpose: exhaustive shared-object TLSDESC matrix for global, local, hidden-local, hidden-nonlocal, LD, IE, and direct `%gs` forms. It is the comprehensive i386 TLSDESC ABI testbed.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsdesc.td`
Purpose: expected `.tdata` dump for the shared-object TLSDESC test. It ensures relocations do not perturb TLS data contents/order.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsdesc1a.c`
Purpose: executable with `__thread int zzz = 20`, external TLS `yyy`, and `foo()` check, printing `PASS` on correct cross-object TLS access. It is a runtime TLSDESC/GD validation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsdesc1b.c`
Purpose: defines `__thread int yyy = 100` and `foo()` returning external TLS `zzz`. It is the shared/provider half for cross-object TLS access.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsg.s`
Purpose: `.debug_foobar` holds `a@dtpoff` for TLS symbol `a` in `.tbss`. It tests TLS relocations inside debug sections.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgd1.s`
Purpose: `_start` issues canonical `foo@TLSGD` calls to `___tls_get_addr`; `foo` is global `.tdata`. It is the standard GD TLS relocation baseline.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgd2.s`
Purpose: same as above but `foo` is not global. It contrasts local symbol handling for TLSGD.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgd3.s`
Purpose: GOT-called `___tls_get_addr` with `foo@TLSGD` using `%ecx`/`%edx` bases. It tests noncanonical register forms for GD TLS relocations.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgd4.s`
Purpose: mismatched-base variant: address built with `%edx`, call via GOT using `%ecx`. It is a negative/non-relaxable form testcase.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgdesc.s`
Purpose: mixed legacy GD (`@tlsgd`) and TLSDESC (`@tlsdesc/@tlscall`) accesses to several globals `sG*`, plus IE forms. It tests coexistence and relaxation consistency between the two TLS ABI families.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgdesc1.s`
Purpose: direct `movl foo@tlsdesc(%ebx), %eax` then `call *foo@tlscall(%eax)`. It is the simplest TLSDESC access sequence.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgdesc2.s`
Purpose: same TLSDESC call but address is formed with `leal` into `%ecx`. It covers an alternate but canonical register usage.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsie1.s`
Purpose: IE accesses via `@gotntpoff` and `@indntpoff` for global TLS `foo`. It is the main Initial-Exec TLS baseline.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsie2.s`
Purpose: `leal foo@gotntpoff(%ebx), %eax` then dereference. It checks address-of-GOT-entry forms for IE TLS.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsie3.s`
Purpose: same as `tlsie2.s` but using `%ecx`. It broadens register-form coverage.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsie4.s`
Purpose: `leal foo@indntpoff(%ebx), %eax` then dereference. It is the address-form analogue for `indntpoff`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsie5.s`
Purpose: absolute `leal foo@indntpoff, %ecx` then dereference. It is the non-base-register variant.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsindntpoff.s`
Purpose: aligned executable with one `foo@indntpoff` access guarded by a branch. It is a focused test for `indntpoff` sequence relaxation/placement.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsld1.s`
Purpose: canonical Local Dynamic `foo@TLSLDM` call to `___tls_get_addr`. It is the minimal LD TLS baseline.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsld2.s`
Purpose: GOT-called LD sequence using `%edi`. It is the noncanonical/base-register variant.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsle1.s`
Purpose: AVX-512 `kmovd` forms using `%gs:foo@tpoff`, `foo@tpoff(%eax)`, `%gs:foo@ntpoff`, and `foo@ntpoff(%eax)`. It extends Local-Exec TLS relocation coverage to mask-register instructions.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlslib.s`
Purpose: shared-library `.tdata` globals `sG1..sG8` and dummy `___tls_get_addr`. It supplies external TLS symbols for many executable/shared TLS tests.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsnopic1.s`
Purpose: non-PIC executable TLS matrix using `@indntpoff`, LE `@tpoff/@ntpoff`, direct `%gs` access, and local/hidden/global vars. It is the non-PIC analogue to `tlsbin.s`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsnopic2.s`
Purpose: hidden TLS variables `sh1..sh4` in `.tbss`. It supplies the hidden-symbol definitions used by `tlsnopic1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspic.td`
Purpose: expected `.tdata` dump for the main PIC TLS test. It validates preserved TLS layout.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspic1.s`
Purpose: comprehensive PIC TLS matrix across GD, LD, IE, local/hidden/global and hidden-nonlocal symbols. It is the core shared-object TLS ABI test for classic (non-TLSDESC) sequences.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspic2.s`
Purpose: hidden nonlocal TLS definitions `sH1..sH8` in `.tbss`. It supplies the external-hidden symbols referenced by `tlspic1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspic2.td`
Purpose: expected `.tdata` dump for alternate PIC TLS source `tlspic3.s`. It is another layout oracle.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspic3.s`
Purpose: GOT-called variant of the PIC TLS matrix, using many different base registers and call-through-GOT forms. It tests relaxation robustness for noncanonical PIC register usage.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspie1.s`
Purpose: PIE-style TLS access mixing LE `%gs:...@NTPOFF`, `@GOTNTPOFF`, and GD calls. It tests which TLS sequences can still relax in PIE executables.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspie2.s`
Purpose: `_start` takes `a@dtpoff` for local `.tbss a`. It checks whether DTPOFF is valid/diagnosed in PIE/executable context.

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlspie3.s`
Purpose: PIE with mixed NTPOFF, GOTNTPOFF, TLSLDM, and TLSGD through GOT-called `___tls_get_addr`. It is the more complex noncanonical PIE TLS variant.

## `sources/binutils-gdb/ld/testsuite/ld-i386/undefweak.s`
Purpose: `_start` jumps through pointer `.Ljmp` initialized to weak `func`. It tests unresolved weak function pointers stored in relocatable read-only data.

## `sources/binutils-gdb/ld/testsuite/ld-i386/vxworks1-lib.s`
Purpose: VxWorks-style PIC-ish function `foo` using `__GOTT_BASE__`, `__GOTT_INDEX__`, GOT data access, and PLT calls, plus local/global/external callees. It is a platform-specific relocation and TEXTREL regression.

## `sources/binutils-gdb/ld/testsuite/ld-i386/vxworks1-lib.td`
Purpose: expected dynamic section pattern containing `TEXTREL`. It validates the VxWorks library generated a text relocation.

## `sources/binutils-gdb/ld/testsuite/ld-i386/vxworks1.s`
Purpose: executable `_start` calling `foo@plt`, `sexternal@plt`, and jumping `sglobal@plt`. It is the consumer side for the VxWorks PLT/TEXTREL scenario.

## `sources/binutils-gdb/ld/testsuite/ld-i386/vxworks2.s`
Purpose: minimal `_start`/`.end _start`. It is likely a control for VxWorks entry symbol handling.

## `sources/binutils-gdb/ld/testsuite/ld-i386/warn1.s`
Purpose: function `foo` directly reads undefined `bar`. It is a small warning/undefined-symbol diagnostic testcase.

## `sources/binutils-gdb/ld/testsuite/ld-i386/weakundef1.c`
Purpose: hidden weak variable `visibility_var_weak`; `main` aborts if its address is non-NULL, else prints `PASS`. It tests that hidden weak undefined data still resolves to null, not a relocatable placeholder.

## `sources/binutils-gdb/ld/testsuite/ld-i386/zero.s`
Purpose: absolute symbol `zero == 0`. It supports expression-based assembler tests like `abs.s`.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/error1.s`
Purpose: IA-64 `_start` with `br.call ... foo#` to an undefined symbol. It is a straightforward unresolved-call diagnostic testcase with full function prologue metadata.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/local1.map`
Purpose: script making everything global except `hidden`. It supports visibility tests around IA-64 function descriptors.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/local1.s`
Purpose: small data object `foo` holds `@fptr(hidden#)`; `hidden` is a hidden IA-64 procedure. It tests whether hidden functions and their descriptors obey local-visibility rules.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/merge1.s`
Purpose: mergeable string section with duplicate `"foo"`, `.data.rel.local` pointer to one copy, huge padding, and `@ltoffx` references. It tests string merging and relocation preservation on IA-64.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/merge2.s`
Purpose: same as `merge1.s` but label order for duplicate strings is reversed. It checks deterministic merging irrespective of input order.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/merge3.s`
Purpose: duplicate `"foo"` and `"bar"` mergeable strings plus references to one copy of each and a unique `"mumble"`. It expands merge coverage to multiple duplicate groups.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/merge4.s`
Purpose: duplicate `"foo"`, `"bar"`, and `"baz"` strings with pointers and references. It broadens the merge matrix.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/merge5.s`
Purpose: like `merge4.s` but with more duplicates of `"bar"`. It stresses repeated-duplicate canonicalization.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlsbin.s`
Purpose: IA-64 executable-side TLS matrix covering IE and LE via `@tprel` on shared, exec-global, local, and hidden TLS vars. It is the architecture-specific TLS relaxation baseline.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlsbin.td`
Purpose: expected `.tdata` dump for the IA-64 executable TLS test. It is a layout oracle.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlsbinpic.s`
Purpose: IA-64 PIC TLS matrix covering GD, GD on locals, LD, and hidden-variable DTPOFF access with aligned data/text. It is the shared-object/provider TLS ABI test.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlsg.s`
Purpose: debug section contains `@dtprel(a#)` for TLS `a` in `.tbss`. It checks TLS relocations inside debug data on IA-64.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlslib.s`
Purpose: shared-library TLS globals `sG1..sG8` and dummy `__tls_get_addr#`. It supplies external TLS symbols for IA-64 TLS tests.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlspic.td`
Purpose: expected `.tdata` dump for the IA-64 PIC TLS test. It validates final TLS data contents.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlspic1.s`
Purpose: IA-64 PIC TLS matrix combining GD, GD hidden, LD, LD with hidden/nonlocal vars, and IE accesses. It is the main shared-object TLS ABI coverage file.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/tlspic2.s`
Purpose: hidden nonlocal TLS definitions `sH1..sH8` in `.tbss`. It supplies external-hidden TLS symbols for `tlspic1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-ia64/undefined.s`
Purpose: large IA-64 assembly with DWARF sections for function `function#` calling undefined `this_function_is_not_defined#`. It tests that undefined code references are handled correctly even when rich debug info is present.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/dummy.c`
Purpose: empty C file. Harness filler.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-1-local-x86.map`
Purpose: expected map snippet noting local IFUNC function `__GI_foo`. It validates ld’s reporting/classification of local internal IFUNC aliases.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-1-local-x86.s`
Purpose: local IFUNC alias `__GI_foo = foo` and `bar` calling `__GI_foo@PLT`. It tests that a non-exported internal IFUNC alias still gets correct call handling.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-1-x86.map`
Purpose: expected map snippet for hidden global `__GI_foo`. It is the exported/hidden counterpart oracle.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-1-x86.s`
Purpose: IFUNC `foo`, hidden global alias `__GI_foo`, and `bar` calling `__GI_foo@PLT`. It tests glibc-style internal IFUNC aliasing.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-10-i386.s`
Purpose: section-split i386 IFUNC test where `foo` references IFUNC via GOT, GOTOFF, PLT, direct call, and data pointer `xxx`. It stresses all major relocation types against a local sectioned IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-10-x86-64.s`
Purpose: x86-64 analogue of the above using GOTPCREL and RIP-relative forms. It checks architecture differences in IFUNC relocation lowering.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-11-i386.s`
Purpose: like `ifunc-10-i386.s` but `ifunc` is global. It contrasts local vs global IFUNC binding.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-11-x86-64.s`
Purpose: x86-64 global-IFUNC counterpart to `ifunc-11-i386.s`. Same relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-12-i386.s`
Purpose: same relocation matrix but `foo` itself is not global. It tests section GC/local symbol effects independent of IFUNC export status.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-12-x86-64.s`
Purpose: x86-64 counterpart to `ifunc-12-i386.s`. It keeps the same local/non-exported function scenario.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-13a-i386.s`
Purpose: function `foo` loads data `xxx` whose contents are pointer to external IFUNC `ifunc`. It tests data relocations to IFUNC across objects.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-13a-x86-64.s`
Purpose: x86-64 counterpart loading IFUNC address from data. Same intent.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-13b-i386.s`
Purpose: defines global IFUNC `ifunc`. It is provider side for the cross-object data-relocation test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-13b-x86-64.s`
Purpose: x86-64 provider side for the same test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-14a.s`
Purpose: `bar` jumps to hidden `foo@PLT` with no definition here. It checks whether hidden undeclared IFUNC-like references are resolved/localized correctly when definition arrives elsewhere.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-14b.s`
Purpose: defines global IFUNC `foo`. It is the provider that pairs with hidden-PLT callers.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-14c.s`
Purpose: second caller `xxx` jumping to hidden `foo@PLT`. It adds another caller TU to the same scenario.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-15-i386.s`
Purpose: function `foo` loads global IFUNC `ifunc@GOT`. It is a simple GOT access testcase for IFUNC addresses.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-15-x86-64.s`
Purpose: x86-64 GOTPCREL counterpart of the above.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-16-x86.s`
Purpose: IFUNC `fct`, hidden alias `int_fct`, resolver calling `ifunc@PLT`, and `g` jumping through `int_fct@PLT`. It tests nested IFUNC/PLT interactions through internal aliases.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-17a.s`
Purpose: common symbol `foo` emitted from an executable-style object. It is paired with an IFUNC weak `foo` to test symbol-type conflicts between common and IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-17b.s`
Purpose: weak `foo` of type IFUNC with one byte of code. It supplies the conflicting/overriding definition against the common symbol.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-18a.s`
Purpose: `.data.rel` pointer `foo_ptr` initialized to `foo`. It checks relocations to hidden IFUNC aliases.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-18b.s`
Purpose: hidden global IFUNC `foo`, alias `foo1 = foo`, and `bar` jumping to `foo1@PLT`. It tests aliasing of hidden IFUNCs in both data and control-flow relocations.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-19a.s`
Purpose: `.data.rel` pointer initialized to alias `foo1`; note the symbol/type names in directives are slightly inconsistent, making this also a parser/diagnostic edge case. It is another data-relocation-to-IFUNC-alias test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-19b.s`
Purpose: same hidden IFUNC/alias provider as `ifunc-18b.s`. It backs the alias-pointer test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-2-i386.s`
Purpose: global hidden alias `__GI_foo = foo`; `bar` calls it via PLT and reads its GOT slot. It tests both PLT and GOT behavior for glibc-style internal IFUNC aliases on i386 PIC.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-2-local-i386.s`
Purpose: same as above but alias is local, not global-hidden. It contrasts exported-vs-local internal alias handling.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-2-local-x86-64.s`
Purpose: x86-64 variant calling and taking RIP-relative address of `__GI_foo`. It tests local alias semantics on x86-64.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-2-x86-64.s`
Purpose: x86-64 variant with hidden global alias `__GI_foo`. It is the exported/internal-alias counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-20.s`
Purpose: `.data.rel` pointer to global IFUNC `ifunc` and function `bar` calling `ifunc@PLT`. It tests combined data and call relocations to the same exported IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-21-i386.s`
Purpose: executable-style object using IFUNC `foo` through GOT in call/jump/add/mov/test forms, alongside normal function `bar`. It is a broad local IFUNC relocation matrix on i386.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-21-x86-64.s`
Purpose: x86-64 analogue using GOTPCREL. Same broad relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-22-i386.s`
Purpose: same as `ifunc-21-i386.s` but `foo` is global. It checks whether export status changes relocation choices.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-22-x86-64.s`
Purpose: x86-64 global-IFUNC counterpart. Same distinction.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-23-x86.s`
Purpose: local IFUNC `foo`, entry aliases, and data pointer to `foo`. It tests that local IFUNC symbols can be the target of ordinary data relocations in executables.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-24-x86.s`
Purpose: same as above but `_start` also calls `foo@PLT`. It mixes data and call relocations to a local IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-25-x86.s`
Purpose: global IFUNC `foo`, `_start` calls `foo@PLT`, and data points at `foo`. It is the exported variant of `ifunc-24-x86.s`.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-26.s`
Purpose: resolver code `resolve_do_it` and global IFUNC alias `do_it`. It is the simplest IFUNC-definition-only testcase.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-3-x86.s`
Purpose: IFUNC `foo`, protected internal alias `__GI_foo`, and `bar` calling the alias. It checks protected visibility on internal IFUNC aliases.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-4-local-x86.s`
Purpose: local IFUNC `foo`; start aliases call `foo` directly and move `$foo` into `%eax`. It tests direct-call/immediate-address semantics for non-exported IFUNCs.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-4-x86.s`
Purpose: same but global IFUNC `foo`. It is the exported counterpart for direct-call/immediate-address handling.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-5-i386.s`
Purpose: global IFUNC `foo`; PIC start aliases call `foo@PLT` and take `foo@GOT`. It is the PIC counterpart to `ifunc-4-x86.s`.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-5-local-i386.s`
Purpose: local IFUNC version of the same PIC PLT/GOT test. It contrasts export status.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-5-local-x86-64.s`
Purpose: x86-64 local IFUNC PLT/GOTPCREL variant. Same intent.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-5-x86-64.s`
Purpose: x86-64 global IFUNC PLT/GOTPCREL variant. Same coverage.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-6-i386.s`
Purpose: protected global IFUNC `foo`; PIC start aliases call `foo@PLT` and take `foo@GOT`. It tests protected IFUNC handling.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-6-x86-64.s`
Purpose: x86-64 protected IFUNC counterpart. Same semantics.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-7-i386.s`
Purpose: hidden global IFUNC `foo`; PIC start aliases still call `foo@PLT` and take `foo@GOT`. It tests hidden IFUNC lowering choices.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-7-x86-64.s`
Purpose: x86-64 hidden IFUNC counterpart. Same semantics.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-8a-i386.s`
Purpose: PIC start aliases load undefined/global `foo@GOT`. It is the consumer half for a two-object IFUNC GOT-resolution test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-8a-x86-64.s`
Purpose: x86-64 consumer loading `foo@GOTPCREL(%rip)`. Same role.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-8b-i386.s`
Purpose: defines global IFUNC `foo`. It is provider half for the GOT-only test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-8b-x86-64.s`
Purpose: x86-64 provider half for the GOT-only test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-9-x86.s`
Purpose: global IFUNC `foo` and executable start moving `foo` immediate into `%eax`. It tests absolute/immediate symbol value semantics for exported IFUNCs.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-common-1a.c`
Purpose: common-like int `foo` and `main` printing its value. It is the consumer side for a symbol-type conflict between common data and weak IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-common-1b.c`
Purpose: defines weak IFUNC symbol `foo` resolving to `alt`. It tests whether IFUNC and common data with the same name conflict or coerce unexpectedly.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-lib.c`
Purpose: shared library exposing IFUNCs `foo` and `bar` resolving to `one` and `minus_one`. It is the provider library for canonical function-pointer/runtime IFUNC tests.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-main.c`
Purpose: compares returned/stored pointers for IFUNCs `foo`/`bar`, calls them, and prints `OK`. It is the main end-to-end runtime validation for IFUNC address canonicalization.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifuncmod5.s`
Purpose: handcrafted build-attributes note ranges over symbols `foo`, `foo_hidden`, `foo_protected`, plus visibility directives and data `global`. It tests ld’s handling of build-attribute notes that reference IFUNC-like or special-visibility symbols, though the emitted symbols themselves are ordinary functions here.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/lib.c`
Purpose: library with always-present `library_func1`, optional IFUNC `library_func2` and internal alias `__GI_library_func2`, or plain fallback `library_func2`. It is a configurable provider for shared-library IFUNC tests and internal aliasing.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr16467a.c`
Purpose: defines `sd_get_seats()` returning `"OK"`. It is the old-version implementation for a versioned IFUNC compatibility test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr16467a.map`
Purpose: version script exporting `sd_get_seats` in `LIBSYSTEMD_209`. It defines the historical version node.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr16467b.c`
Purpose: creates versioned alias `sd_get_seats@LIBSYSTEMD_209` and then redefines `sd_get_seats` as an IFUNC resolver returning the old implementation. It tests coexistence of versioned historical symbols with an IFUNC default symbol of the same public name.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr16467b.map`
Purpose: version script exporting `sd_get_seats` in `LIBSYSTEMD_208`. It sets up the version-node mismatch/compatibility scenario.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr16467c.c`
Purpose: prints result of `sd_get_seats()`. It is the runtime probe for the versioned-IFUNC hybrid.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr17154-x86.s`
Purpose: two IFUNCs `fct1/fct2`, hidden aliases `int_fct1/int_fct2`, resolvers calling `func1/func2@PLT`, and trampolines `g1/g2`. It tests multiple internal IFUNC aliases and resolver side effects in one TU.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr18808a.c`
Purpose: `main` calls `bar()` then prints `OK`. It is a runtime driver for function-pointer-to-IFUNC correctness.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr18808b.c`
Purpose: defines IFUNC `foo`, stores it in local function pointer `f`, and checks both direct and indirect calls resolve properly. It tests that taking an IFUNC address in C yields the resolved implementation pointer.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr18841a.c`
Purpose: defines `zoo()`, calls external `test()`, and prints `OK`. It is runtime harness for resolver-side external calls.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr18841b.c`
Purpose: IFUNC `foo`, `test()` checks `foo` pointer equals `foo_impl`, and resolver calls external `zoo()`. It tests resolver execution side effects and canonical function pointer identity.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr18841c.c`
Purpose: IFUNC `foo`, global pointer `pz = zoo`, `test()` calls through `foo`, and resolver calls `pz()`. It shifts the resolver dependency from direct external to data-held function pointer.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr23169a.c`
Purpose: global `func_p`; `foo()` checks both direct `func()` and `func_p()` return `0xbadbeef`. It validates that storing an IFUNC in a function pointer remains callable.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr23169b.c`
Purpose: `bar()` checks `func_p == &func`, `main()` assigns `func_p = &func`, calls `foo()`/`bar()`, prints `PASS`. It is end-to-end pointer equality/runtime-call validation for IFUNCs.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr23169c.c`
Purpose: defines `func` as IFUNC resolving to static function returning `0xbadbeef`. It is the provider for the pointer-equality test.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/pr29216.c`
Purpose: IFUNC `foo`, global `foo_ptr = foo`, helper getters, and exhaustive equality/call checks printing `PASS`. It is a concise but thorough C-only IFUNC canonicalization regression.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/prog.c`
Purpose: executable calling `library_func1/2`, checking result combinations and `global`, and printing diagnostics. It is runtime validation for the configurable shared-library IFUNC provider in `lib.c`.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/test-1.c`
Purpose: stores `library_func2` in global function pointer `fn` and calls it in `main`. It tests data initialization with an imported IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/test-2.c`
Purpose: calls `library_func2()` and declares it as IFUNC via raw asm in the consumer. It tests whether a consumer-side IFUNC type declaration affects linking.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-back.s`
Purpose: KVX far-call/goto stress case with `.text` near 0x1000 and `.foo` far away at 0x80001000, plus back-edge to `_back`. It tests veneer insertion for out-of-range calls/gotos across distant sections.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-defsym.s`
Purpose: `_start` calls absolute symbol `bar` expected from `--defsym` or script. It checks far-call veneer logic for linker-defined symbols.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-none-function.s`
Purpose: `_start` calls `bar` located far away in `.foo` without a function type. It tests whether ld still inserts a long-call veneer for non-function symbols used as call targets.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-plt.s`
Purpose: enormous `.skip` pushes `call foo` beyond PCREL27 range to the PLT stub. It verifies ld adds a long branch veneer to reach the PLT.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-section.s`
Purpose: `_start` calls two far functions in section `.foo`. It checks multi-target veneer generation.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call.s`
Purpose: simplest far `call bar` across `.text` and distant `.foo`. It is the baseline call-veneer test.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto-defsym.s`
Purpose: `_start` does far `goto bar` where `bar` is linker-defined. It tests non-call long-branch handling for defsym targets.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto-gsym.s`
Purpose: huge-range `goto bar_gsym` to a global symbol in the same section; comments state no veneer should be inserted because `goto` must not clobber call-scratch regs. It is a negative veneer test.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto-none-function.s`
Purpose: far `goto bar` into distant `.foo` without function type. It checks long-jump behavior for non-function targets.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto-plt.s`
Purpose: extreme-range `goto foo` that would target a PLT stub out of range. It checks veneer insertion for PLT jumps.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto-section.s`
Purpose: `_start` does two far gotos into distant `.foo` functions. It is the multi-target goto analogue of the call-section test.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto.s`
Purpose: simplest far `goto bar` across sections. It is the baseline goto-veneer testcase.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/limit-call.s`
Purpose: places `bar` at exactly the maximum intended call range (`0x10000000`) from `_start`. It tests boundary acceptance for encoded call offsets.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/limit-goto.s`
Purpose: same boundary-range test but for `goto`. It checks max encodable jump distance.

## `sources/binutils-gdb/ld/testsuite/ld-kvx/pcrel-reloc.s`
Purpose: weak hidden `foo`; `_start` uses `@pcrel(foo)`. It tests PC-relative relocation resolution for hidden weak symbols.

## `sources/binutils-gdb/ld/testsuite/ld-libs/lib-1.s`
Purpose: absolute global symbol `foo == 0x2000`. It is a synthetic library symbol-definition input.

## `sources/binutils-gdb/ld/testsuite/ld-libs/lib-2.s`
Purpose: absolute global symbol `bar == 0x1000`. It complements `lib-1.s` for multi-library symbol lookup tests.

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/ref1.s`
Purpose: data references `one`, `two`, and `three`. It consumes symbols from several `.gnu.linkonce` providers.

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/ref2.s`
Purpose: data reference to `four`. It adds another consumer edge into the linkonce group tests.

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/sym1.s`
Purpose: defines normal `two` and linkonce section `.gnu.linkonce.d.foo` containing COMDAT signature `foo` and symbol `one`. It is one candidate definition for the linkonce group.

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/sym2.s`
Purpose: defines normal `three` and another `.gnu.linkonce.d.foo` with signature `foo` but symbol `onex`. It tests that only one same-signature linkonce group survives.

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/sym3.s`
Purpose: defines normal `four` and yet another same-signature `.gnu.linkonce.d.foo` with symbol `oney`. It further stresses linkonce coalescing.

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/zeroeh_x.s`
Purpose: main object references linkonce functions `fn`/`fn2`, defines one linkonce function `fn`, and supplies EH tables/FDEs tied to it. It tests that when duplicate linkonce functions are discarded, associated EH data remains coherent.

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/zeroeh_y.s`
Purpose: library object defines linkonce `fn2` and alternate `fn`, with `.gcc_except_table` and `.eh_frame` entries referencing both. Critical study point is the comment: references to a discarded linkonce function in EH tables must become zeroed, not stale.
