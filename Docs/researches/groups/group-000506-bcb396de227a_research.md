## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4a-nofpu.s`
Generated SH opcode coverage source for `sh4a-nofpu`; purpose is to assemble every valid mnemonic for that ISA and no extras. Key symbols are `.text`, label `sh4a_nofpu`, and the instruction corpus split into “introduced” vs inherited ancestors; comments embed encoding templates and architecture gates like `arch_sh4a_nofpu_up`. Dependency/integration is explicit in the header: regenerated from `opcodes/sh-opc.h` via `gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl`, so linker/assembler tests depend on exact opcode tables. Risk/study: manual edits are forbidden, failures usually mean opcode metadata drift rather than test logic bugs.

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4a.s`
Generated assembler acceptance file for full `sh4a`, extending the no-FPU baseline with FPU state-change support. Important symbols are label `sh4a`, new instruction `fpchg`, and the long inherited set including SH4A-noFPU ops plus SH floating-point instructions and register transfers (`FPUL`, `FPSCR`, `frchg`, `fsca`, `ftrv`). It integrates with gas/ld SH arch tests by validating the architecture mask decisions embedded in comments. Main risk is stale generation against `sh-opc.h`; study this as a concrete map of which opcodes become available once SH4A FPU support is enabled.

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4al-dsp.s`
Generated ISA coverage file for `sh4al-dsp`, focused on SH DSP extensions layered on SH4A-noFPU. Key content is the `sh4al_dsp` label and many DSP-specific op families: control (`clrdmxy`, `setdmx`, `setdmy`, `ldrc`), dual-memory moves (`movx.*`, `movy.*`, `movs.*`), parallel packed ops (`padd`, `psub`, `pmuls`, `pabs`, `prnd`, etc.), plus DSP registers (`A0`, `X0`, `Y1`, `DSR`, `MOD`, `RE`, `RS`). Integration is again generator-driven from opcode metadata, so the file is an oracle for assembler/linker acceptance of binary-tooling-relevant DSP encodings. Risk/study: the packed-instruction comments are the real spec surface here; mismatches usually come from opcode table evolution, not local test intent.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-funcdesc-shared.s`
Minimal SH FDPIC shared-object test for `@FUNCDESC` relocation emission in data. It defines object `bar` containing `.long foo@FUNCDESC`, then a trivial function `foo`; this checks that function descriptor references are representable as data in a shared build. Dependency is the SH FDPIC ABI and linker support for function descriptors. Risk/study: value semantics are descriptor addresses, not code addresses, which matters when comparing with plain symbol relocations.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-funcdesc-static.s`
Static-executable analogue of the previous `@FUNCDESC` test. Key symbols are global object `bar`, function `foo`, and entry `_start`; the same relocation is exercised in non-shared mode. Integration role is verifying mode-dependent linker treatment of FDPIC function descriptors. Study note: having `_start` present makes this linkable as a final static image rather than only as a DSO fragment.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesc-shared.s`
Shared FDPIC test for loading a function descriptor through the GOT using PC-relative literal loading. Function `f` loads `.L1` into `r0`, indexes via `r12` (GOT base), and dereferences `foo@GOTFUNCDESC` into `r1`. Dependencies are SH FDPIC conventions and linker synthesis of GOT function-descriptor entries. Risk: this assumes the ABI meaning of `r12` as the GOT anchor.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesc-static.s`
Static counterpart of the shared `@GOTFUNCDESC` test. `_start` performs the same GOT lookup sequence, and local `foo` provides a concrete function target. Integration role is checking whether static FDPIC still materializes the expected GOT-function-descriptor relocation pattern. Study note: compare with the shared version to isolate only the final link mode difference.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesci20-shared.s`
Shared FDPIC GOT-function-descriptor test using `movi20` immediate form instead of a literal pool. Function `f` materializes `foo@GOTFUNCDESC` directly into `r0` and then dereferences through `r12`. This exercises a different relocation encoding path than the literal-pool variant. Risk/study: useful when validating linker relaxation or overflow handling for 20-bit SH immediates.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesci20-static.s`
Static-mode version of the `movi20 #foo@GOTFUNCDESC` test. `_start` is the entry point, with local `foo` as the function symbol. Integration is the same relocation check under final static linkage. Study note: contrast with non-`i20` tests to see whether only relocation form changes while ABI flow stays identical.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-goti20-shared.s`
Shared FDPIC test for `@GOT` rather than function descriptors, again using `movi20`. Function `f` computes `foo@GOT` into `r0` and loads the GOT entry via `r12`. This targets ordinary symbol-address GOT relocations under SH FDPIC. Risk: unlike `@GOTFUNCDESC`, the GOT entry semantics are raw symbol address/value oriented, so confusing the two is a common study trap.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-goti20-static.s`
Static executable version of the `@GOT` immediate test. `_start` accesses data object `foo` through a GOT entry; `foo` is a 4-byte object initialized to `1`. Integration role is verifying static FDPIC GOT handling for data symbols. Study note: this is the cleanest SH FDPIC data-symbol case in the set.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesc-shared.s`
Shared FDPIC test for `@GOTOFFFUNCDESC`, producing an offset from the GOT base rather than a GOT entry load. Function `f` loads the relocation from `.L1` into `r1` and adds `r12`, yielding the descriptor address for `foo`. Dependency is linker computation of GOT-relative function descriptor offsets. Risk/study: this path should not dereference the GOT, unlike `@GOTFUNCDESC`.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesc-static.s`
Static-mode version of the previous `@GOTOFFFUNCDESC` pattern. `_start` computes the descriptor address by adding `r12` to the relocated offset. Integration is checking GOT-offset relocation resolution in final executables. Study note: identical code shape to shared mode makes it easy to compare relocation records only.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesci20-shared.s`
Shared FDPIC `@GOTOFFFUNCDESC` test using `movi20` instead of a literal pool. Function `f` materializes the GOT-relative offset and adds `r12`; local `foo` provides the descriptor target. This covers a separate immediate relocation encoding. Risk: immediate-width constraints matter here more than in literal-pool forms.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesci20-static.s`
Static analogue of the `movi20 #foo@GOTOFFFUNCDESC` test. `_start` computes the descriptor address directly from `r12` plus relocated immediate. Integration role is static-link validation of SH FDPIC GOT-offset function-descriptor relocations. Study note: another good pair for shared-vs-static relocation diffing.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotoffi20-shared.s`
Shared FDPIC data-symbol test for `@GOTOFF` using `movi20`. Function `f` materializes `foo@GOTOFF`, then does `mov.l @(r0,r12), r1`; data object `foo` lives in `.data`. This checks direct GOT-base-relative data access rather than GOT-entry indirection. Risk/study: the second load means the computed address points at the object, not a GOT slot.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotoffi20-static.s`
Static version of the `@GOTOFF` immediate data access test. `_start` uses the same code, with a local 4-byte object `foo`. Integration role is verifying final-executable relocation folding for GOT-base-relative data addressing. Study note: compare with `@GOT` tests to distinguish offset-vs-entry semantics.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-plt.s`
Simple SH FDPIC PLT relocation test. Function `f` loads two literal-pool entries, `.L1` and `.L2`, containing `foo@PLT` and `bar@PLT`. Dependencies are linker generation of PLT entries for callable symbols. Risk/study: no calls occur here; the test isolates relocation/value production, not call execution.

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-stack.s`
Trivial SH FDPIC test stub containing only `_start: nop`. Purpose is likely a minimal linkable executable baseline for stack or ABI harness behavior elsewhere in the testsuite. There are no external dependencies beyond standard start symbol handling. Risk/study: value comes from how the linker treats the file, not from code behavior.

## `sources/binutils-gdb/ld/testsuite/ld-sh/ldr1.s`
Tiny `.text` fragment with four `nop`s. It serves as layout/input material for another SH linker test rather than expressing logic itself. Integration role is likely section-size/alignment or relocation-distance setup. Study note: meaning only emerges in combination with companion inputs.

## `sources/binutils-gdb/ld/testsuite/ld-sh/ldr2.s`
Companion SH input defining `.long bar` before label `bar:`. This creates a self-referential data relocation inside `.text`, useful for relocation or linker relaxation tests. Risk/study: symbol placement directly after the word makes the addend/layout sensitive to section concatenation.

## `sources/binutils-gdb/ld/testsuite/ld-sh/refdbg.s`
SH test for relocations embedded in debug sections. It defines `_start`, common symbol `foo`, and in `.debug_info` emits both a zero word and `.ualong foo`, forcing a debug-section symbol reference. Integration checks whether linker processes or preserves non-alloc debug relocations correctly. Risk: debug relocations can be stripped or transformed differently from loadable ones.

## `sources/binutils-gdb/ld/testsuite/ld-sh/refdbglib.s`
Library-side companion for `refdbg.s`, defining object `foo` with value `1`. Purpose is to supply the target of the debug-section reference under linking with another object/library. Integration is simple symbol resolution for the debug relocation test. Study note: the actual runtime contents are irrelevant; symbol presence and type matter.

## `sources/binutils-gdb/ld/testsuite/ld-sh/reloc1.s`
Minimal relocation test with `.word foo + 0x123` in `.data`. Important detail is the nonzero addend on an undefined symbol reference, forcing the linker to encode or diagnose that relocation flavor. Integration role is low-level SH relocation correctness. Risk/study: word-sized relocations can overflow or truncate depending on symbol placement.

## `sources/binutils-gdb/ld/testsuite/ld-sh/sh1.s`
SH call/jump relocation test using `.uses` annotations around `jsr`/`jmp` through a literal-loaded address. Symbols `foo`, `L1`, `L2`, and `bar` create a local call target via `.long bar`; `_uses` hints are important because they associate relocations with call sites for relaxation/stub logic. Integration is linker handling of SH long-call patterns and branch usage metadata. Risk/study: `.uses` is the unusual feature here and worth understanding separately.

## `sources/binutils-gdb/ld/testsuite/ld-sh/sh2.c`
Behavioral SH C test driving switch/jump-table style codegen or linker handling around many small functions. Key symbols are global `global`, trap-based `quit`, `bar`/`bar0`..`bar7`, and `foo` with a switch returning matched values while mutating `global`; `main` exhaustively verifies cases 0..8. Dependencies include external `trap` and target startup conventions. Risk/study: this is more about generated control-flow/data references than source complexity; the repeated cases are deliberate for backend/linker edge coverage.

## `sources/binutils-gdb/ld/testsuite/ld-sh/start.s`
SH startup shim providing `start`/`_start`, stack initialization, a call to `_main`, and `_trap` wrapper using `trapa #34`. Important symbols are `stack_k`, `main_k`, `_stack`, and section `.stack` marked `%nobits`; `.uses` again annotates the call site. Integration role is a bare-metal test runtime for SH tests that need `_main` and a trap-based exit path. Risk/study: linker script interaction with `.stack` and symbol `_stack` placement is essential.

## `sources/binutils-gdb/ld/testsuite/ld-sh/sub2l.s`
SH test for “subtraction of two symbols” with little-endian mode and cross-section symbol arithmetic. It defines text labels `f`, `f2`, `ff`, `L`, then emits `.long f-L`, `.long f2-L`, `.long f2`, `.long L`, `.long ff+4`; this stresses linker evaluation of same-/cross-section differences and absolute values. Integration is relocation/arithmetic correctness. Risk/study: symbol differences may become absolute only under specific section relationships, so this is a classic linker-expression case.

## `sources/binutils-gdb/ld/testsuite/ld-sh/textrel1.s`
SH text relocation producer. Function `f` loads literal `.L1`; the pool contains `g - f` and `foo@GOT`, mixing a text-relative expression with GOT relocation in `.text`. Dependencies are companion definition of `g` and linker policy on text relocations. Risk/study: this intentionally places relocatable data in executable text, which is exactly what textrel diagnostics target.

## `sources/binutils-gdb/ld/testsuite/ld-sh/textrel2.s`
Companion SH object defining hidden function `g`. Its sole role is to resolve `g` for `textrel1.s` while preserving hidden-visibility semantics. Integration is symbol binding/visibility in text relocation tests. Study note: `g` being hidden prevents interposition and affects relocation choice.

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlsbin.s`
Non-PIC SH TLS executable-side test covering IE and LE access models. Important configuration is `.tbss` with globals/locals (`bg1`, `bg2`, `bl1`, `bl2`), GOT-base setup in `r12`, then sequences for `@GOTTPOFF` on shared/global/local/hidden symbols and direct `@TPOFF` on executable-defined symbols. Dependencies include TLS library symbols like `sG3`, `sh1`, `sh2`, and SH TLS ABI use of `gbr`. Risk/study: comments encode expected relaxation paths, especially IE->LE transitions.

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlsbinpic.s`
PIC/shared-style SH TLS stress test with both `.tdata` definitions and many relocation models. Key symbols are executable TLS vars (`sg*`, `sl*`, hidden `sh*`), GOT base setup via `_GLOBAL_OFFSET_TABLE_`, and calls through `__tls_get_addr@PLT` for `@TLSGD`/`@TLSLDM`, followed by `@DTPOFF`, `@GOTTPOFF` IE, and IE->LE relaxations. Integration role is comprehensive linker relaxation validation for SH PIC TLS. Risk/study: this file is dense but comments clearly separate each expected transformation class.

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlslib.s`
Shared-library TLS provider for SH tests. It defines `.tdata` globals `sG1`..`sG8` and a dummy `__tls_get_addr` function returning immediately. Integration is supplying external TLS symbols plus a resolvable PLT target for GD/LD sequences in other SH TLS tests. Study note: `__tls_get_addr` correctness is irrelevant here; only symbol and relocation plumbing matter.

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlspic1.s`
Primary SH PIC TLS test source. It defines executable TLS globals/locals/hidden vars and then exercises GD, GD->IE, GD against local and hidden symbols, GD against hidden-but-not-local external symbols (`sH1`, `sH2`), LD with local/hidden/external-hidden vars, and IE `@GOTTPOFF` accesses. Dependencies are `__tls_get_addr@PLT`, `_GLOBAL_OFFSET_TABLE_`, and companion objects exporting `sH*`. Risk/study: this is the most complete map of SH TLS model interactions in the subset.

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlspic2.s`
Support file defining hidden TLS `.tbss` symbols `sH1` and `sH2`. Purpose is to provide hidden-but-not-local TLS symbols for `tlspic1.s` external-resolution cases. Integration is purely symbolic/visibility-based. Study note: absence of code is intentional; visibility and storage class are the test surface.

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlstpoff1.s`
SH executable test focused on `@GOTTPOFF` initial-exec access to TLS symbol `x`. Function `foo` builds `r12` from `_GLOBAL_OFFSET_TABLE_`, loads `x@GOTTPOFF`, adds `gbr`, then dereferences the TLS object. Dependencies are companion TLS definition and SH TLS IE ABI. Risk/study: the return path restores only `r12`, so this is a minimal callable probe rather than a full program.

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlstpoff2.s`
Companion file defining TLS `.tbss` symbols `x` and `y` plus function `bar` in custom section `barfn` performing the same `@GOTTPOFF` sequence. Integration role is testing multiple TLS definitions and section placement together. Risk/study: `bar` ends with `mov.l @r15+,r12` without a matching prologue save in the visible snippet, so runtime behavior is secondary to relocation generation.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1-lib.s`
SH VxWorks shared-library style PLT/GOT/TEXTREL test. `_foo` loads `___GOTT_BASE__`/`___GOTT_INDEX__`, accesses `x@GOT`, mutates `*x`, then uses `bsrf` to reach `_slocal`, `_sglobal@PLT`, and `_sexternal@PLT`; local/global function definitions and a data pointer to `_slocal` are also emitted. Integration targets VxWorks GOT-base conventions and call-stub generation. Risk/study: mixed direct/local and PLT calls in one function are the core coverage.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1-lib.td`
Expectation file for the previous SH VxWorks library test. It matches a `TEXTREL` dynamic tag entry and passes if present. Integration role is harness-side verification of linker output, not code generation. Study note: the regex makes clear the intended outcome is a text relocation, not its avoidance.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1.s`
SH executable-side VxWorks test driver. `__start` calls `_foo`, `_sglobal`, and `_sexternal` by loading their addresses from literal pool entries; it also defines `_sexternal`. Integration is validating how an executable links against the VxWorks-style library object. Risk/study: literal-pool calls here complement the library’s `bsrf`/PLT forms.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks2.s`
Minimal VxWorks SH start symbol test with `_start: rts`. Purpose is likely a skeletal final link input for entry-point or format checks. There are no relocations beyond the start symbol itself. Study note: `.end _start` matters to assemblers/linkers that use it for entry metadata.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks3-lib.s`
Macro-generated SH library emitting 511 tiny functions `foo\@`. Important configuration is `.macro entry`, `.size foo\@,4`, and `.rept 511`; this mass-produces many callable symbols. Integration role is scale testing of symbol tables, PLT/stub generation, or hash behavior. Risk/study: the unusual `\@` macro serial helps guarantee unique symbol names.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks3.s`
Companion file for the 511-function library, emitting 511 `.long foo\@` references via the same macro serial mechanism. Purpose is mass relocation/reference generation against the library’s symbols. Integration is stress-testing relocation resolution at scale. Study note: data-only consumers like this are good at exposing symbol-index overflow or table layout bugs.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks4a.s`
Tiny data filler file with `.fill 0x10`. Likely a layout/alignment companion for another VxWorks relocation test. No symbols are defined, so its role is section-size influence. Study note: with such files, section concatenation effects are the actual target.

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks4b.s`
Data-relocation arithmetic test emitting `. + 0xc`, `global + 0x1234`, and `global + 0x1234 - .`. It checks absolute/current-location math and symbol-plus-addend encoding in data. Dependency is an external `global`. Risk/study: the mixed absolute and PC-relative expressions often exercise different relocation classes.

## `sources/binutils-gdb/ld/testsuite/ld-sh/weak1.s`
SH weak-symbol resolution test. It defines data `d0`, global/weak symbol `w0`, then function `f` loads the address stored at `.L3` where `.long w0` is emitted. Integration role is verifying how a defined symbol behaves once marked weak and referenced through data relocations. Study note: because `w0` is also defined locally, this is not an undefined-weak nulling case.

## `sources/binutils-gdb/ld/testsuite/ld-shared/main.c`
Main executable for generic shared-library tests. It exports variables/functions for interposition (`mainvar`, `overriddenvar`, `main_called`, `shlib_overriddencall2`) and prints/compares values returned from many `shlib_*` APIs, including function-pointer equality checks and `SYMBOLIC_TEST`/`XCOFF_TEST` conditionals. Dependencies are the shared-library companions providing `shlib_*` symbols and standard `printf`. Risk/study: this is a behavioral harness for symbol binding, variable interposition, and function-pointer identity across DSOs.

## `sources/binutils-gdb/ld/testsuite/ld-shared/sh1.c`
Primary shared-library implementation file. It defines/uses exported vars (`overriddenvar`, `shlibvar1`, external `mainvar`, `shlibvar2`), cross-DSO calls (`main_called`, `shlib_overriddencall2`, `shlib_shlibcalled`), function-pointer roundtrips, and a local-data sanity function `shlib_check`. Integration role is exposing shared-library references that should resolve to main or peer-DSO definitions depending on symbol semantics. Risk/study: the file deliberately mixes data interposition, function interposition, and internal shared-library calls in one surface.

## `sources/binutils-gdb/ld/testsuite/ld-shared/sh2.c`
Secondary shared-library file defining `shlibvar2`, `shlib_shlibcalled`, and fallback `shlib_overriddencall2`. Purpose is to provide intra-DSO references consumed by `sh1.c`. Integration tests whether another object inside the same shared library is seen correctly and whether override behavior changes when the main program defines the same symbol. Study note: keeping some definitions in a separate object is what makes shared-library internal binding observable.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-1.c`
Driver for `@SIZE` on a hidden non-TLS object defined elsewhere. It expects exported `bar_size` to equal `10` and prints `OK` if so. Integration depends on a companion object exposing `bar@SIZE` as a pointer-valued variable. Study note: these tests treat the symbol-size value as an address-sized integer via a data symbol, not via `sizeof` in the same TU.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-10a.c`
Driver for TLS `@SIZE` plus runtime access. It expects `bar_size == 10` and that `get_bar` writes `20` into element `2`. Integration exercises both size relocation and working TLS storage. Risk/study: the dual check ensures linker metadata and runtime TLS access are both correct.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-10b.c`
TLS definition side for `size-10a.c`. It defines `__thread char bar[10]`, binds `size_of_bar` to assembler name `bar@SIZE`, and exposes `bar_size = &size_of_bar`; `get_bar` mutates the TLS array. Integration role is verifying that `bar@SIZE` is legal for TLS objects and that the produced value survives through a C pointer variable. Study note: `bar_size` is a pointer-sized value carrying the numeric size.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-1a.c`
Defines hidden non-TLS array `bar[10]`. Purpose is to provide a symbol with non-default visibility for `@SIZE` tests. Integration is straightforward symbol definition. Risk/study: hidden visibility can change relocation relaxation and whether dynamic relocations are needed.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-1b.c`
Consumer side for hidden `bar@SIZE`. It declares `extern char size_of_bar __asm__("bar@SIZE")` and exports `bar_size = &size_of_bar`. Integration is pure size-relocation materialization into data. Study note: there is no direct access to `bar`, only to its size symbol alias.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-2.c`
Runtime driver for hidden TLS `bar@SIZE`. It calls `get_bar`, checks `bar_size == 10`, and validates data writeback. Integration combines TLS runtime access with size relocation. Risk/study: same pattern as `size-10a.c`, but with hidden visibility supplied by companions.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-2a.c`
Defines hidden TLS array `bar[10]`. Purpose is to back `@SIZE` testing for a non-exported TLS symbol. Integration is storage/visibility only. Study note: hidden TLS often enables local-exec style optimizations, though the source itself does not show them.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-2b.c`
Consumer/mutator for hidden TLS `bar`. It binds `bar@SIZE` into `bar_size` and implements `get_bar` that writes into TLS storage. Integration is the executable check path for TLS size relocations. Risk/study: visibility plus TLS makes this a stricter relocation case than plain objects.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3.c`
Simple driver checking `bar_size == 10` for another hidden/static symbol variant. Integration relies on whichever companion object defines `bar@SIZE` in the same or another TU. Study note: identical main logic across these tests isolates symbol-binding differences.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3a.c`
Single-TU definition of hidden `bar[10]` plus `bar@SIZE` export as `bar_size`. Purpose is testing size relocation against a symbol defined in the same object. Integration role is local-resolution coverage. Risk/study: because definition and use are co-located, linker may resolve this earlier than cross-object cases.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3b.c`
Variant using `static char bar[10]` and local alias `bar@SIZE`; it also exposes `bar_p = bar` to keep the actual object live. This checks whether `@SIZE` works for file-local symbols. Integration is static-scope symbol handling. Study note: `bar_p` prevents the object from being entirely optimized away in some toolchains.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3c.c`
TLS analogue of same-TU hidden size relocation. It defines hidden TLS `bar[10]` and exports `bar_size` via `bar@SIZE`. Integration is local TLS size-symbol coverage. Risk/study: useful for separating TLS/non-TLS issues from cross-object issues.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-4a.c`
Driver checking `@SIZE` values for ordinary globals `bar[10]` and `foo[20]` through two accessor functions each. Purpose is verifying both global and static references to the same `@SIZE` alias value. Integration depends on companion functions `bar_size1/2` and `foo_size1/2`. Study note: identical values returned through global and static pointers test section-relocation consistency.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-4b.c`
Companion that binds `bar@SIZE` and `foo@SIZE` to both global and static pointers, then returns them through accessor functions. Important symbols are `size_of_bar`, `size_of_foo`, `bar_size_1/2`, `foo_size_1/2`. Integration is verifying relocation correctness regardless of symbol visibility of the pointer holder. Risk/study: function return type is `char *`, but callers interpret it numerically.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-5a.c`
TLS version of the multi-accessor size driver. It expects size values plus successful writes to `bar[2]` and `foo[3]`. Integration depends on TLS-aware accessors in the companion file. Study note: checking both `.tbss`-like zero-init and `.tdata`-like initialized TLS coverage in one test is the point.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-5b.c`
TLS companion defining `bar@SIZE`/`foo@SIZE` accessors and mutating the TLS arrays. Purpose is to prove that size relocation aliases and real TLS object accesses coexist. Important functions are `bar_size1/2` and `foo_size1/2`. Risk/study: returning `char *` as a size carrier is again the key ABI oddity.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-6a.c`
Direct-address test for `bar@SIZE` in the main TU. It checks `(long)&size_of_bar == 10` after `set_bar(1,20)` and also validates object access through `bar[]`. Integration covers using the size alias without an intermediate variable. Study note: `&size_of_bar` is the test expression because `size_of_bar` is declared as a pseudo-object symbol.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-6b.c`
Defines plain global `bar[10]` and mutator `set_bar`. Purpose is to supply a real object for the direct `@SIZE` alias test. Integration is trivial. Risk/study: no visibility attributes here, so this is the baseline global case.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-7a.c`
Even smaller direct-address `@SIZE` test: it only checks `(long)&size_of_bar == 10`. Purpose is to verify that the size symbol can exist without any need to touch the underlying object. Integration depends on a companion definition of `bar`. Study note: this isolates relocation/value semantics from object runtime access.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-7b.c`
Defines `char bar[10]` for the previous direct-size test. Integration is just symbol presence and size metadata emission. No runtime logic exists. Study note: simplest possible producer of `ST_SIZE` data.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-8a.c`
TLS direct-address size test. It verifies `(long)&size_of_bar == 10` and `bar[1] == 20` after mutation. Integration combines TLS runtime access and direct `@SIZE` symbol addressing. Risk/study: useful for checking that size aliases for TLS do not require thread access machinery.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-8b.c`
Defines TLS `bar[10]` and `set_bar` for the previous test. Purpose is ordinary TLS storage plus a side-effect to prove the object is usable. Integration is straightforward. Study note: this is the TLS analogue of `size-6b.c`.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-9a.c`
Conflict-style driver where the main TU defines `char bar[20]` but expects external `bar_size` to equal `20`. This is likely checking how `bar@SIZE` resolves when another TU has an incompatible declaration/definition. Integration depends on companion `size-9b.c`. Risk/study: this is a symbol-size mismatch scenario, so linker behavior is the real subject.

## `sources/binutils-gdb/ld/testsuite/ld-size/size-9b.c`
Companion defining `char bar[10]` and exporting `bar@SIZE` via `bar_size`. Purpose is to create a conflicting size producer against `size-9a.c`’s `bar[20]`. Integration is intentionally suspect to test resolution/diagnostics. Risk/study: this file is only meaningful when linked with another conflicting definition.

## `sources/binutils-gdb/ld/testsuite/ld-size/size32-1.s`
32-bit assembly test for `@SIZE` relocations in shared objects. It emits `.long` expressions using `xxx@SIZE`, arithmetic variants, and object symbols `yyy` plus undefined `zzz`. Integration role is checking dynamic/static handling of size relocations, addends, and undefined symbols in 32-bit data records. Risk/study: `@SIZE` on undefined `zzz` is deliberate and should reveal fallback/relocation behavior.

## `sources/binutils-gdb/ld/testsuite/ld-size/size32-2.s`
32-bit `@SIZE` test against TLS symbols in a shared object. It defines TLS objects `xxx` and `yyy`, then emits `.long xxx@SIZE`, `.long yyy@SIZE`, and undefined `zzz@SIZE` plus arithmetic forms. Integration checks that TLS object sizes are still ordinary size metadata from the linker’s perspective. Study note: the difference from non-TLS cases is section/type, not expected numeric result.

## `sources/binutils-gdb/ld/testsuite/ld-size/size32-3a.s`
32-bit hidden-symbol size relocation producer. It declares common `xxx` and emits `.long xxx@SIZE`. Integration is completed by another file marking `xxx` hidden. Risk/study: hidden visibility can alter whether the relocation remains dynamic in a shared object.

## `sources/binutils-gdb/ld/testsuite/ld-size/size32-3b.s`
Visibility companion marking `xxx` as hidden. Purpose is to modify symbol binding for `size32-3a.s` without redefining the symbol. Integration is linker-side symbol attribute merging. Study note: extremely small files like this exist because visibility can be tested independently of storage.

## `sources/binutils-gdb/ld/testsuite/ld-size/size64-1.s`
64-bit analogue of `size32-1.s`, using `.quad` instead of `.long`. It checks size relocations, addends, and undefined-symbol handling for 64-bit shared-object data. Integration is the same, but with 64-bit relocation classes. Risk/study: watch for sign/zero extension differences when comparing with 32-bit outputs.

## `sources/binutils-gdb/ld/testsuite/ld-size/size64-2.s`
64-bit TLS analogue of `size32-2.s`. It defines TLS `xxx` and `yyy`, then emits `.quad` size expressions including undefined `zzz`. Integration validates 64-bit TLS `@SIZE` relocations. Study note: again, TLS should not affect the numeric size, only relocation typing.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/got-def.s`
SPARC PIC helper returning the GOT base. Key symbols are `.LLGETPC0` for PC materialization and function `got`, which builds `_GLOBAL_OFFSET_TABLE_` in `%l7` and returns it in `%o0`. Integration role is validating GOT setup sequences and/or providing a callable probe in other tests. Risk/study: the `-4/+4` offsets reflect classic SPARC GOT computation idioms.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/got-hidden32.s`
32-bit SPARC PIC test for accessing hidden data via GOT-offset computation. Function `foo` computes GOT base, forms `%hi/%lo(var)`, loads the GOT entry from `[%l7+%g1]`, then loads the object value into `%i0`. Dependencies include hidden `var` defined elsewhere. Study note: because `var` is hidden, the linker may optimize relocation handling compared with default visibility.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/got-hidden64.s`
64-bit version of `got-hidden32.s`, identical except it uses `ldx` for the GOT entry. Purpose and integration are the same for 64-bit SPARC. Risk/study: pointer-width change is the only code-visible semantic delta.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop-hidden.c`
C harness for the SPARC hidden-GOT tests. It defines hidden `var = 0xdeadbeef`, calls `foo()`, and prints `PASS` if the returned value matches `var`. Integration is behavioral verification of the assembly helper’s addressing logic. Study note: the hidden attribute is critical because the test is about hidden-symbol GOT handling.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop32.s`
32-bit SPARC GOT-data-operation test using `%gdop_*` relocations. It defines visible `sym` and local `local_sym`, then function `foo` computes GOT base and performs `ld [%l7 + %l1], %i0, %gdop(sym/local_sym)` after synthesizing hi/lo pieces. Integration role is validating special GOT data-op relocation forms for visible and local symbols. Risk/study: the extra relocation annotation on the load is the central feature, not the surrounding control flow.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop32.td`
Harness expectation for `gotop32.s`. It links as shared PIC and verifies the `.data` section contents remain `12345678 deadbeef`. Integration role is confirming relocation processing does not corrupt original data layout. Study note: the test checks static data placement, not execution.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop64.s`
64-bit SPARC version of the `%gdop` test, using `ldx` for GOT entry loads. Purpose and integration match the 32-bit case. Risk/study: it specifically exercises 64-bit GOT data-op relocation encodings.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop64.td`
Expectation file for `gotop64.s`, validating `.data` contents after a 64-bit shared PIC link. It serves the same harness role as the 32-bit variant. Study note: the different address shown in objdump output reflects format/layout, not test logic.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlsg32.s`
Tiny SPARC TLS relocation-in-debug-like-section test for 32-bit mode. It defines TLS object `a` in `.tbss`, then emits `%r_tls_dtpoff32(a)` into `.debug_foobar`. Integration checks linker handling of TLS relocations in non-loadable sections. Risk/study: this is about relocation rewriting, not runtime TLS access.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlsg64.s`
64-bit analogue of `tlsg32.s`, using `%r_tls_dtpoff64(a)` and `.xword`. Purpose and integration are identical for 64-bit SPARC. Study note: another pure relocation test with no execution path.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlslib.s`
SPARC shared TLS provider and dummy resolver. It defines `.tdata` globals `sG1`..`sG8` and a trivial `__tls_get_addr` that immediately returns. Integration is to back TLS PIC/PIE tests with external symbols and a resolvable call target. Risk/study: the function body is intentionally irrelevant.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlsnopic.s`
Non-PIC SPARC TLS symbol provider. It defines hidden `.tbss` symbols `sh1`..`sh4`. Purpose is to supply executable- or local-scope hidden TLS variables for other tests. Integration is only via symbol visibility and TLS section membership.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlspic.s`
SPARC PIC TLS provider for hidden external symbols, defining hidden `.tbss` symbols `sH1`..`sH8`. It is a support object for other SPARC TLS PIC tests that reference hidden-but-not-local TLS names. Study note: no code is needed because only symbol semantics matter.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlspie32.s`
32-bit SPARC PIE TLS transformation test. It defines executable TLS vars `tls_gd`, `tls_ld`, `tls_ie`, then function `foo` exercises GD->IE for external `sG1`, GD->LE for executable `tls_gd`, LD->LE for `tls_ld`, and IE->LE for `tls_ie` using `%tgd_*`, `%tldm_*`, `%tldo_*`, `%tie_*` sequences. Integration is linker relaxation in a PIE context, with `%g7` as thread pointer. Risk/study: comments state expected model transitions explicitly and are the study roadmap.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlspie64.s`
64-bit SPARC PIE TLS version of the previous file. It uses `ldx` where pointer-sized accesses are required but otherwise exercises the same GD/LD/IE transition coverage. Integration and risks are the same. Study note: this is the 64-bit relaxation reference case.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin32.s`
32-bit SPARC “Sun” style TLS executable/shared test focusing on IE->LE and direct `%g7` access. It defines many `.tbss` globals/locals, computes hidden `_GLOBAL_OFFSET_TABLE_`, then tests `%tie_*` IE sequences for external/shared/executable/local/hidden symbols plus `%tle_*` LE sequences and direct loads/stores via `%g7`. Integration role is validating Solaris-style TLS relocation lowering in a final binary. Risk/study: comments separate ordinary IE, IE->LE, and direct-`%g7` forms cleanly.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin32.td`
Expectation file for `tlssunbin32.s`. It inspects `.tdata` contents after linking with `libtlslib32.so` and a PIC object, effectively validating TLS segment layout and merged data placement. Integration is output-data verification, not execution. Study note: the regex spans multiple offsets because the TLS image includes both executable and shared-library contributions.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin64.s`
64-bit SPARC Solaris-style TLS executable/shared test. It mirrors the 32-bit file but uses 64-bit GOT construction (`%hh/%hm/%lm/%lo`) and `ldx` for IE loads. Integration covers the same IE->LE and direct-`%g7` transformations in 64-bit mode. Risk/study: GOT base synthesis is more complex here and worth comparing with 32-bit.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin64.td`
Expectation file for `tlssunbin64.s`, checking final `.tdata` contents. Purpose is confirming 64-bit Solaris-style TLS layout after link. Study note: unlike the 32-bit `.td`, this one shows only final contiguous TLS data, making layout easier to read.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbinpic32.s`
Large 32-bit SPARC PIC/shared TLS transformation test with dense `.tdata` layout and 4K alignment to force predictable GOT/text placement. Function `fn2` exercises GD->IE for external vars, GD->LE for executable globals/locals/hidden vars, LD->LE with `%tldm`/`%tldo`, IE and IE->LE including direct `%g7` accesses. Integration is broad linker relaxation and relocation correctness under PIC. Risk/study: comments are essential; the forced page alignment exists to stabilize relocation ranges and addresses.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbinpic64.s`
64-bit SPARC counterpart to `tlssunbinpic32.s`. It retains the same GD/LD/IE/LE coverage and aligned `.tdata`, but uses `ldx` and 64-bit calling/addressing conventions. Integration and risks are unchanged apart from pointer width. Study note: compare paired instructions to see exactly where 64-bit relocation forms differ.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunnopic32.s`
32-bit non-PIC Solaris-style TLS test. It computes `_GLOBAL_OFFSET_TABLE_` directly, then exercises IE on global/hidden/local TLS vars plus LE for local and hidden vars, including direct `%g7` memory access. Integration role is non-PIC TLS relocation handling. Risk/study: because there is no `__tls_get_addr`, this file isolates IE and LE models only.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunnopic64.s`
64-bit version of the non-PIC Solaris-style TLS test. It differs mainly in GOT construction and `ldx` loads. Integration is the same IE/LE handling under 64-bit non-PIC linkage. Study note: this is a good minimal reference for `%tie_*` and `%tle_*` without GD/LD noise.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic32.s`
32-bit SPARC PIC/shared TLS stress test, broader than the “bin” variant because it references executable locals, hidden locals, and hidden external vars (`sH*`). Function `fn1` covers GD, GD->IE, GD->LE, LD for local/hidden/external-hidden symbols, IE for all visibility classes, and direct `%g7` loads/stores. Integration role is full Solaris-style PIC TLS relaxation coverage. Risk/study: this is one of the richest relocation corpus files in the subset.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic32.td`
Expectation file for `tlssunpic32.s`, checking linked `.tdata` contents after a shared PIC link. It confirms final TLS image ordering/contents rather than code motion. Study note: source list includes `tlspic.s` because hidden external TLS symbols come from there.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic64.s`
64-bit SPARC PIC/shared TLS counterpart to `tlssunpic32.s`. Same model coverage, now using 64-bit data accesses and return convention. Integration is complete relaxation coverage under 64-bit shared PIC. Risk/study: the mixed `ldx`/`ld`/`stx` operations show that data width under direct `%g7` access is part of the test surface too.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic64.td`
Expectation file for `tlssunpic64.s`, validating final `.tdata` bytes after 64-bit shared PIC link. Integration is output verification only. Study note: again, value order demonstrates merged executable/shared TLS content.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks1-lib.s`
SPARC VxWorks-style library test. Function `foo` loads `__GOTT_BASE__` and `__GOTT_INDEX__`, accesses GOT entry for `x`, increments `*x`, then calls `slocal` and `sexternal`; `sglobal`, a data pointer to `slocal`, and common `x` are also defined. Integration checks VxWorks GOT conventions, local/global/external call handling, and likely text relocations. Risk/study: direct `call sexternal` appears twice, likely probing stub sharing or relocation repetition.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks1-lib.td`
Expectation file for the SPARC VxWorks library test, matching presence of `TEXTREL`. Purpose is to assert the linker emits a text relocation in this scenario. Study note: this mirrors the SH VxWorks harness structure.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks1.s`
SPARC executable-side VxWorks driver. `_start` calls `foo`, `sexternal`, and `sglobal`, then returns; `sexternal` is defined locally. Integration is end-to-end linkage with the VxWorks-style library. Risk/study: this tests resolution and call plumbing, not computation.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks2.s`
Minimal SPARC VxWorks entry file with `_start: retl`. Purpose is likely a skeletal input for entry or relocation harness cases. No dependencies beyond entry-point recognition. Study note: `.end _start` again marks the entry symbol.

## `sources/binutils-gdb/ld/testsuite/ld-sparc/wdispcall.s`
SPARC branch/call displacement test using custom section `.wdispcall`. It defines local `bar`, aligns heavily, then in `foo` emits two `call bar` sequences, one after modifying `%o7`. Integration likely checks call relocation/stub logic across large alignment gaps and in special sections. Risk/study: the explicit `or %r1, %g0, %o7` between calls suggests sensitivity to link-time call sequence rewriting.

## `sources/binutils-gdb/ld/testsuite/ld-spu/ear.s`
SPU test for `_EAR_` symbols in TOC/overlay contexts. It defines old-style `_EAR_` symbols in `.toe`, new-style ones in `.data`, and one in a custom data subsection, all 16-byte aligned/mostly spaced. Integration role is linker recognition/processing of `_EAR_` naming conventions. Risk/study: comments show backward-compatibility with “old-style” versus “new-style” symbol forms.

## `sources/binutils-gdb/ld/testsuite/ld-spu/fixup.s`
SPU fixup/relocation test combining globals, weak undefined `undef`, and many pointer initializers in `.data`. Symbols `before`, `after`, `loc`, `glob`, `_start`, and `_end` create forward/backward references and global-vs-local addresses inside data blocks. Integration is linker fixup correctness for assorted absolute relocations. Study note: the layout is deliberately dense to expose address rewriting issues.

## `sources/binutils-gdb/ld/testsuite/ld-spu/icache1.s`
Large SPU call-graph/layout test across split function sections (`.part1`, `.part2`, etc.). Important symbols are `_start`, `f1`..`f5`, many `brsl`/`brasl`/`bra` calls, recursion, stack adjustment sequences, and large `.fill` gaps to force icache/stub/branch-range behavior. Integration likely targets linker-generated trampolines or function-splitting support. Risk/study: control-flow shape, not algorithmic meaning, is the key object of study.

## `sources/binutils-gdb/ld/testsuite/ld-spu/ovl.s`
SPU overlay-call test using special sections `.ov_a1` and `.ov_a2`. `_start` calls functions across overlay regions; helper functions use both direct branches and address materialization via `ila`/`ilhu`/`iohl`. Integration checks overlay handling, cross-overlay calls, and special `_SPUEAR_`-style addressing assumptions. Risk/study: section names themselves are the configuration surface for overlay-aware linker logic.

## `sources/binutils-gdb/ld/testsuite/ld-spu/ovl2.s`
Second SPU overlay test with `setjmp`/`longjmp`, embedded word tables referencing labels across overlay sections, and explicit `_SPUEAR_f1_a2`/`_SPUEAR_version` symbols. Purpose is to validate overlay metadata, non-alloc references, and special exported overlay entry symbols. Integration is more metadata-heavy than `ovl.s`. Risk/study: the nonalloc section and explicit version symbol suggest loader-format coordination beyond plain relocation.

## `sources/binutils-gdb/ld/testsuite/ld-spu/pic.s`
SPU PIC relocation corpus. `_start` computes a PIC base via self-call, then materializes/adjusts many symbol addresses (`before`, `after`, `_start`, `_end`, `undef`, `ext`, `loc`, `glob`) using `.reloc .,SPU_ADD_PIC,...`, performs absolute-call tests via `hbrr`/`brsl`, and emits corresponding data relocations. Integration is low-level PIC relocation correctness and addend application. Risk/study: `.reloc` directives explicitly force relocation kinds, making this a strong reference file.

## `sources/binutils-gdb/ld/testsuite/ld-spu/picdef.s`
Support file defining absolute symbols `abscall = 0x1234` and `ext = 0x5678`. Purpose is to satisfy external references in `pic.s` without adding extra sections. Integration is symbol-only. Study note: absolute definitions are useful to separate relocation encoding from section placement.

## `sources/binutils-gdb/ld/testsuite/ld-srec/sr1.c`
S-record format C test main. It mixes global/static initialized and zero-init data, string constants, and external calls `fn1`/`fn2`, then returns a sum including external vars `e1`, `e2`. Integration role is to make sure linker can emit correct S-records for ordinary C data/code patterns. Study note: `__main` is supplied as an empty stub for bare runtime compatibility.

## `sources/binutils-gdb/ld/testsuite/ld-srec/sr2.c`
Companion S-record C source defining `e1`, `e2`, and string-indexing helpers `fn1`/`fn2`. Purpose is to supply external storage/functions referenced by `sr1.c`. Integration is simple, but together the pair exercises cross-object initialized data in S-record output. Risk/study: the string access is only to keep string constants live.

## `sources/binutils-gdb/ld/testsuite/ld-srec/sr3.cc`
C++ S-record test covering constructors/destructors, static objects, copy/assignment, and minimal exception/runtime hooks. Important symbols are class `Foo`, static object `static_foo`, many dummy `__builtin_*`/`__throw`/EH functions, `__cxa_atexit`, and `__dso_handle`. Integration role is making C++-generated metadata/linkage viable in S-record output without needing a full runtime. Risk/study: many stubs exist solely to satisfy linker/runtime references from C++ front-end code generation.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-arch-c62x.s`
C6x ABI attribute test setting `.arch c62x`. Purpose is to encode architecture compatibility metadata for the linker to merge/check. Integration is attribute conflict/selection testing. Study note: `.arch` alone is the payload.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-arch-c64x+.s`
C6x architecture-attribute test for `.arch c64x+`. It participates in linker compatibility decisions among TI C6x object attributes. Study note: plus-suffixed arches are distinct compatibility classes.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-arch-c64x.s`
C6x architecture test for `.arch c64x`. Purpose and integration match the other arch files. Study note: used to probe arch-merging rules.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-arch-c674x.s`
C6x architecture test for `.arch c674x`. Integration is ABI attribute compatibility. Risk/study: mixed with other arch objects, this should drive linker diagnostics or selections.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-arch-c67x+.s`
C6x architecture test for `.arch c67x+`. Same role as peers: encode one architecture attribute choice. Study note: useful for matrix tests across close ISA variants.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-arch-c67x.s`
C6x architecture test for `.arch c67x`. Purpose is attribute emission. Integration is linker merge/conflict coverage.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-array-16.s`
C6x ABI attribute test declaring expected and actual array object alignment both as `2` (16-byte alignment in ABI encoding). Purpose is linker attribute compatibility checking. Study note: paired “expected” and actual tags are both present.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-array-4.s`
Array-alignment attribute test with both expected and actual values `1` (4-byte class). Integration is the same compatibility surface. Risk/study: values are ABI-encoded enums, not byte counts written literally.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-array-416.s`
Mixed array-alignment attributes: expected `1`, actual `2`. Purpose is negative/merge-case coverage for mismatched array alignment metadata. Study note: linker should have to choose or diagnose.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-array-48.s`
Array-alignment mismatch case with expected `1`, actual `0`. Integration is another conflict scenario. Study note: the filename encodes the intended 4-vs-8 style mismatch.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-array-8.s`
Array-alignment attribute file with both tags set to `0`. Purpose is baseline 8-byte-class metadata. Integration is attribute merge testing.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-array-816.s`
Array-alignment mismatch case with expected `0`, actual `2`. Purpose is conflict testing across wider alignment classes. Study note: filename mnemonic is the only human-friendly cue.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-compatibility-gnu.s`
C6x ABI compatibility-string test. It emits `Tag_ABI_compatibility, 1, "gnu"`, giving the linker a vendor/version compatibility record to merge. Risk/study: string payloads are part of the ABI surface.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-compatibility-other.s`
Same compatibility-tag test, but with string `"other"`. Purpose is to provoke comparison against `"gnu"` or matching peers. Integration is compatibility string handling.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-conformance-10.s`
C6x ABI conformance attribute declaring `"1.0"`. Purpose is version compatibility testing. Study note: string-valued ABI tags are common across this subset.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-conformance-11.s`
Conformance-version test for `"1.1"`. Integration is to compare with `"1.0"` or no-conformance objects. Risk/study: exact string match likely matters.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-conformance-none.s`
Deliberately emits no conformance attribute. Purpose is baseline behavior when a tag is absent. Integration is attribute-default handling. Study note: the comment is the whole payload.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-dsbt-0.s`
C6x ABI DSBT attribute set to `0`. Purpose is marking non-DSBT objects for linker compatibility logic. Study note: DSBT is central to TI shared-library models.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-dsbt-1.s`
C6x ABI DSBT attribute set to `1`, indicating DSBT usage. Integration is conflict/merge behavior against DSBT=0 objects. Risk/study: this affects relocation models in other TIC6X tests.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-pic-0.s`
C6x ABI PIC attribute set to `0`. Purpose is marking non-PIC code in metadata. Integration is linker policy around mixing PIC/non-PIC objects.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-pic-1.s`
C6x ABI PIC attribute set to `1`. It is the PIC counterpart for compatibility testing. Study note: this is metadata-only, unlike actual PIC relocation test files.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-pid-0.s`
C6x PID attribute value `0`. Purpose is process-ID/data-model metadata coverage. Integration is linker merging rules for PID attributes.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-pid-1.s`
C6x PID attribute value `1`. Same role as peers, with a different mode encoded. Study note: the set `{0,1,2}` suggests multi-mode compatibility checks.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-pid-2.s`
C6x PID attribute value `2`. Purpose is another compatibility point in the matrix. Risk/study: linker may treat some combinations as upgrades and others as conflicts.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-stack-16.s`
C6x stack-alignment metadata declaring both needed and preserved alignment as `1` (16-byte class). Purpose is ABI compatibility/merge checking. Study note: “needed” and “preserved” can differ in other cases.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-stack-8.s`
Stack-alignment attribute baseline with both tags `0`. Integration is compatible with 8-byte-class expectations. Risk/study: used against `816` and `16` variants to test merging.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-stack-816.s`
Stack-alignment mismatch-like case: needed `0`, preserved `1`. Purpose is checking whether linker accepts stronger preservation than need. Study note: this is a subtle non-symmetric metadata case.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-unknown-1000-1.s`
Unknown C6x ABI tag `1000` with integer value `1`. Purpose is linker behavior on vendor/unknown integer attributes. Integration is robustness against unrecognized tags.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-unknown-1000-2.s`
Unknown ABI tag `1000` with value `2`. It pairs with the previous file to create a mismatch on an unknown tag. Study note: useful for seeing whether linker ignores or compares unknown attributes.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-unknown-1024-1.s`
Unknown ABI tag `1024` with value `1`. Purpose is another unknown-tag handling case. Integration is similar robustness coverage.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-unknown-54-1.s`
Unknown ABI tag `54` with integer payload `1`. Purpose is to test tags in a lower numeric range that still lack named support. Study note: may probe reserved-space handling.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-unknown-55-a.s`
Unknown ABI tag `55` with string payload `"a"`. Purpose is unknown string-tag handling. Integration is distinct from integer unknown tags because payload type differs.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-unknown-71-a.s`
Unknown string-tag test: tag `71` value `"a"`. It pairs with the next file to form a mismatch. Study note: string comparison on unknown tags may still matter.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-unknown-71-b.s`
Unknown string-tag test: tag `71` value `"b"`. Purpose is conflict testing against `"a"`. Integration is attribute merging robustness.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-wchar-0.s`
C6x ABI `wchar_t` size/encoding attribute value `0`. Purpose is compatibility checking around language ABI choices. Study note: exact meaning is ABI-defined, not spelled out locally.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-wchar-1.s`
`wchar_t` attribute value `1`. Integration is pairwise compatibility testing. Risk/study: these tiny files exist only to seed linker diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-wchar-2.s`
`wchar_t` attribute value `2`. Same role as the other wchar variants. Study note: completes a small compatibility matrix.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/common.s`
C6x common-symbol test file defining small common `x` and common `y`. Purpose is linker allocation/alignment handling for `.scomm` versus `.comm`. Integration is often paired with relocation or symbol-resolution tests. Study note: alignments differ (`4,4` vs `8,4` size/alignment pairings).

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-global-rel.s`
C6x data-relocation corpus using global symbols and relative/addend forms, but omitting some full-width cases present in the non-`-rel` variant. It emits `.word/.short/.byte` references to globals like `s80000000`, `sffffffff`, `s0`, `sffff8000`, `sffffff80` with addends/subtractions. Integration checks linker handling of data relocations in “relocatable/relative” scenarios. Risk/study: narrow-width relocations here are intentional overflow boundary probes.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-global.s`
Full C6x global data-relocation coverage file. It emits word/half/byte references with extreme-valued symbols and addends, including `s80000000+0x80000000`. Integration is low-level absolute relocation correctness and overflow behavior. Study note: symbol names encode expected numeric edge cases.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-local-1.s`
Local C6x data relocation test with self-referential words at labels `a` and `b`. Purpose is verifying local symbol relocation resolution within `.data`. Integration is simple but useful as a baseline. Study note: same-section local references should fully resolve at link time.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-local-2.s`
Expanded local data relocation test with labels `c` and `d`, including `.word`, `.short`, and `.byte` self/cross references. Purpose is checking how local references of different sizes are encoded. Risk/study: half/byte local relocations are more sensitive to truncation.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/dsbt-index.s`
Minimal C6x DSBT relocation test. The single instruction loads through `$DSBT_index(__c6xabi_DSBT_BASE)` using register `B14`, directly targeting the DSBT index relocation form. Integration is linker support for DSBT-based shared-library addressing. Study note: `.nocmp` avoids assembler instruction packing noise.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/ehtype-reloc-1.s`
C6x EH type relocation test. `_start` emits `.ehtype s1` and `.ehtype s2`, while data symbol `s2` is defined locally; `s1` remains undefined. Integration checks linker handling of exception-type metadata relocations for defined and undefined symbols. Risk/study: `.ehtype` is ABI metadata, not executable code.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global-addend-1.s`
C6x GOT relocation test using load syntax with addend: `*+B14($GOT(a)+4)`. It first loads the DSBT base, then accesses GOT entry for global object `a` plus offset. Integration is linker support for GOT relocations carrying explicit addends in memory operands. Study note: object `a` is in `.neardata`, aligning with TI small-data conventions.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global-addend-2.s`
Alternative C6x GOT-addend test using `$DPR_GOT(a)+4` with `mvkl`. Purpose is to exercise the immediate-form GOT relocation path rather than memory-operand load form. Integration complements the previous file. Risk/study: `$GOT` and `$DPR_GOT` are related but distinct relocation families.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global.s`
Baseline C6x global GOT relocation test. It loads DSBT base into `B14`, then accesses `$GOT(a)` for global object `a` in `.neardata`. Integration is standard GOT relocation emission under DSBT. Study note: `.note.GNU-stack` marks the object as non-exec-stack cleanly.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-local-1.s`
Local-symbol C6x GOT relocation test for symbol `a` in `.data`. Purpose is seeing whether the linker permits/optimizes GOT access to a local data symbol. Integration is DSBT/GOT handling for non-global bindings. Study note: local GOT references can often relax more aggressively.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-local-2.s`
Same local GOT test pattern for symbol `b`. Its role is likely to vary placement/index relative to other local tests in the harness. Integration and risks match the previous file.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-global-rel.s`
C6x relocation corpus for `mvk`/`mvkl` against global symbols in a reduced/relative case. It covers `mvkl` on 32-bit-ish globals and `mvk` on 16-bit signed boundary cases (`sffff8000`, `s0-0x8000`, `s7fff`). Integration is immediate relocation encoding/overflow behavior. Study note: lack of `mvkh` is the main distinction from the full variant.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-global.s`
Full C6x immediate-relocation test using `mvkl`/`mvkh` and `mvk` against extreme-valued globals and addends. Purpose is to validate low/high-half relocation splitting and signed 16-bit immediate cases. Integration is core absolute relocation behavior for the TI backend/linker. Risk/study: filenames and symbol names encode the numeric edge each instruction targets.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-1-rel.s`
Local-symbol reduced immediate-relocation test. It uses `mvk a` and `mvkl b` with local data labels `a`, `b`, `c`, omitting high-half cases. Integration is local relocation resolution in the “rel” scenario. Study note: this is a simpler baseline than the full local variant.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-1.s`
Full local-symbol immediate-relocation test with `mvk a`, `mvkl b`, and `mvkh c`. Purpose is verifying all split-immediate forms against local data symbols. Integration is straightforward local relocation encoding. Risk/study: `mvkh` on a local symbol tests upper-half calculation after final placement.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-2-rel.s`
Second reduced local relocation case using labels `d`, `e`, `f`. It serves as another placement/layout combination for local `mvk`/`mvkl` resolution. Study note: many TIC6X tests come in pairs to vary section order or symbol offsets.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-2.s`
Full second local immediate-relocation case, adding `mvkh f-0x100`. Purpose is to test high-half computation with an explicit negative addend. Integration is local-symbol arithmetic relocation correctness. Risk/study: this addend form is more interesting than the plain label references.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcr-reloc.s`
C6x PC-relative relocation test using `$PCR_OFFSET`. It materializes offsets between labels `S0/S1` and `L1/L2/L0` via `mvk/mvkh/mvkl`, around `MVC PCE1` instructions that anchor PC meaning. Integration is linker computation of PC-relative addends across labels. Study note: the named labels make it a good reference for how `$PCR_OFFSET` pairs are constructed.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-global.s`
C6x global PC-relative branch/addkpc relocation corpus. It references globals `s7a/s7b`, `s21a/s21b`, `s10a/s10b`, `s12a/s12b` through `addkpc`, `b`, `bdec`, and `bnop`, covering multiple displacement widths. Integration is branch-range relocation correctness. Risk/study: symbol naming indicates the displacement bit width under test.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-local-1.s`
Local PC-relative relocation test with labels `f1` and `f2` in a separate text section. It exercises `addkpc`, `b`, `bdec`, and `bnop` to those local labels. Integration is same as global case but with local cross-section resolution. Study note: cross-section locals are useful for testing section-placement-sensitive ranges.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-local-2.s`
Second local PC-relative relocation test, same instructions but different ordering/reference pattern to labels `f3` and `f4`. Purpose is varying branch direction and layout. Integration remains branch/addkpc relocation handling. Study note: comparing local-1 and local-2 helps isolate forward/backward effects.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-abs-s16.s`
Intentional overflow test for signed-16-bit absolute relocation via `mvk .S1 s,a1`. Purpose is to trigger or validate linker overflow diagnostics. Integration is negative testing. Study note: there is no definition of `s` here because the harness likely supplies an out-of-range value.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-abs16.s`
Intentional overflow test for 16-bit absolute data relocation using `.short s`. Integration is linker diagnostic coverage for narrow absolute relocations. Study note: pure data form, no code path.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-abs8.s`
Intentional overflow test for 8-bit absolute relocation using `.byte s`. Purpose is even narrower overflow coverage. Study note: these files are diagnostic harness inputs, not runnable code.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-pcr-s10.s`
Intentional overflow test for 10-bit signed PC-relative branch relocation via `bdec .S2 s,b1`. Integration is linker range-check diagnostics for branch displacements. Study note: symbol name `s10` in filename reflects the relocation width.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-pcr-s12.s`
Overflow test for 12-bit PC-relative relocation using `bnop .S2 s,0`. Purpose is negative coverage of longer branch displacement encoding. Study note: same pattern as the other overflow files.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-pcr-s21.s`
Overflow test for 21-bit PC-relative `b .S2 s`. Integration is linker diagnostics for the widest branch relocation in this set. Risk/study: useful to ensure the linker diagnoses rather than silently truncates.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-pcr-s7.s`
Overflow test for 7-bit-ish `addkpc .S2 s,b1,0`. Purpose is range checking for short PC-relative addkpc relocations. Study note: pairs naturally with `pcrel-reloc-global.s`.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-sbr-s16.s`
Overflow test for signed-16 small-data/base-relative relocation using `$dpr_byte(s)`. Integration is diagnostic coverage for DPR-based addressing. Study note: this targets the small-data model rather than absolute or PC-relative relocations.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-sbr-u15-b.s`
Overflow test for unsigned-15 base-relative byte load `ldb *+b14(s),b1`. Purpose is small-data relocation range diagnostics. Study note: byte/half/word forms are split into separate files.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-sbr-u15-h.s`
Unsigned-15 small-data overflow test for halfword load `ldh`. Integration and role mirror the byte form. Study note: relocation scaling differs by access width.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-sbr-u15-w.s`
Unsigned-15 small-data overflow test for word load `ldw`. Purpose is final width variant of the DPR overflow checks. Risk/study: the encoded offset interpretation depends on operand size.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-global-rel.s`
Reduced C6x small-data/base-relative relocation corpus for global symbols. It uses `ldw/ldh/ldb *+b14(...)`, `$dpr_byte`, `$dpr_hword`, `$dpr_word`, but omits high-half forms found in the full variant. Integration is linker handling of small-data relocations in a relative/reduced context. Study note: symbol names again encode edge-case ranges.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-global.s`
Full C6x small-data relocation corpus for globals, including `mvkl/mvkh` on DPR byte/hword/word relocations. Purpose is validating full-width splitting and memory-operand encodings for small-data references. Integration is important for DSBT/small-data models. Risk/study: this is the main reference file for TIC6X DPR relocations.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-1-rel.s`
Reduced local small-data relocation test for labels `a`..`d` of decreasing size. It exercises `ldw/ldh/ldb` plus `$dpr_byte/$dpr_hword/$dpr_word` without high-half splits. Integration is local small-data relocation resolution. Study note: mixed object sizes probe scaling of each relocation class.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-1.s`
Full local small-data relocation variant, adding `mvkh` forms. Purpose is testing all split/immediate DPR relocations on local symbols. Integration matches the global full variant but without external binding. Risk/study: local symbol layout determines all final offsets, so this is a pure linker arithmetic test.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-2-rel.s`
Second reduced local DPR relocation test using labels `e`..`h`. Role is another placement/layout case to catch offset-class bugs. Study note: no semantic novelty beyond symbol positions.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-2.s`
Second full local DPR relocation file, adding `mvkh` forms and different labels `e`..`h`. Integration is the same as `local-1.s`. Study note: used to vary offsets without changing relocation types.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-1.s`
Primary TIC6X shared-library object. It defines hidden `sub1`, exported `sub0` which sets up stack/DSBT base and calls `sub`, `sub0`, `sub1`, plus near-data object `a` pointing to `sub0`, weak `g1`, object `g2` pointing to `g1`, and hidden common `c`. Integration covers DSBT-based shared calls, self-calls, hidden/local symbols, and data relocations inside a DSO. Risk/study: mixed code/data symbol semantics in one file make it a compact shared-library test surface.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-2.s`
Companion TIC6X shared-library object defining `sub` and exercising GOT/data references to weak/global/hidden symbols `a`, `b`, `c`. It loads GOT entries and a direct `c` reference after returning, making relocation presence rather than runtime execution the focus. Integration is DSO-local GOT/reference handling. Study note: some instructions appear after the `ret` delay area, which is normal for this ISA’s scheduling style and for relocation-only tests.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-app-1.s`
TIC6X application-side shared-library test. Function `fish` loads DSBT base, uses `callp`/`b` to `sub0` and itself, accesses direct and GOT forms of `a`/`b`, and materializes `$DPR_GOT` addresses; it also defines near-data `b` and weak objects `g1/g2` through `w`. Integration is executable-to-DSO call/data relocation behavior. Risk/study: it deliberately mixes direct near-data and GOT-based access to the same symbols.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-app-1r.s`
Reduced variant of the previous application test, omitting the explicit `$DPR_GOT` immediate materializations and weak-object block. Purpose is a simpler relocation surface for comparison. Integration still covers `callp`, direct branches, near-data access, and GOT loads. Study note: comparing this with `shlib-app-1.s` isolates immediate GOT relocations.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-1.s`
C6x unwind-table generation test. `_start` has CFI and `.personalityindex 3`, then a later executable section `.after` with function `__c6xabi_unwind_cpp_pr3` has no unwind info; comment states linker should insert a `cantunwind` entry for sections lacking metadata. Integration is linker synthesis of `.c6xabi.exidx`. Risk/study: this is about table construction across multiple text sections, not stack behavior.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-2.s`
Unwind-table test where the last text section already has unwind info; comment says linker should append a terminating `cantunwind` entry. Integration checks end-of-table synthesis rules. Study note: positioning of `__c6xabi_unwind_cpp_pr3` before `_start` is deliberate to affect section ordering.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-3.s`
Multi-section unwind test: `.text` has a function without unwind info, `.before` has unwind info, and `.after` has unwind info on `__c6xabi_unwind_cpp_pr3`. Purpose is verifying how linker orders and inserts unwind entries when unwound and non-unwound sections are interleaved. Risk/study: section names explicitly drive placement.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-4.s`
More complex unwind test with out-of-line handler data, mergeable table entries, and a final `foo` marked `.cantunwind`. Purpose is to verify entry merging and that output table size can be smaller than the sum of inputs. Integration is advanced `.c6xabi.exidx` linker logic. Study note: comments describe the intended merge behavior directly.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-5.s`
Minimal unwind metadata test: `_start` has one unwind entry with personality index 3, and no extra sections. Purpose is a baseline exidx generation case. Integration is simplest positive path. Study note: useful control against the more complex unwind files.

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/weak.s`
TIC6X weak-symbol relocation test. It marks `g` and `g1` weak, branches to `g`, loads through `*+B14(g1)`, materializes `g` with `mvkl/mvkh`, and emits data references to `g1` as `.long/.short/.byte`. Integration checks weak undefined/reference handling across control-flow, immediate, load, and data relocations. Risk/study: varied relocation forms make this broader than a single weak-symbol probe.

## `sources/binutils-gdb/ld/testsuite/ld-tilegx/external.s`
Tile-Gx support object defining callable symbols `external1/2`, many absolute-value globals (`external_5a`, `external_64b`, etc.), and aligned data symbol `external_data1`. Purpose is to provide relocation targets across multiple width/encoding classes. Integration is purely as a provider for `reloc.s`. Study note: the absolute constants are chosen to hit signed/unsigned boundary cases.

## `sources/binutils-gdb/ld/testsuite/ld-tilegx/reloc.s`
Tile-Gx relocation corpus. `_start` uses jumps/branches to external functions, many immediate forms (`movei`, `moveli`, `shl16insli`, `mtspr`, `mfspr`, `mm`, `shli`), PC-relative expressions against `external1`/`external_data1`, and corresponding `.data` references. Integration is exhaustive relocation encoding validation across branch, immediate, multi-halfword constant synthesis, and data relocations. Risk/study: helper macros like `hw0/hw1_last/hw3_last` are the key symbolic relocation surface.

## `sources/binutils-gdb/ld/testsuite/ld-tilepro/external.s`
TilePro support object mirroring the Tile-Gx one but with TilePro-sized absolute constants and data symbol `external_data1`. Purpose is relocation target provision. Integration is with `ld-tilepro/reloc.s`. Study note: 32-bit `external_32*` constants are architecture-appropriate variants.

## `sources/binutils-gdb/ld/testsuite/ld-tilepro/reloc.s`
TilePro relocation corpus analogous to the Tile-Gx file. It covers branches to external functions, many immediate forms (`movei`, `moveli`, `addli`, `auli`, `swadd`, `mm`, `shli`), PC-relative expressions to `external1` and `external_data1`, and corresponding data relocations. Integration is broad relocation validation for TilePro-specific encodings such as `lo16/hi16/ha16`. Risk/study: compare with Tile-Gx to see how the same concepts map to a different immediate-splitting scheme.

## `sources/binutils-gdb/ld/testsuite/ld-undefined/dummy.s`
Minimal object with one byte in `.text`. Purpose is generic filler input for undefined-symbol tests. Integration is only to satisfy linker input count or layout requirements. Study note: no symbols are exported.

## `sources/binutils-gdb/ld/testsuite/ld-undefined/entry.s`
Defines global `foo` containing one byte. Purpose is likely testing entry-symbol or undefined resolution against a known defined symbol. Integration is simple symbol provider. Study note: the file name suggests it may be used when `foo` is chosen as an entry point.

## `sources/binutils-gdb/ld/testsuite/ld-undefined/fundef.s`
Assembler undefined-symbol test matrix. It declares typed undefined function/data symbols and, under preprocessor conditionals (`BL`, `BLPLT`, `CALLPLT`, `HPPA`), emits calls/branches to them, plus data references via `.dc.a` to `undef_data`, `undef_pfun`, and `undef_notype`. Integration is harness-driven across multiple targets/relocation forms. Risk/study: symbol typing (`%function`, `%object`, notype) is the main dimension being tested.

## `sources/binutils-gdb/ld/testsuite/ld-undefined/require-defined.s`
Simple file defining `_start` and `bar` in separate text sections. Purpose is likely to pair with linker options like `--require-defined` to check that only named defined symbols satisfy requirements. Integration is mostly symbol presence and section layout. Study note: `bar` being in `.text.1` lets tests cover non-primary text sections too.

## `sources/binutils-gdb/ld/testsuite/ld-undefined/undefined.c`
C-level undefined-symbol test. Function `function()` calls undeclared external `this_function_is_not_defined()`, forcing an unresolved reference at link time. Integration is basic linker diagnostics for undefined functions from compiled C rather than assembly. Study note: no fallback or weak semantics are involved.

## `sources/binutils-gdb/ld/testsuite/ld-undefined/weak-fundef.s`
Weak undefined function test. It marks `undef_weak_fun` weak and, conditionally by target macro, emits calls/branches/PLT calls to it. Integration distinguishes weak-undefined behavior from strong-undefined diagnostics. Study note: this is the function-side counterpart to weak undefined data tests.

## `sources/binutils-gdb/ld/testsuite/ld-undefined/weak-undef.s`
Weak undefined data reference test. It declares weak `foo` and emits `.long foo` followed by a sentinel constant. Integration checks whether weak undefined data relocations resolve to zero/null rather than erroring. Risk/study: the sentinel `0x11111111` helps objdump-based verification.

## `sources/binutils-gdb/ld/testsuite/ld-unique/pr21529.s`
GNU unique-symbol regression test. It defines `a_val` as `%gnu_unique_object` and function `main` emits an address-sized reference to it. Integration checks linker handling of unique symbols, likely around bug PR21529. Study note: `%gnu_unique_object` changes symbol binding semantics across DSOs.

## `sources/binutils-gdb/ld/testsuite/ld-unique/unique.s`
Baseline GNU unique-symbol test. It defines unique object `a_val` and a trivial `main`, with a clean `.note.GNU-stack`. Purpose is simply to get a unique symbol into a link. Integration is symbol-binding correctness rather than runtime behavior.

## `sources/binutils-gdb/ld/testsuite/ld-unique/unique_empty.s`
Consumer-side unique-symbol test referencing `b_val` from `main` without defining it locally. Purpose is linking against a shared/provider object that exports a GNU unique symbol. Integration is with `unique_shared.s`. Study note: the object itself is “empty” except for the reference.

## `sources/binutils-gdb/ld/testsuite/ld-unique/unique_shared.s`
Provider of GNU unique object `b_val` for shared-link tests. Purpose is to verify that consumers see a unique symbol correctly across object/shared boundaries. Integration is with `unique_empty.s`. Study note: again, no code is necessary.

## `sources/binutils-gdb/ld/testsuite/ld-v850/split-lo16.s`
V850 relocation-splitting test for `hi()/lo()` pairs, especially `lo16` carry/no-carry cases. It emits `movhi/addi/ld.bu` sequences against symbols like `lo16_nocarry`, `split_lo16_carry`, and `odd`, with and without addends. Integration checks that linker splits low 16-bit relocations consistently when instructions are separated. Risk/study: the distinction between ordinary and `split_` symbols is the point.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/export-class-call.s`
VAX ELF visibility/export-class call test. Function `foo` calls `protected_foo`, `hidden_foo`, and `internal_foo`. Integration checks how linker handles call relocations to symbols with non-default visibilities. Study note: the companion definition file supplies the visibility attributes.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/export-class-data.s`
VAX ELF visibility test for data-like address materialization. Function `foo` uses `movab` on `protected_foo`, `hidden_foo`, and `internal_foo`, testing relocations for symbol addresses rather than calls. Integration complements the call variant. Risk/study: same visibility classes, different relocation category.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/export-class-def.s`
Defines the VAX ELF functions `protected_foo`, `hidden_foo`, and `internal_foo` with corresponding visibility directives. Purpose is to supply the visibility-annotated targets for the previous tests. Integration is pure symbol-definition metadata. Study note: all three functions are structurally identical; only visibility differs.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-aux-off.s`
Auxiliary VAX object defining `baz` as a 3-byte object. Purpose is to support GOT/local-offset tests that reference external object sizes/offsets. Integration is with `got-local-ref-off-*` tests. Study note: multi-byte size allows offset `+1` and `+2` references.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-aux.s`
Simpler auxiliary VAX object defining 1-byte `baz`. Purpose is the no-offset baseline for GOT/local tests. Integration is with `got-local-ref.s`. Study note: size is intentionally minimal.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-def-off.s`
VAX GOT/local-offset definition file with hidden and visible 3-byte objects `bar_hidden` and `bar_visible`. Purpose is to test address references with offsets against symbols of different visibilities. Integration is with `got-local-ref-off-*` consumers. Risk/study: visibility affects whether accesses can be treated as local.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-def.s`
No-offset baseline for VAX GOT/local visibility tests, defining 1-byte `bar_hidden` and `bar_visible`. Integration is with `got-local-ref.s`. Study note: same symbol names as the offset variant, but smaller objects.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-external.s`
VAX reference file using `movab` on local hidden/visible symbols and external `baz` with offsets `+1/+2`. Purpose is to test relocations for external/local objects with explicit offsets. Integration depends on companion definition/aux files. Risk/study: `baz+1` and `baz+2` distinguish plain symbol relocations from symbol-plus-addend forms.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-hidden.s`
VAX reference test emphasizing hidden local symbol offset access. Function `foo` takes addresses of `bar_hidden`, `bar_hidden+1`, `bar_hidden+2`, `bar_visible`, and `baz`. Integration checks whether hidden-symbol accesses remain local/optimizable. Study note: this is the hidden-focused counterpart to the visible/external variants.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-visible.s`
Visible-symbol offset variant of the VAX address test. It materializes `bar_visible`, `bar_visible+1`, `bar_visible+2`, plus `bar_hidden` and `baz`. Integration is to contrast visible and hidden symbol handling under the same relocation shapes. Risk/study: visible symbols may require more conservative linkage semantics.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref.s`
Baseline VAX GOT/local reference test without addends. `foo` materializes addresses of `bar_hidden`, `bar_visible`, and `baz`. Purpose is simple visibility/locality relocation coverage. Study note: compare with the `-off-*` files for addend behavior.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-hidden-pic.s`
VAX PIC PLT/locality test centered on hidden function `foo_hidden`. It calls `foo_extern`, `foo_global`, `foo_local`, `foo_hidden`, and `foo_rehidden`, probing which references can stay local versus need PLT indirection under PIC. Integration depends on companion library definitions. Risk/study: hidden visibility should suppress some PLT use.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-lib.s`
Library/provider side for VAX PLT locality tests. It defines functions `foo_extern`, `foo_local`, hidden `foo_hidden`, and `foo_rehidden`, each calling the same full set of symbols. Integration is comprehensive call-matrix coverage across visibility and locality classes inside a DSO. Study note: repeated bodies are intentional to observe how relocation type depends on caller/callee class.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-rehidden-pic.s`
PIC locality test centered on `.hidden foo_rehidden`. Same call matrix as the hidden variant, but applied to a symbol made hidden in this TU despite an external definition elsewhere. Integration checks relinking/visibility override effects. Risk/study: “rehidden” is the interesting state transition.

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local.s`
Non-hidden/local VAX PLT/locality test defining `foo_global` and `foo_local`, both calling the full symbol matrix. Purpose is baseline call relocation behavior without hidden attributes on the callers. Integration complements the PIC hidden variants. Study note: compare output with hidden/rehidden caller cases.

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_backward1.s`
Visium branch-range setup file defining `start`, `L1`, and `L2` close together. Purpose is to pair with another file that branches backward to these labels. Integration is linker resolution of `brr` across objects. Study note: this file mostly supplies targets.

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_backward2.s`
Visium branch-range consumer with a large `.rept 32767` gap, then `brr tr,L1` and `brr tr,L2`. Purpose is testing backward branch displacement limits/resolution across linked inputs. Integration depends on targets from the companion file. Risk/study: the repetition count is chosen to hit range boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_forward1.s`
Forward branch-range producer. It branches to `L1` and `L2`, then emits a large block of `nop`s so the actual labels can be supplied in another object. Integration is forward displacement testing. Study note: split-file arrangement lets the linker determine final distance.

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_forward2.s`
Companion file defining `start`, `L1`, and `L2` for the forward-branch test. Purpose is target supply only. Integration is with `brr_x_forward1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_seg.s`
Visium invalid/edge branch test crossing sections. It branches from `.text` to `L1` placed in `.data`, alongside data symbol `start`. Integration checks linker diagnostics or handling for `brr` to a non-text target. Risk/study: cross-segment branch semantics are the whole point.

## `sources/binutils-gdb/ld/testsuite/ld-visium/imm_x_seg.s`
Visium immediate-expression cross-section test. In `seg1`, it computes `bar-foo` with `moviq`; `bar` lives in `seg2`. Integration is linker handling of cross-section symbol differences inside immediates. Study note: section names rather than standard `.text/.data` make this a generic segment-arithmetic probe.

## `sources/binutils-gdb/ld/testsuite/ld-visium/reloc1.s`
Visium mixed relocation test. In `.data`, it emits byte/word/long differences and symbol refs (`data1-foo`, `text1`, `text2`, `abs1+0x10`); in `.text`, it uses `brr`, `moviq`, `movil`, `moviu`, `subi`, `addi` with `%l/%u` relocations and symbol differences. Integration is a broad survey of Visium relocation forms across code and data. Risk/study: companion `reloc2.s` provides the absolute and section symbols that complete the expressions.

## `sources/binutils-gdb/ld/testsuite/ld-visium/reloc2.s`
Support file for `reloc1.s`. It defines absolute `abs1 = 0x1000`, data symbol `data1`, text symbol `text1`, and an absolute-ish `text2 = . + 65536`. Purpose is to force interesting relocation values and section-relative expressions. Study note: `text2` is not a real label at current location; it is a computed symbol.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/common.c`
Visibility/shared-binding test for hidden global `foo`. It defines `foo`, marks it hidden via inline asm, and exposes `_start`/`__start` that return `foo`. Integration checks whether hidden data remains directly accessible and non-preemptible. Study note: tiny file, but inline `.hidden` is the key configuration.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/define.s`
Visibility-definition helper declaring data symbols `protected`, `hidden`, and `internal` as globals, with `.type` gated off for XCOFF. Purpose is to supply symbols for visibility tests in multiple object formats. Integration is symbol-definition metadata only. Study note: visibility attributes themselves are not set here; names imply how companions may mark them.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/hidden2.s`
Assembler hidden-symbol data test. It declares hidden global object `foo` and emits a self-reference via `.dc.a foo`. Integration checks hidden symbol relocation/address materialization. Study note: simple but directly probes non-default visibility on a data symbol.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/main.c`
Large shared-library visibility test harness. Depending on macros, it either does a GLIBC protected-symbol capability check or runs the full shared-library/interposition suite, printing results for variable/function visibility, weak hidden/protected cases, common symbols, protected undefineds, and optional protected data/function pointer identity checks. Dependencies are many `shlib_*` and `visibility_*` symbols from companion DSOs plus macro-driven variants (`HIDDEN_TEST`, `PROTECTED_TEST`, `WEAK_TEST`, etc.). Risk/study: the conditional structure is the test matrix; behavior differences come from build configuration, not alternate source files.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/sh1.c`
Primary shared-library source for visibility tests. It combines the baseline shared-library functionality from `ld-shared/sh1.c` with extensive visibility-specific code: definitions or externs for `visibility`, `visibility_var`, hidden/protected asm annotations, weak hidden/protected variants, function-pointer/value accessors, common/weak visibility checks, and optional protected `shared_data/shared_func` helpers. Integration is the core DSO under test for symbol preemption/visibility semantics. Risk/study: macro combinations (`HIDDEN_*`, `PROTECTED_*`, `WEAK_TEST`, `SHARED`) radically change symbol binding expectations, so read comments and preprocessor guards closely.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/sh2.c`
Secondary shared-library source defining `shlibvar2`, `visibility_com`, `shlib_shlibcalled`, and optionally visibility-related symbols/functions when `DSO_DEFINE_TEST` or `HIDDEN_WEAK_TEST` is enabled. It also provides non-shared fallbacks for `overriddenvar`, `shlib_overriddencall2`, and `shared_data`. Integration is to supply alternate definitions that should or should not satisfy non-default-visibility references from `sh1.c`. Study note: this file is mainly about which definitions must not interpose across visibility boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/sh3.c`
Tiny file defining `main_hidden_data` and `main_hidden_func`. Purpose is to provide hidden-ish main-program symbols for weak-hidden tests in another file. Integration is with `test.c`. Study note: definitions are ordinary here; hiding is applied by the consumer declaration side.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/test.c`
Weak hidden-main-symbol test. It declares `main_hidden_data` and `main_hidden_func` weak and hidden via asm, then `_start` checks both resolve to null/zero. Integration is verifying that hidden weak undefined references in the main program behave as absent, not accidentally bound. Risk/study: the null-function-pointer comparison is the interesting edge.

## `sources/binutils-gdb/ld/testsuite/ld-vsb/undef.s`
Pure visibility-attribute declaration file, marking undefined symbols `protected`, `hidden`, and `internal` with corresponding attributes. Purpose is to test linker handling of visibility on undefined references. Integration is metadata-only. Study note: no symbol uses are needed; declarations alone can affect symbol table state.

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/plt-mips1.s`
Minimal MIPS VxWorks PLT/GOT access test: `lw $25,%call16(Foo)($28)`. Purpose is to ensure `%call16` relocation processing under VxWorks. Integration is purely relocation-based. Study note: `$25`/`$28` are the conventional call/GOT registers.

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/rpath-1.s`
Minimal symbol provider for VxWorks rpath-related tests, defining global `foo`. Integration is likely only to create a non-empty shared object or library. Study note: no code or data beyond the symbol.

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/tls-1.s`
VxWorks TLS metadata test. It defines TLS data object `i` in `.tls_data` and a corresponding descriptor object `__tls__i` in `.tls_vars` containing pointer, module index placeholder, and size `4`. Integration checks VxWorks TLS variable descriptor section conventions. Study note: `__tls__i` is the ABI-relevant symbol, not just `i`.

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/tls-2.s`
Duplicate-style VxWorks TLS descriptor test for another object file. Purpose is likely multi-object merging of identical TLS patterns. Integration and structure are identical to `tls-1.s`. Study note: repetition is useful for linker combining behavior.

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/tls-3.s`
VxWorks TLS test with two TLS data objects `i` and `j` and two descriptors `__tls__i`/`__tls__j`. Purpose is verifying multiple TLS vars and descriptors in one input. Integration checks section merging and descriptor emission. Risk/study: `.tls_data` and `.tls_vars` are marked `"a"` here, highlighting section-flag handling.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/32bit.s`
x86-64 testsuite file for 32-bit code using many `@GOTOFF` relocations to `.rodata` labels `.LC0`..`.LC33`. Function `foo` repeatedly does `leal .LCn@GOTOFF(%ecx), %eax`, exercising a large count of 32-bit GOT-offset relocations. Integration is linker handling of many local GOTOFF references in i386-like PIC code. Study note: the many constants are mainly there to create relocation volume.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/64bit.s`
Extremely small x86-64 file containing `bar: call foo`. Purpose is likely a cross-file call-relocation baseline. Integration depends on external `foo`. Study note: code simplicity isolates the call relocation.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/align-branch-1.s`
x86-64 TLS/local branch-alignment test. `_start` includes a branchy sequence plus `bar@tlsld(%rip)` / `__tls_get_addr@PLT` / `bar@dtpoff(%rax)` accesses, then defines TLS variable `bar` in `.tdata`. Integration mixes TLS LD model relocations with short branches, likely to test alignment-sensitive relaxation. Risk/study: branch placement around TLS call sequences can affect linker padding or relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/apic.s`
Intel-syntax x86 file defining `_start`, `apic_read`, and `apic_write` using `APIC_BASE` symbolic memory operands. Purpose is to force relocations against a memory-mapped constant base symbol. Integration is likely absolute relocation handling in Intel syntax. Study note: `APIC_BASE` is undefined here on purpose.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/apx-load1.s`
Large x86-64 APX relocation corpus. It defines local `bar`, global `foo`, then `_start` exercises dozens of `@GOTPCREL` memory forms across classic and APX/EVEX/NF instructions, including loads, stores, ternary forms, `imul`, and `pushq`; both local and global symbols are referenced. Integration is linker support for GOTPCREL relocation application across new instruction encodings and operand directions. Risk/study: this is very tooling-relevant because instruction encoding diversity, not semantics, is the actual test target.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/call1.s`
Minimal x86-64 indirect-call GOT test. `_start` does `call *foo@GOTPCREL(%rip)` to function `foo`. Integration checks linker relaxation or preservation of GOT-indirect calls. Study note: unlike direct `call foo`, this explicitly tests function-pointer style PLT/GOT behavior.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/compressed1.s`
Handwritten/compiled x86-64 DWARF-containing assembly with debug sections, line info, pubnames/pubtypes, aranges, and mergeable `.debug_str`. Function `foo` just jumps to `bar`, but the real purpose is linker handling of compressed/debug sections and relocations among them. Integration is debug info preservation/rewriting. Risk/study: the data-heavy debug sections matter far more than the code.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/copyreloc-lib.c`
Tiny shared-library side defining global `a_glob = 2`. Purpose is to provide a copy-relocation candidate for the main executable test. Integration is with `copyreloc-main.S`. Study note: value `2` is the runtime check sentinel.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/copyreloc-main.S`
Executable-side copy relocation check. `main` compares `a_glob(%rip)` against `2` and returns nonzero if different. Integration is verifying that the main executable sees the copied data symbol correctly from the shared library. Study note: no libc needed; return code encodes pass/fail.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/discarded1.s`
x86-64 discarded-section/GOT relocation test. `_start` performs `divq x@GOTPCREL(%rip), %rax`, and data symbol `x` is defined in `.data`. Purpose is to see how relocations behave when sections or symbols may be discarded by the linker. Risk/study: `divq` with memory operand is just a carrier for a GOTPCREL relocation.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dt-relr-1.s`
x86-64 DT_RELR-related relocation test. It has a call to `func1@PLT`, a GOTPCREL reference to `__ehdr_start`, and two writable sections `.bar` and `.foo` each containing pointers to `data1` and `__ehdr_start`. Integration checks relative relocation packing and treatment of special symbols like `__ehdr_start`. Study note: multiple writable sections create candidate RELR runs.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dt-relr-2.s`
Expanded DT_RELR test defining `func1`, `func2`, `func3` and adding another PLT call. Like the previous file, it emits writable pointers to `data1` and `__ehdr_start`. Purpose is likely comparing RELR packing with more symbol diversity and call relocations present. Study note: code symbols are globals to influence dynamic symbol tables too.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dummy.s`
Dummy x86-64 input containing only `.note.GNU-stack`. Purpose is a harmless companion input for tests needing an extra object. Integration is non-exec-stack metadata only. Study note: no code or data.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarf4.s`
GCC-generated x86-64 DWARF4 assembly for a small function `foo` calling `bar`. The important content is not runtime code but rich `.debug_info`, `.debug_abbrev`, `.debug_loc`, `.debug_aranges`, and location lists showing optimized variable tracking (`p`, `local`) and GNU call-site records. Integration is linker/debug-info relocation preservation under DWARF4. Risk/study: this is a high-value reference for optimized-debug location list structures.

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarf5a.s`
GCC-generated x86-64 DWARF5 assembly for `main` using global `global` and calling `foo(1)`/`foo(2)`. Key symbols include `.debug_info`, `.debug_loclists`, `.debug_rnglists`, and modern DWARF5 constructs like `DW_TAG_call_site`; runtime code is secondary. Integration is linker handling of DWARF5 ranges/location lists and symbol relocations. Study note: compare with `dwarf4.s` to see the DWARF4->DWARF5 structural shift.


