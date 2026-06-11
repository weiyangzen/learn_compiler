## `sources/llvm-project/llvm/test/MC/COFF/cv-inline-linetable.s`
Purpose: regression test for COFF CodeView inline line table emission with nested inline sites and top-level line tables. Important symbols/directives: `"?baz@@YAXXZ"`, `.cv_file`, `.cv_func_id`, two `.cv_inline_site_id`s, `.cv_inline_linetable`, hand-authored `.debug$T/.debug$S` records, and `FileCheck` assertions over `llvm-readobj`, `llvm-objdump`, and `llvm-pdbutil`; integration is MC-to-CodeView symbol/line encoding, with risk around precise code offsets/line deltas and nested-inline annotation ordering.

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc-cross-section.s`
Purpose: negative test that `.cv_loc` entries for one function cannot span multiple sections. Important pieces are `.cv_loc` before and after switching from `.text` to `.data`, plus `.cv_linetable`; dependency is `llvm-mc` diagnostics, and the study point is that CodeView function line tracking is section-local, so cross-section function bodies must be rejected.

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc-unreachable-2.s`
Purpose: regression for `.cv_loc` handling when inline-covered code has unreachable/end-of-function regions and unrelated code later in the same section. Important symbols are `_callit`, inlinee type `4098`/`do_exit`, `Ltmp0..Ltmp2`, `.cv_inline_linetable`, extra trailing `retl` in a second `.text`, and `llvm-pdbutil dump -il -symbols`; risk is negative label-difference/assertion bugs when a `.cv_loc` binds tightly to the next instruction.

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc-unreachable.s`
Purpose: same core regression as `cv-loc-unreachable-2.s` without extra trailing code, checking inline site annotations through an early `retl` and a no-return call path. Important directives are `.cv_fpo_proc`, `.cv_loc`, `.cv_inline_linetable`, and hand-built `.debug$S/.debug$T`; integration is CodeView inline-site annotation synthesis, with risk around zero-length or unreachable ranges after the extra `.cv_loc`.

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc.s`
Purpose: tests ordinary `.cv_loc` line table generation across a main file and an included file. Important configuration is two `.cv_file` entries (`a.c`, `t.inc`), one `.cv_func_id`, and alternating `.cv_loc` records that should produce multiple filename segments in `FunctionLineTable`; integration is MC CodeView filename/column/is-stmt encoding, with risk around included-file boundaries and statement flag propagation.

## `sources/llvm-project/llvm/test/MC/COFF/cv-string.s`
Purpose: verifies `.cv_string` convenience emission inside COFF FPO data and that dumpers print the resulting string fields. Important symbols are `_f`, the frame-data subsection (`245`), and `.cv_string "abc = def = ghi = "` before `.cv_stringtable`; integration is manual FPO authoring support, with risk around string-table placement and open-coded frame-data layout.

## `sources/llvm-project/llvm/test/MC/COFF/diff.s`
Purpose: checks when COFF resolves same-section label differences eagerly and when it must preserve relocations, especially for function-typed symbols. Important symbols are `X/Y`, `_foobar`, `_baz`, `_rust_crate`, and expressions like `_foobar-_rust_crate`; integration is COFF relocation folding policy, with the main study note that function symbols keep relocations for VC linker compatibility (`/guard:cf`, `/incremental`).

## `sources/llvm-project/llvm/test/MC/COFF/dwarf5lineinfo.s`
Purpose: verifies DWARF v5 `.debug_line` relocations in COFF/Windows GNU objects. Important directives are `.file`, `.loc`, `main: retq`, and `llvm-readobj -r`; integration is DWARF line-table section emission, with risk around correct relocation kinds to `.debug_line_str` and `.text`.

## `sources/llvm-project/llvm/test/MC/COFF/dwarf64-err.s`
Purpose: negative test that `-dwarf64` is rejected for `x86_64-unknown-windows-gnu`. Dependency is only `llvm-mc` diagnostics; integration role is guarding unsupported DWARF format on this target, and the study note is that the failure is target-policy, not syntax-related.

## `sources/llvm-project/llvm/test/MC/COFF/early-dce.s`
Purpose: ensures unused non-text sections are eliminated in a minimal debug-enabled COFF object. Important content is only `.rdata` with `data:` and the `llvm-readobj -S --symbols` check that only `.text` remains; integration is early dead-section elimination in MC/object writing, with risk around debug mode keeping otherwise-empty sections alive.

## `sources/llvm-project/llvm/test/MC/COFF/eh-frame.s`
Purpose: checks that `.cfi_startproc/.cfi_endproc` on i686 COFF produce a `.eh_frame` section with expected flags. Important symbol is `_main`; integration is CFI-to-COFF section emission, and the study note is that COFF still carries `.eh_frame` as initialized read-only data here.

## `sources/llvm-project/llvm/test/MC/COFF/feat00.s`
Purpose: validates absolute external symbol handling for the special `@feat.00` name. Important symbols are `"@feat.00" = 123` and `.globl @feat.00`; integration is COFF symbol-table encoding for feature markers, with minimal risk beyond preserving absolute value and external storage class.

## `sources/llvm-project/llvm/test/MC/COFF/file.s`
Purpose: tests `.file` COFF debug/file symbols, including multiple auxiliary entries and round-tripping through asm output. Important configuration is three `.file` directives of different lengths and both `llvm-objdump -t` and `llvm-readobj --symbols`; integration is `.file` aux-record packing in COFF symbol tables, with risk around string padding/splitting across aux entries.

## `sources/llvm-project/llvm/test/MC/COFF/invalid-def.s`
Purpose: negative parser test for nested or unterminated `.def` blocks. Important directives are three consecutive `.def`s without `.endef`; integration is assembler state management, with risk being silent symbol-definition corruption if this state machine regresses.

## `sources/llvm-project/llvm/test/MC/COFF/invalid-endef.s`
Purpose: negative parser test for stray `.endef`. It depends only on `llvm-mc` diagnostics and guards the symbol-definition state machine against unmatched terminators.

## `sources/llvm-project/llvm/test/MC/COFF/invalid-scl-range.s`
Purpose: checks range validation for `.scl` storage-class values inside a `.def`. Important directives are `.scl 1337` and `.scl 9001`; integration is COFF symbol metadata validation, with study note that this is numeric-range enforcement rather than contextual misuse.

## `sources/llvm-project/llvm/test/MC/COFF/invalid-scl.s`
Purpose: negative test that `.scl` cannot appear outside a `.def/.endef` symbol-definition block. Integration is parser context checking; risk is misplaced storage-class state leaking into later symbols.

## `sources/llvm-project/llvm/test/MC/COFF/invalid-type-range.s`
Purpose: checks numeric range validation for COFF `.type` values inside a symbol definition. Important directive is `.type 65536`; integration is symbol metadata validation, with no broader dependencies beyond `llvm-mc`.

## `sources/llvm-project/llvm/test/MC/COFF/invalid-type.s`
Purpose: negative test that `.type` outside a `.def` is rejected. It exercises parser context rules for COFF-specific `.type`, separate from ELF `.type` behavior.

## `sources/llvm-project/llvm/test/MC/COFF/label-undefined.s`
Purpose: verifies assembler labels beginning with `L` cannot remain undefined in COFF expressions. Important instructions are `movl Lundefined, %eax` and `movl Lundefined2, %eax`; integration is symbol classification/undefined-symbol diagnostics, with risk around treating temporary labels like externals.

## `sources/llvm-project/llvm/test/MC/COFF/linkonce-invalid.s`
Purpose: negative coverage for malformed `.linkonce` usage. Important cases include unknown COMDAT type, extra operands, missing associative target, and double-application on `multi`; integration is section/COMDAT directive parsing, with study value in enumerating exact failure modes.

## `sources/llvm-project/llvm/test/MC/COFF/linkonce.s`
Purpose: checks valid `.linkonce` mappings to COMDAT section characteristics and auxiliary section-definition selection codes. Important sections are `s1`..`s8` and `.foo$bar`; integration is COFF COMDAT emission, with risk around mapping textual policies (`one_only`, `same_size`, `newest`, etc.) to correct symbol aux fields.

## `sources/llvm-project/llvm/test/MC/COFF/lit.local.cfg`
Purpose: lit gating/config for this COFF test directory. Important config is `config.unsupported = True` unless `"X86"` is in `config.root.targets`, plus `.py` suffix enablement; integration role is harness selection, with low risk beyond accidentally skipping/including the suite.

## `sources/llvm-project/llvm/test/MC/COFF/lset0.s`
Purpose: checks visibility of absolute symbol assignments and that non-global aliases stay local. Important symbols are `not_global = 123`, `global = 456`, `Llocal = 789`; integration is COFF symbol export policy for assignment-created symbols, with risk around temporary/local naming rules.

## `sources/llvm-project/llvm/test/MC/COFF/offset.s`
Purpose: validates symbol aliases to a section symbol plus offset (`test1_zed = test1_foo + 1`). Integration is COFF symbol-table value/section recording for offsetted globals, with risk around collapsing the alias into an absolute instead of section-relative symbol.

## `sources/llvm-project/llvm/test/MC/COFF/pr23025.s`
Purpose: regression for relocations against globals aliased to offsets inside a COMDAT `.rdata` section. Important symbols are `Lbar`, `zed = Lbar+1`, `zed2 = Lbar`, and RIP-relative `leaq`; integration is AMD64 `REL32` relocation emission through alias expressions, with risk around dropping the +1 offset or section/leader confusion.

## `sources/llvm-project/llvm/test/MC/COFF/pr28462.s`
Purpose: ensures repeated `.set` redefinitions are snapshotted at use sites. Important sequence is `.set var, 42; .long var; .set var, 19; .long var`; integration is expression evaluation timing, with the study note that later redefinition must not retroactively rewrite earlier emitted data.

## `sources/llvm-project/llvm/test/MC/COFF/relax-reloc.s`
Purpose: crash regression for relaxable relocation creation on COFF. Important instructions reference `bar` through `%eax`/`%rip`; integration is relocation-path robustness rather than exact object semantics, with the only risk being backend assumptions imported from ELF/Mach-O relaxation code.

## `sources/llvm-project/llvm/test/MC/COFF/relocation-imgrel.s`
Purpose: tests `@imgrel`/`.rva` lowering to image-relative relocations on 32-bit and 64-bit COFF. Important symbols are `foo`, `.Llabel`, `.Lother`, and emitted `DIR32NB/ADDR32NB` relocations; integration is PE/COFF image-base-relative addressing, with risk around architecture-specific relocation choice and addend encoding in raw data.

## `sources/llvm-project/llvm/test/MC/COFF/safeseh.s`
Purpose: checks assembler printing/quoting for `.safeseh` with backslashes in a symbol name. Integration is pretty-print/round-trip fidelity; risk is mostly escaping bugs in the streamer.

## `sources/llvm-project/llvm/test/MC/COFF/secidx.s`
Purpose: verifies `.secidx` emits `IMAGE_REL_I386_SECTION` relocations for symbols in different sections. Important labels are `Lfoo` in `.text` and `Lbar` in `spam`; integration is section-index relocation support, with risk around resolving to section symbols rather than labels.

## `sources/llvm-project/llvm/test/MC/COFF/secrel-variant.s`
Purpose: checks `@SECREL32` relocations on AMD64, including addends applied in the instruction immediate. Important symbol is `values`; integration is COFF section-relative relocation emission, with risk around handling `values@SECREL32+8` as one relocation plus encoded addend.

## `sources/llvm-project/llvm/test/MC/COFF/secrel32-undef.s`
Purpose: regression that `.secrel32` and `.secidx` against undefined symbols are allowed and emitted as relocations. Important symbols are undefined `bar` and `baz`; integration is compatibility with linker-provided symbols/debug info, with risk around over-eager assembler-side resolution.

## `sources/llvm-project/llvm/test/MC/COFF/secrel32.s`
Purpose: minimal check that `.secrel32 Lfoo` in `.text` becomes `IMAGE_REL_I386_SECREL .text`. Integration is basic section-relative relocation lowering.

## `sources/llvm-project/llvm/test/MC/COFF/section-comdat-conflict.s`
Purpose: negative test for symbol/COMDAT conflicts when a section names an already-defined symbol as its leader. Important symbols are `bar` and `foo` with `.section .abcd,"xr",discard,bar`; integration is COMDAT leader uniqueness enforcement.

## `sources/llvm-project/llvm/test/MC/COFF/section-comdat-conflict2.s`
Purpose: negative test that two sections cannot claim the same COMDAT leader `bar`. Integration is section registry consistency, with the explicit risk being a former crash path.

## `sources/llvm-project/llvm/test/MC/COFF/section-comdat.s`
Purpose: broad coverage of COFF `.section` COMDAT syntax, selection kinds, and associative sections. Important symbols/sections include `assocSym`, `Symbol1`..`Symbol8`, `assocSec`, `secName`, `SecName`; integration is section creation plus aux-section-def emission, with risk around case-sensitive section names and associative section numbering.

## `sources/llvm-project/llvm/test/MC/COFF/section-invalid-flags.s`
Purpose: negative validation of conflicting or malformed COFF section flags. Important cases are `"db"`, `"bd"`, and `.section .stack, "w", @nobits`; integration is section-flag parser correctness.

## `sources/llvm-project/llvm/test/MC/COFF/section-name-encoding.s`
Purpose: stress-test COFF section-name encoding across raw names, decimal string-table references, and base64 `//` references. Important machinery is the large `pad_sections*` macros to grow the string table and sections `s1234567z`, `sevendigitx`, `doubleslashv`; integration is long-name serialization, with risk around string-table offset calculation and encoding threshold transitions.

## `sources/llvm-project/llvm/test/MC/COFF/section-passthru-flags.s`
Purpose: checks that unknown/pass-through section flags are preserved in asm output. Important flags are `"wn"`, `"y"`, and `"dws"`; integration is streamer round-tripping rather than object semantics.

## `sources/llvm-project/llvm/test/MC/COFF/section-sym-err.s`
Purpose: negative test for a symbol being both section leader metadata and a normal label definition in a conflicting way. Important symbols are `foo0`/`foo1`; integration is section-symbol creation and symbol redefinition diagnostics.

## `sources/llvm-project/llvm/test/MC/COFF/section-unique.s`
Purpose: tests `unique,<id>` section syntax, including mixing uniqueness with COMDAT. Important cases are unique IDs `0`, `4294967293`, `4294967294` and object-symbol checks on multiple `.text` section symbols; integration is COFF section uniqueness bookkeeping, with risk around preserving selection/checksum while distinguishing duplicate section names.

## `sources/llvm-project/llvm/test/MC/COFF/section.s`
Purpose: exhaustive coverage of COFF `.section`, `.pushsection/.popsection`, default and explicit flag mapping, quoted names, and stack discipline errors. Important configuration spans many flag combinations (`a,b,d,D,n,r,s,w,x,y,i`), execute-only/debug naming rules, and reused section names; integration is core section parser/manager logic, with risks around default flag inference, flag cancellation (`r` vs `w`, `y` clearing access bits), and preserving original flags across later re-entry.

## `sources/llvm-project/llvm/test/MC/COFF/seh-align1.s`
Purpose: validates minimal x64 SEH unwind info alignment and padding for a function with no unwind codes. Important directives are `.seh_proc`, `.seh_endproc`, and checks over `.xdata/.pdata` plus `llvm-readobj -u`; integration is SEH record layout, with risk around minimum-size unwind info and 4-byte alignment.

## `sources/llvm-project/llvm/test/MC/COFF/seh-align2.s`
Purpose: tests SEH unwind-data padding when there is exactly one unwind code plus exception-handler data. Important directives are `.seh_stackalloc 24`, `.seh_handler __C_specific_handler, @except`, `.seh_handlerdata`; integration is `.xdata` layout and handler relocation emission, with risk around padding the odd-length unwind-code array before handler RVA/data.

## `sources/llvm-project/llvm/test/MC/COFF/seh-align3.s`
Purpose: checks SEH unwind-data layout when there are two unwind codes and dual handler flags. Important directives are two `.seh_pushreg`s and `.seh_handler __C_specific_handler, @except, @unwind`; integration is flag packing and no-padding case for an even unwind-code count.

## `sources/llvm-project/llvm/test/MC/COFF/seh-linkonce.s`
Purpose: verifies SEH-generated `.xdata` and `.pdata` inherit COMDAT association from a linkonce text section. Important symbol is `weak_func` in `.section .text,"xr",discard,weak_func`; integration is SEH section creation tied to COMDAT text, with risk around emitting standalone unwind sections that lose associative COMDAT semantics.

## `sources/llvm-project/llvm/test/MC/COFF/seh-section-2.s`
Purpose: checks multiple SEH procedures in COMDAT/associative text sections produce distinct `.text`, `.xdata`, and `.pdata` sections with correct associative aux defs. Important symbols are `f` and local `g`, both tied to `f`’s COMDAT family; integration is section splitting across multiple handlers/procs, with risk around duplicate associations or checksum/length mix-ups.

## `sources/llvm-project/llvm/test/MC/COFF/seh-section.s`
Purpose: ensures functions placed in different custom executable sections each get their own `.xdata` payload. Important functions are `foo` in `.text$foo`, `bar` in `.mytext`, and `baz` in `.text`; integration is mapping SEH metadata to the owning code section, with risk around collapsing unwind info from distinct code sections.

## `sources/llvm-project/llvm/test/MC/COFF/seh-stackalloc-zero.s`
Purpose: negative validation that `.seh_stackalloc 0` is illegal. Integration is SEH directive semantic checking; the rule matters because zero-sized allocations should not produce a real unwind opcode.

## `sources/llvm-project/llvm/test/MC/COFF/seh-unwindv2.s`
Purpose: extensive coverage of SEH unwind version 2 epilog encoding, split chaining, and exception-handler data. Important directives are `.seh_unwindversion 2`, `.seh_unwindv2start`, `.seh_splitchained`, `.seh_handlerdata`, and multiple control-flow shapes; integration is new unwind-v2 encoding in `.xdata/.pdata`, with high regression risk around epilog offset collection, atend detection, chained secondary runtime functions, and coexistence with handler metadata.

## `sources/llvm-project/llvm/test/MC/COFF/seh.s`
Purpose: core SEH directive test for x64 COFF, covering pushframe, stackalloc, saved GPR/XMM, setframe, chained records, small functions, and split prologs. Important symbols are `func`, `smallFunc`, `split_prolog`; integration is the main SEH assembler pipeline, with risk around unwind-code ordering, relocation counts, and chained runtime-function descriptors.

## `sources/llvm-project/llvm/test/MC/COFF/simple-fixups.s`
Purpose: verifies relocations are kept for function references when `-incremental-linker-compatible` is enabled. Important symbols are `_foo`, `_bar`, `_baz`, especially `_baz`’s self-call; integration is pointer-to-function correctness under incremental linking, with risk around folding same-section function references too aggressively.

## `sources/llvm-project/llvm/test/MC/COFF/stdin.py`
Purpose: helper script for a lit regression that runs `llvm-mc` with stdout starting at a non-zero file offset. Important symbols/config are `argparse`, `subprocess.run`, `mc_stdout.seek(4)`, and reading the tool path from `stdin`; integration is test harness support for `WinCOFFObjectWriter.cpp`, with the main study note that it targets assertion safety when output streams are not positioned at zero.

## `sources/llvm-project/llvm/test/MC/COFF/symbol-alias.s`
Purpose: checks COFF symbol-table entries for aliases to functions/data, including alias-of-alias ordering. Important symbols are `_foo_alias`, `_bar_alias_alias`, `_bar_alias`; integration is alias lowering into symbol table fields, with risk around preserving section/value/storage-class/type while dropping function complex type in the specific `_foo_alias` case visible in checks.

## `sources/llvm-project/llvm/test/MC/COFF/symbol-fragment-offset-64.s`
Purpose: regression that multiple pointers into one `.data` fragment produce correct AMD64 relocations and offsets. Important pieces are `_main`, `.L_.str0/.str1/.str2`, three `movl $.L_.str*` sites, and full section/symbol checks; integration is fragment offset accounting in relocation emission, with risk around later data in the same fragment all resolving to the first label.

## `sources/llvm-project/llvm/test/MC/COFF/symbol-fragment-offset.s`
Purpose: 32-bit counterpart to the previous test, validating `DIR32`/`REL32` relocations and correct `.data` offsets. Integration role and risks are the same, but for i386 COFF encoding.

## `sources/llvm-project/llvm/test/MC/COFF/symidx.s`
Purpose: tests `.symidx` emission of symbol-table indices into data. Important symbols are `foo`, `bar`, and the two `.symidx` directives; integration is COFF-specific index relocation/value emission, with risk around symbol ordering dependence.

## `sources/llvm-project/llvm/test/MC/COFF/temporary-alias.s`
Purpose: checks relocations through temporary aliases to `.rdata` labels. Important symbols are `L_sym1/2` and `L_alias1/2`; integration is alias resolution for temporary/local symbols, with risk around losing relocation target section or offset when alias names are non-global.

## `sources/llvm-project/llvm/test/MC/COFF/timestamp.s`
Purpose: ensures generated COFF objects get a nonzero timestamp under incremental-linker-compatible mode. Integration is file-header emission policy, with the study note that `0` would print as the Unix epoch and is explicitly forbidden here.

## `sources/llvm-project/llvm/test/MC/COFF/unsupported-relocations.s`
Purpose: negative test for relocation kinds unsupported on COFF, here `_GLOBAL_OFFSET_TABLE_`. Integration is target-specific relocation filtering; risk is silently accepting ELF-only relocation expressions on COFF.

## `sources/llvm-project/llvm/test/MC/COFF/weak-alias-labels.s`
Purpose: exercises weak aliases to global labels, local labels, undefined symbols, and other weak aliases. Important symbols are `t1`..`t5`, `proc1`, `proc2`, `.weak.t2.default`; integration is COFF `WeakExternal` auxiliary records and default-symbol synthesis, with risk around whether a backing external symbol must be created for local targets.

## `sources/llvm-project/llvm/test/MC/COFF/weak-alias-local.s`
Purpose: minimal regression that a weak alias to a local data symbol creates an external default target. Important symbols are local `b`, weak `a`, and `.weak.a.default`; integration is the same weak-default synthesis path, targeted at local data.

## `sources/llvm-project/llvm/test/MC/COFF/weak-anti-dep.s`
Purpose: tests `.weak_anti_dep` emission, including a cycle between `r1` and `r2`. Important symbols are `a=b`, `r1=r2`, `r2=r1`; integration is `WeakExternal` aux records using `AntiDependency` search semantics, with risk around cycles and ensuring referenced symbols still exist in the table.

## `sources/llvm-project/llvm/test/MC/COFF/weak-comdat.s`
Purpose: regression for weak symbols that are also COMDAT leaders. Important symbols are weak `func` in `.text$func,"xr",one_only,func` and `.weak.func.default`; integration is weak-default generation without breaking COMDAT ownership, with risk around leaving the weak symbol defined instead of undefined-weak.

## `sources/llvm-project/llvm/test/MC/COFF/weak-name.s`
Purpose: checks naming heuristics for synthesized weak default symbols, preferring regular or absolute symbols over COMDAT ones when available. Important controls are `case=0/1/2` and expected names `.weak.weaksym.default.*`; integration is symbol naming/pick-a-representative logic, with risk around unstable or low-quality synthetic names.

## `sources/llvm-project/llvm/test/MC/COFF/weak-val.s`
Purpose: verifies value placement for a weak symbol and its synthesized default target in `.data`. Important symbols are weak `b` and `.weak.b.default`; integration is weak alias semantics, with risk around accidentally assigning the weak symbol the concrete section/value.

## `sources/llvm-project/llvm/test/MC/COFF/weak.s`
Purpose: broad test of GNU-style `.weak` on COFF, including null-default weak refs, explicit aliasing to `_main`, and a weakly declared defined function. Important symbols are `_test_weak`, `_test_weak_alias`, `weakfunc`, and synthetic `.weak.*.default*`; integration is COFF weak external handling, with risk around default absolute-null symbol naming and defined-weak conversion.

## `sources/llvm-project/llvm/test/MC/CSKY/3e3r1.s`
Purpose: validates four 3e3r1 multiply/multiply-accumulate encodings. Important instructions are `mul.s32/u32` and `mula.s32/u32`; integration is CSKY instruction encoding/decoding for this extension, with low risk beyond opcode-bit regressions.

## `sources/llvm-project/llvm/test/MC/CSKY/801.s`
Purpose: tests `ipush16`/`ipop16` on `+e1` and rejects invalid operands. Integration is CK801-specific mnemonic parsing and encoding, with study note that the negative case confirms these are operand-less forms.

## `sources/llvm-project/llvm/test/MC/CSKY/attribute.s`
Purpose: checks `.csky_attribute` pretty-printing for named CSKY ABI/ISA attributes. Important config is a mix of string and numeric attributes such as `CSKY_ARCH_NAME`, `CSKY_ISA_FLAGS`, `CSKY_FPU_*`; integration is asm parser/streamer support for vendor attributes.

## `sources/llvm-project/llvm/test/MC/CSKY/basic-16bit.s`
Purpose: large coverage of 16-bit CSKY instructions plus operand validation. Important content spans arithmetic, bit-test, loads/stores, branches, `lrw16`, and many `ERR` checks for immediate ranges, bad registers, bad operand counts, and unknown mnemonics; integration is core CK801/CK802 compressed ISA encoding/diagnostics, with high regression surface in operand constraints.

## `sources/llvm-project/llvm/test/MC/CSKY/basic.s`
Purpose: broad 32-bit CSKY ISA coverage with matching negative diagnostics. Important instructions span arithmetic, loads/stores, shifts, branches, barriers, system ops, and register-range forms; integration is the main CSKY MC layer, with risk around immediate-range validation, register-sequence rules, and mnemonic aliases like `ldq32/stq32`.

## `sources/llvm-project/llvm/test/MC/CSKY/branch-relax-801.s`
Purpose: tests branch relaxation on CK801 vs CK802, where the same source expands differently depending on available branch forms. Important structure is paired `jbf/jbt/jbr` around a 600-`nop` gap; integration is assembler relaxation/layout, with risk around choosing wrong widened opcodes or bad target recalculation.

## `sources/llvm-project/llvm/test/MC/CSKY/branch-relax-803.s`
Purpose: similar branch-relaxation coverage for CK803, including `jbsr`. Important aspect is the much larger 60000-`nop` gap forcing long-range expansion; integration is relaxation for call/branch forms, with risk around fall-through rethreading and long-distance displacement handling.

## `sources/llvm-project/llvm/test/MC/CSKY/bsr.s`
Purpose: validates `bsr` relocation handling for symbols, sections, local labels, and boundary-range immediates. Important dependencies are `llvm-objdump -d -r` and relocations like `R_CKCORE_PCREL_IMM26_2`; integration is PC-relative call relocation encoding, with study note on exact range-edge examples.

## `sources/llvm-project/llvm/test/MC/CSKY/compressed-inst.s`
Purpose: checks optional compression of 32-bit mnemonics into 16-bit encodings when `-enable-csky-asm-compressed-inst=true`. Important examples are `addu32`, `addi32`, `mult32`, `ld32/st32`, and compare/bit-test forms that print as 16-bit instructions; integration is mnemonic rewriting/selection, with risk around asymmetric operand forms compressing incorrectly.

## `sources/llvm-project/llvm/test/MC/CSKY/const-pool.s`
Purpose: tests constant-pool reach/selection and relocation kinds in CSKY `lrw` lowering. Important symbols are `.LCPI1_1/.LCPI1_2` and relocations `GOTOFF`, `GOT32`, `PLT32`, `TLS_*`; integration is literal-pool placement plus relocation emission, with risk around deciding between `lrw16` and `lrw32`.

## `sources/llvm-project/llvm/test/MC/CSKY/fpuv2.s`
Purpose: validates v2 FPU vector load/store-multiple encodings and register-sequence diagnostics. Important instructions are `fldms/fldmd/fstms/fstmd vr1-vr2, (a1)`; integration is FPU extension encoding, with risk around even/valid register-pair checks.

## `sources/llvm-project/llvm/test/MC/CSKY/fpuv3.s`
Purpose: v3 naming/encoding counterpart to `fpuv2.s` using `fldm.32/.64` and `fstm.32/.64`. Integration and risks are the same, centered on register validation and opcode naming.

## `sources/llvm-project/llvm/test/MC/CSKY/invalid-attribute.s`
Purpose: negative coverage for `.csky_attribute` parsing and semantic validation. Important cases include unknown attribute names, missing commas, trailing tokens, wrong value type, and invalid arch/cpu strings; integration is attribute parser robustness.

## `sources/llvm-project/llvm/test/MC/CSKY/jmpi.s`
Purpose: tests `jmpi` lowering through an address literal in `.text`. Important pattern is `jmpi LABEL` becoming a branch over an embedded `.word` plus `R_CKCORE_ADDR32 .text`; integration is pseudo-instruction expansion and relocation generation.

## `sources/llvm-project/llvm/test/MC/CSKY/jsri.s`
Purpose: checks `jsri` expansion for symbol, section, local-label, and absolute-address operands. Important symbols are `lnk`, `.data`, `.J1..J3`, and the emitted literal words/`R_CKCORE_ADDR32` relocations; integration is indirect-call pseudo lowering, with risk around folding local-label cases into branch forms vs literal loads.

## `sources/llvm-project/llvm/test/MC/CSKY/lit.local.cfg`
Purpose: lit gating for CSKY MC tests. It simply disables the directory unless `CSKY` is in `config.root.targets`.

## `sources/llvm-project/llvm/test/MC/CSKY/lrs.s`
Purpose: validates `lrs32.{b,h,w}` relocations for data-offset immediates against symbols, sections, absolutes, and local labels. Important relocation kinds are `R_CKCORE_DOFFSET_IMM18*`; integration is non-PC-relative data-reference relocation encoding, with risk around width-specific scaling (`_2`, `_4`).

## `sources/llvm-project/llvm/test/MC/CSKY/lrw-stretch.s`
Purpose: regression that relaxation-induced code growth upstream of a constant pool does not spuriously force nearby `lrw16` into misaligned `lrw32`. Important structure is two `br16 external` sites, two `lrw16`s, repeated `addu16`, and `.p2align 2`; integration is fused relaxation+layout, with risk around cumulative stretch accounting.

## `sources/llvm-project/llvm/test/MC/CSKY/lrw.s`
Purpose: comprehensive `lrw` test for symbol/section/local/absolute operands and instruction-size choice (`lrw16`, `lrw32`, `movi16`, `movi32`). Integration is literal-pool emission and address materialization, with risk around range heuristics and relocation placement.

## `sources/llvm-project/llvm/test/MC/CSKY/relocation-specifier.s`
Purpose: tests relocation-specifier syntax in both instructions and data (`@TLSGD32`, `@GOTTPOFF`, `@TPOFF`, `@GOT`, `@plt`). Dependencies are `llvm-readelf -rs`; integration is relocation-name parsing and symbol typing, with study note that TLS globals remain undefined and typed in the symbol table.

## `sources/llvm-project/llvm/test/MC/CSKY/tls_gd.s`
Purpose: validates the TLS global-dynamic code sequence. Important symbols are `xxx@TLSGD32`, `__tls_get_addr@PLT`, and `.LTLS0`; integration is relocation emission for the GD model, with risk around addend conventions (`xxx+0x10`) tied to literal-pool placement.

## `sources/llvm-project/llvm/test/MC/CSKY/tls_ie.s`
Purpose: validates the TLS initial-exec sequence using `@GOTTPOFF`. Integration is IE-model relocation emission and address calculation through `grs32` plus literal load.

## `sources/llvm-project/llvm/test/MC/CSKY/tls_ld.s`
Purpose: validates the TLS local-dynamic sequence combining `@TLSLDM32`, `__tls_get_addr@PLT`, and `@TLSLDO32`. Integration is LD-model lowering, with risk around mixing model-specific relocations in one sequence.

## `sources/llvm-project/llvm/test/MC/CSKY/tls_le.s`
Purpose: validates the TLS local-exec sequence with `@TPOFF`. Integration is LE-model relocation emission and is the simplest CSKY TLS materialization path in this subset.

## `sources/llvm-project/llvm/test/MC/Disassembler/AArch64/armv8.6a-amvs.s`
Purpose: disassembler test for AArch64 AMVS system-register names under `+amvs`/`+v8.6a`, with fallback generic `S<op>` names when the feature is absent. Important content is raw encodings for `AMCG1IDR_EL0` and `AMEVCNTVOFF*`; integration is feature-gated system-register name tables, with risk around silently changing pretty names.

## `sources/llvm-project/llvm/test/MC/Disassembler/AArch64/lit.local.cfg`
Purpose: lit gating for AArch64 disassembler tests. It disables the directory unless `AArch64` is present in `config.root.targets`.

## `sources/llvm-project/llvm/test/MC/Disassembler/AMDGPU/gfx1250_wave64_feature.s`
Purpose: regression that disassembling wave64-flagged encodings on a wave32-only `gfx1250` target does not assert. Important instructions are `v_add_f64_e32`, `v_cmp_eq_u32_e64`, `v_cndmask_b32_e64`; integration is AMDGPU disassembler feature tolerance, with risk around unsupported-mode assertion paths.

## `sources/llvm-project/llvm/test/MC/Disassembler/AMDGPU/lit.local.cfg`
Purpose: lit gating for AMDGPU disassembler tests. It disables the directory unless `AMDGPU` is enabled.

## `sources/llvm-project/llvm/test/MC/Disassembler/ARC/lit.local.cfg`
Purpose: lit gating for ARC disassembler tests. It only toggles support based on `ARC` target availability.

## `sources/llvm-project/llvm/test/MC/Disassembler/ARM/armv8.2a-dotprod-a32.s`
Purpose: disassembler feature test for ARM A32 dot-product encodings with and without `+dotprod`. Important content is raw opcode bytes and dual expectations (`vudot/vsdot` vs coprocessor instructions); integration is feature-aware decode tables, with risk around decoding to the wrong ISA extension when the feature bit flips.

## `sources/llvm-project/llvm/test/MC/Disassembler/ARM/armv8.2a-dotprod-t32.s`
Purpose: Thumb version of the previous dot-product disassembly test. Integration role and risks are the same, but in T32 decode paths.

## `sources/llvm-project/llvm/test/MC/Disassembler/ARM/lit.local.cfg`
Purpose: lit gating for ARM disassembler tests. It disables the directory unless `ARM` is enabled.

## `sources/llvm-project/llvm/test/MC/Disassembler/ARM/thumbv8.1m.s`
Purpose: disassembler test for Thumbv8.1-M conditional-select family plus warnings for invalid or potentially undefined encodings. Important content is raw encodings for `cinc/cinv/cneg/csel/cset/csetm/csinc/csinv/csneg`; integration is decoder diagnostics quality, with risk around distinguishing invalid from architecturally “potentially undefined”.

## `sources/llvm-project/llvm/test/MC/Disassembler/Hexagon/lit.local.cfg`
Purpose: lit gating for Hexagon disassembler tests. It only checks `Hexagon` target presence.

## `sources/llvm-project/llvm/test/MC/Disassembler/Lanai/lit.local.cfg`
Purpose: lit gating for Lanai disassembler tests. It disables the directory unless `Lanai` is enabled.

## `sources/llvm-project/llvm/test/MC/Disassembler/M68k/lit.local.cfg`
Purpose: lit gating for M68k disassembler tests. No source logic beyond target filtering.

## `sources/llvm-project/llvm/test/MC/Disassembler/MSP430/lit.local.cfg`
Purpose: lit gating for MSP430 disassembler tests. It simply checks `MSP430` in root targets.

## `sources/llvm-project/llvm/test/MC/Disassembler/Mips/lit.local.cfg`
Purpose: lit gating for Mips disassembler tests. It is a target-availability filter only.

## `sources/llvm-project/llvm/test/MC/Disassembler/PowerPC/lit.local.cfg`
Purpose: lit gating for PowerPC disassembler tests. It disables the directory unless `PowerPC` is enabled.

## `sources/llvm-project/llvm/test/MC/Disassembler/RISCV/lit.local.cfg`
Purpose: lit gating for RISCV disassembler tests. It only checks for `RISCV` target support.

## `sources/llvm-project/llvm/test/MC/Disassembler/RISCV/riscv-mapping-symbols.s`
Purpose: ensures RISC-V disassembly respects mapping between code and data so a literal `.word` in the middle is not decoded as instructions. Important content is `nop`, `.word 0x55555555`, `.word foo`, `nop`; integration is objdump/disassembler section-stream interpretation, with risk around losing mapping-symbol context.

## `sources/llvm-project/llvm/test/MC/Disassembler/Sparc/invalid.s`
Purpose: checks repeated invalid Sparc encodings consistently produce warnings. Integration is invalid-instruction reporting stability rather than decode semantics.

## `sources/llvm-project/llvm/test/MC/Disassembler/Sparc/lit.local.cfg`
Purpose: lit gating for Sparc disassembler tests. It disables the directory unless `Sparc` is enabled.

## `sources/llvm-project/llvm/test/MC/Disassembler/SystemZ/lit.local.cfg`
Purpose: lit gating for SystemZ disassembler tests. No additional logic beyond target presence.

## `sources/llvm-project/llvm/test/MC/Disassembler/WebAssembly/lit.local.cfg`
Purpose: lit gating for WebAssembly disassembler tests. It simply filters on `WebAssembly` support.

## `sources/llvm-project/llvm/test/MC/Disassembler/X86/addr32.s`
Purpose: verifies the x86 disassembler preserves an `addr32` prefix on `callq` in x86_64 mode. Integration is prefix printing fidelity, with risk around eliding semantically relevant prefixes.

## `sources/llvm-project/llvm/test/MC/Disassembler/X86/lit.local.cfg`
Purpose: lit gating for X86 disassembler tests. It disables the directory unless `X86` is available.

## `sources/llvm-project/llvm/test/MC/Disassembler/XCore/lit.local.cfg`
Purpose: lit gating for XCore disassembler tests. No source logic beyond target filtering.

## `sources/llvm-project/llvm/test/MC/Disassembler/Xtensa/lit.local.cfg`
Purpose: lit gating for Xtensa disassembler tests. It simply checks `Xtensa` support.

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/cfi.s`
Purpose: exhaustive AArch64 ELF CFI test for `.eh_frame` generation, many `.cfi_personality` encodings, LSDA encodings, tagged/B-key frames, and parser diagnostics. Important directives are `.cfi_startproc`, `.cfi_b_key_frame`, `.cfi_mte_tagged_frame`, many personality values, `.cfi_sections`, and large relocation/data checks; integration is DWARF CFI emission plus AArch64 relocation-kind selection, with high risk around exact augmentation strings and relocation width matching the encoding nibble.

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-populated-text-section.s`
Purpose: checks that a populated normal `.text` stays ordinary executable, while `.text.foo,"axy"` gets `SHF_AARCH64_PURECODE`. Integration is execute-only section-flag propagation, with risk around contaminating regular `.text` when mixed with purecode sections.

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-section.s`
Purpose: validates execute-only `AXy` section creation, including an empty unique `.text` and a populated `.text` function symbol. Important directives are `.section .text,"axy",@progbits,unique,0`, `.type foo,@function`, and `.cfi_*`; integration is AArch64 ELF section flagging plus symbol placement, with risk around duplicate `.text` sections and zero-sized leader sections.

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-text-section-data.s`
Purpose: checks that putting data in normal `.text` does not mark it purecode, while `.text.foo,"axy"` still does. Integration is section-local flagging policy, with study note that purecode is opt-in per section, not inferred from name.

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/lit.local.cfg`
Purpose: overrides the parent X86-based gating so AArch64 ELF tests run when AArch64 is available. Important config is resetting `config.unsupported` from the parent condition.

## `sources/llvm-project/llvm/test/MC/ELF/AMDGPU/cfi.s`
Purpose: validates `.debug_frame` emission and relocations for AMDGPU ELF. Important directives are `.cfi_sections .debug_frame`, `.cfi_startproc`, `s_nop 0`; integration is non-CPU-target CFI support, with risk around relocation kinds (`R_AMDGPU_ABS32/ABS64`) and section layout.

## `sources/llvm-project/llvm/test/MC/ELF/AMDGPU/lit.local.cfg`
Purpose: overrides the parent gating so AMDGPU ELF tests depend on `AMDGPU`, not `X86`. The only logic is resetting `config.unsupported`.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/clang-section.s`
Purpose: large integration test that symbols and functions land in the intended ELF sections across custom text/data/bss/rodata placement. Important symbols are `foo`, `goo`, `hoo`, globals `a`..`p`, locals `_ZL1g`, `_ZZ3gooE7lstat_h`, and many `.section`/`.type` directives; integration is ARM ELF section/symbol assignment, with risk around implicit current-section carryover and local/static objects inheriting the wrong custom section.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/directive-type-diagnostics.s`
Purpose: negative diagnostic test for malformed ARM ELF `.type` syntax. Integration is parser UX: the test checks both the error wording and caret location for `.type symbol 32`.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/execute-only-populated-text-section.s`
Purpose: ARM ELF counterpart of the AArch64 purecode-population test, expecting `SHF_ARM_PURECODE` only on `.text.foo,"axy"`. Integration and risk are identical but target-specific.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/execute-only-section.s`
Purpose: checks execute-only `.text,"axy"` section creation for Thumb code and symbol placement. Important directives are `.code 16`, `.thumb_func`, `.fnstart/.fnend`; integration is ARM purecode section flagging plus function metadata.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/execute-only-text-section-data.s`
Purpose: ensures ordinary `.text` containing bytes stays non-purecode while custom `.text.foo,"axy"` is purecode. Integration is per-section flag isolation.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/gnu-type-hash-diagnostics.s`
Purpose: negative tests for ARM’s comment-sensitive GNU `.type` syntax. Important cases are `.type TYPE #32` and `.section "foo", "a", @progbits`; integration is ARM-specific parser handling where `@` is a comment character, with risk around accepting generic GNU spellings incorrectly.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/gnu-type-hash.s`
Purpose: positive ARM-specific `.type` syntax tests using `#STT_FUNC`/`#function` and comma/no-comma forms. Integration is printer/parser normalization to `%function`.

## `sources/llvm-project/llvm/test/MC/ELF/ARM/lit.local.cfg`
Purpose: overrides parent gating so ARM ELF tests are controlled by `ARM` availability. This is harness plumbing only.

## `sources/llvm-project/llvm/test/MC/ELF/RISCV/gen-dwarf.s`
Purpose: integration test that RISC-V linker relaxation constraints are respected in `.eh_frame`, `.debug_line`, and `.debug_rnglists`. Important symbols are `foo`, `bar`, `.Lpcrel_hi0`, relaxable `auipc/lw`, CFI directives, and the relocation checks for `ADD16/SUB16`, `SET6/SUB6`, `SET_ULEB128/SUB_ULEB128`; integration is DWARF emission under relaxable code generation, with high risk around using relocatable DWARF encodings instead of size-optimized but non-relax-safe forms.

## `sources/llvm-project/llvm/test/MC/ELF/RISCV/lit.local.cfg`
Purpose: lit gating for RISC-V ELF MC tests. It disables the directory unless `RISCV` is in root targets.

## `sources/llvm-project/llvm/test/MC/ELF/RISCV/subsection.s`
Purpose: negative test for `.subsection` expressions involving label differences, with and without relaxation. Important symbols are `a/b/c/d`, a relaxable `call foo@plt`, and checks distinguishing “cannot evaluate subsection number” from out-of-range negative constants; integration is expression evaluability under relaxation, with risk around silently folding relocatable differences.

## `sources/llvm-project/llvm/test/MC/ELF/abs.s`
Purpose: checks that a zero-valued label difference alias becomes an ELF absolute symbol. Important symbol is `zed = .Lfoo - .Lbar`; integration is symbol classification for fully-resolved expressions.

## `sources/llvm-project/llvm/test/MC/ELF/addrsig.s`
Purpose: validates `.addrsig`/`.addrsig_sym` emission, symbol indexing, and omission from split DWARF `.dwo`. Important symbols are `g1`, `g2`, `g3`, `local`, `.Llocal`, `.Lunseen`, `unseen`; integration is LLVM address-significance section emission, with risk around including unseen/local temporaries incorrectly or leaking `.llvm_addrsig` into `.dwo`.

## `sources/llvm-project/llvm/test/MC/ELF/alias-reloc.s`
Purpose: checks relocations target alias names rather than canonical symbols when the alias is the operand spelling, including weak alias data. Important symbols are `foo/bar`, weak `foo2/bar2`, `call bar@PLT`, and `.quad bar2`; integration is alias-aware relocation symbol selection, with risk around rewriting to the aliasee and losing user-visible symbol identity.

## `sources/llvm-project/llvm/test/MC/ELF/alias-to-local.s`
Purpose: verifies a global alias to a local COMDAT symbol still yields relocations against the global alias name. Important symbols are local `bar` in `.data.bar,...,zed,comdat` and global `zed = bar`; integration is alias-plus-COMDAT interaction, with risk around relocating against the local section symbol instead of exported alias `zed`.

## `sources/llvm-project/llvm/test/MC/ELF/alias.s`
Purpose: broad ELF alias test covering local/global aliases, function-type propagation, alias chains, and suppression of indirect local alias symbols. Important symbols are `foo/bar`, `foo2/bar2`, `foo3/bar3`, `foo4/bar4/bar5/bar6`, `.Llocal1/.Llocal2`; integration is ELF symbol-table alias materialization, with risks around type propagation for function aliases and accidentally emitting temporary local-alias symbols.
