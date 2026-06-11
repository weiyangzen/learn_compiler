## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-intermix.s`
Large interoperability test for mixed `nomips16`/`mips16` code paths across integer, double, and mixed-signature calls. Key symbols are paired `m32_*`/`m16_*` functions, driver functions `f32` and `f16`, and many `.mips16.fn.*` / `.mips16.call*` stubs; dependencies are visible libcalls such as `__mips16_fixdfsi`, `__mips16_floatsidf`, `__mips16_ret_df`, and `__mips16_adddf3`. Its role is to verify GAS emits correct ABI glue, stub sections, and FPU/register marshaling when intermixing encodings; the main risk is silent regressions in argument shuffling, return-value conventions, and delay-slot/reorder handling. Study note: compare each `m32_*` body against its `m16_*` counterpart to see exactly where helper calls or stub sections become necessary.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-jal-e.s`
Minimal MIPS16e call-encoding test using `jalx.e` and `jal.e`. It depends only on unresolved labels `bar`/`baz` and padding directives used to stabilize `objdump` output; the risk area is assembler selection of the `.e` extended encodings rather than plain `jal` forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-jal-t.s`
Twin of the previous test, but for `jalx.t` and `jal.t` forms. Its integration role is verifying `.t` encodings and disassembly layout under MIPS16; the padding exists only to make output deterministic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-jalx.s`
Single-purpose opcode test for `jalx external_label`. The `.p2align 4` is there to normalize section-end layout across targets; study note: this file isolates raw `jalx` emission without extra MIPS16 scaffolding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-macro-e.s`
Exercises the `.e` macro-expanded arithmetic and branch family under `.set mips16`, including `div*`, `rem*`, `mul*`, `subu*`, `dsubu*`, comparison branches, and `abs.e`. Integration role is validating macro expansion choices across register and immediate edge cases; risks are off-by-one range handling and wrong selection between compact and extended encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-macro-t.s`
Same macro surface as `mips16-macro-e.s`, but for `.t` forms. It checks that the assembler selects the `.t` encoding family consistently for arithmetic, branches, and `abs`; study note: the immediate set intentionally straddles thresholds like `32767/32768` and `-32768/-32769`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-macro.s`
Baseline macro-expansion test without explicit `.e`/`.t` suffixes. Its role is to verify default MIPS16 macro lowering for the same arithmetic and branch space, and to catch regressions in suffix-default selection or immediate range splitting.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-0.s`
Tests MIPS16 PC-relative `la`/`lw` synthesis around boundary offsets from `.` using 32-bit forms. Key configuration is `.set mips16`; the chosen offsets probe small-range limits (`0x3fc/0x400`, `0x7fff/0x8000`, `-0x8000/-0x8001`). Risk is incorrect relaxation or relocation choice right at range cutovers.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-1.s`
64-bit variant of the previous PC-relative test using `dla`/`ld`. It additionally pads some cases with `.insn` and `.fill` to keep alignment parity with MIPS16e2 output, so it is specifically about encoding-size and relocation behavior near `0x80`, `0x100`, and signed 16-bit boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-2.s`
Same boundary matrix as `mips16-pcrel-0.s`, but with `.set noreorder` and `.set nomacro`. This isolates raw assembler behavior without scheduling or macro side effects; if results differ from `-0`, the bug is likely in reordering or macro expansion rather than relocation logic itself.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-3.s`
Tests `.e` suffixed PC-relative `la.e`/`lw.e` under `.set noautoextend`. It targets limit-crossing behavior plus a named symbol `bar`; the risk is that the assembler illegally auto-extends or relaxes despite `noautoextend`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-4.s`
Tests `.t` suffixed PC-relative `la.t`/`lw.t` with explicit `nop`s between cases. The inserted nops make per-instruction disassembly easier to inspect and help catch incorrect branch/PC origin calculations for `.t` forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-5.s`
Like `mips16-pcrel-4.s` but using unsuffixed `la`/`lw` under `.set noautoextend`. Its role is to confirm default MIPS16 PC-relative lowering obeys the no-autoextend policy across the same boundary cases and symbol reference `bar`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-1.s`
Absolute-address test for 32-bit MIPS16 `la`/`lw` against a `.set bar, 0x1234` constant defined before use. This isolates how GAS treats absolute expressions versus section-relative symbols; risk is accidentally using PC-relative relocations where a plain absolute split is expected.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-2.s`
64-bit absolute-address variant using `dla`/`ld`, with `bar` defined after the code. Integration role is checking forward absolute symbol resolution for 64-bit load-address/load forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-3.s`
Same as `-2`, but with `bar` defined before use. Together `-2` and `-3` separate forward-reference handling from relocation-kind selection.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-4.s`
Exercises 32-bit `la`/`lw` against large absolute literals, a symbol alias `bar`, and addended forms like `bar + 0x2468`. This is mainly a relocation/classification test: absolute literal, absolute symbol, symbol-plus-small-addend, and symbol-plus-large-addend should not be conflated.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-5.s`
Same operand matrix as `-4`, but with `bar` defined before the function. It checks that symbol-definition order does not change the absolute-vs-PC-relative choice.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-6.s`
64-bit counterpart of `-4` using `dla`/`ld`. It is important for verifying how GAS splits 64-bit-style address loads from 32-bit absolute constants in MIPS16 syntax.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-7.s`
Same as `-6`, but with `bar` predeclared. Study note: paired absolute tests are mostly about ensuring forward/backward resolution order does not leak into relocation encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute.s`
Very small baseline absolute-symbol test for `la`/`lw` against `.set bar, 0x1234`. This is the simplest sanity check for absolute-symbol treatment in MIPS16 PC-relative machinery.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-0.s`
Tests `la`/`lw` against `bar + 0x1234` where `bar` is a local object defined after the function. Purpose is to validate addend-bearing relocations for local data symbols; the object metadata (`.type`, `.size`) keeps the symbol unmistakably data-like.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-1.s`
Same addend test as `-0`, but with `bar` defined before use. This isolates forward-reference effects from relocation/addend behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-2.s`
Adds `.globl bar` to the same `bar + 0x1234` pattern. Its role is to verify that symbol visibility changes relocation semantics correctly for global data references.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-3.s`
References undefined `bar + 0x1234`. This is a pure relocation-generation test for unresolved symbols with addends; risk is assembler-side premature folding or rejected unresolved addends.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-4.s`
64-bit version of `-0` using `dla`/`ld` against a local object plus addend. It probes whether 64-bit address forms preserve addends and object-symbol classification.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-5.s`
64-bit addend test with `bar` defined before use. It complements `-4` by separating symbol-order effects from relocation kind.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-6.s`
64-bit addend test with `bar` made global. Integration role is checking externalizable data-symbol relocations for `dla`/`ld`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-7.s`
64-bit unresolved-symbol addend test. It should force relocation emission rather than constant folding; useful for linker-facing validation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-8.s`
Broader 32-bit addend matrix: plain `bar`, `bar + 0x2468`, and very large addends. This stresses overflow and relocation-format selection when the addend no longer fits small immediate assumptions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-9.s`
64-bit counterpart to `-8`, using `dla`/`ld`. Same study focus: how large addends interact with MIPS16 PC-relative address materialization.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-delay-0.s`
Tests PC-relative `la`/`lw` placed specifically in `jr` delay slots under `.set noreorder`. The critical detail is that the origin becomes `. - 3` in slot context; this file catches bugs in slot-aware PC calculation and scheduling assumptions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-delay-1.s`
Same idea, but with `jal` and `jalx` delay slots where the reference basis is `. - 5`. Integration role is validating call-slot PC-relative computations, especially around large positive offsets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-relax-0.s`
Small relax test for `la $2, 0f` with an optional `.align 2` controlled by `ifdef align`. Purpose is to verify that local-label PC-relative references relax correctly even when alignment changes code size.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-relax-2.s`
Variant of `-0` using an absolute local symbol assignment `.L0 = .` instead of a forward label. This checks that symbol-alias definitions participate in the same relaxation logic as ordinary labels.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-0.s`
Basic relocation-generation test for local object symbol `bar` referenced by `la`/`lw`. The visible object definition gives the linker a real relocation target rather than a mere absolute value.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-1.s`
Same as `-0`, but with the object defined before the function. It distinguishes relocation behavior from forward-reference bookkeeping.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-2.s`
Global-object variant of the relocation test. This ensures GAS emits relocation forms suitable for externally visible data symbols.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-3.s`
Undefined-symbol relocation test for `la`/`lw`. It should assemble to unresolved relocations rather than failing or folding anything.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-4.s`
64-bit relocation baseline using `dla`/`ld` against a local object. The integration role is the same as `-0`, but on the 64-bit load-address/load path.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-5.s`
64-bit relocation test with `bar` defined before use. It isolates symbol-order differences in the 64-bit path.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-6.s`
64-bit relocation test with `bar` global. This is the external-symbol variant for `dla`/`ld`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-reloc-7.s`
64-bit unresolved-symbol relocation test. Study note: paired `reloc-*` files are mainly about symbol scope/order permutations, not instruction variety.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-reg-error.s`
Negative test covering invalid register classes and operand shapes across loads/stores, immediates, branches, calls, `save/restore`, and `asmacro`. Its role is to verify assembler diagnostics for forbidden MIPS16 operand combinations, with risk concentrated in overly-permissive parser aliases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-relax-unextended-1.s`
Stress test for many `.t` operands under `.set autoextend`, using immediates, symbols, `%hi/%lo`, PC-relative forms, and branches. Integration role is to confirm GAS can auto-extend unencodable operands for MIPS16 relaxation; study note: the comments tag operand-code classes the backend likely uses internally.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-relax-unextended-2.s`
Same operand matrix as `-1`, but with `.set noautoextend` and unsuffixed mnemonics. It is a strict negative/behavioral counterpart: operands that needed extension in `-1` should now expose range or encoding pressure directly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-reloc-error.s`
Negative relocation-operand test using `%lo(bar)` in places that expect plain immediates, branch targets, or structured operands. This file is about rejecting relocation syntax where the instruction grammar does not permit it.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-sdrasp.s`
Single-instruction test for `sd $31, 0($29)` in MIPS16 mode. It likely targets special stack-pointer/return-address store encoding selection, so regression risk is instruction canonicalization around `$sp`/`$ra`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-sprel-swap.s`
Tests stack-pointer-relative loads/stores followed by `jr $3`, covering `sw/sd/lw/ld` with both `$2` and `$31`. Its role is to exercise any operand swapping or special SP-relative encodings that depend on the stored register.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-stabs.s`
Tiny debug-info test combining a MIPS16 function body with a `.stabs` entry attached to `foo`. Integration role is ensuring old-style stab emission coexists with MIPS16 function metadata (`.globl`, `.ent`, `.end`).

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-sub.s`
Wrapper file that sets `nomips16e2`, `mips3`, and includes `mips16.s`. Purpose is configuration coverage: the included baseline instruction corpus is being re-tested under a specific ISA/subset selection.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-vis-1.s`
Visibility test for a MIPS16 function symbol marked `.hidden`. It verifies symbol visibility attributes survive MIPS16 function emission and `.ent` bookkeeping.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16.s`
Primary baseline corpus for classic MIPS16 instruction-set assembly. Important pieces are the `ldst` macro, data labels `data1/data2`, branch targets, and broad coverage of loads/stores, arithmetic, shifts, branches, `entry/exit`, and relocation-bearing `la/dla` forms. Its role is broad opcode and macro coverage for GAS’s MIPS16 backend; risks are numerous, but the most interesting study points are SP-relative forms, branch-distance handling, and where macros turn into multi-instruction sequences.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e-64-sub.s`
Configuration wrapper selecting `nomips16e2` and `mips64` before including `mips16e-64.s`. It exists to rerun the MIPS16e 64-bit subset under a particular ISA feature gate.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e-64.s`
Very small MIPS16e 64-bit test for `sew` and `zew`. Its role is to confirm those 64-bit MIPS16e sign/zero-extension mnemonics assemble at all; the `.p2align 4` only stabilizes output layout.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e-jrc.s`
Tests generation of compact jump encodings by assembling `jalr $31,$2`, `jr $31`, and a following `li`. The key study note is that the comments expect canonicalization into `jalrc/jrc` opcodes rather than preserving generic forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e-sub.s`
Wrapper selecting `nomips16e2` and `mips32` before including `mips16e.s`. It scopes the shared MIPS16e corpus to a non-e2 MIPS32 configuration.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e.s`
Core MIPS16e instruction test covering explicit compact jumps, auto-conversion of generic jumps, scheduling/swap constraints, sign/zero-extend ops, and rich `save/restore` encodings. Its integration role is broader than raw opcode coverage: it verifies canonicalization, reorder safety, and stack-frame macro encoding. Study note: the labeled `move` + jump cases are explicit anti-swap regressions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-copy-err.s`
Negative test for MIPS16e2 `copyw`/`ucopyw` argument constraints. It covers count, displacement, and register-class violations; the main risk area is validator drift for the interAptiv MR2 ASMACRO syntax.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-copy.s`
Positive coverage for valid `copyw` and `ucopyw` encodings across many offsets and lengths. Integration role is verifying the ASMACRO lowering over the full supported operand domain.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-imm-error.s`
Negative immediate-range test for MIPS16e2 memory ops, cache/pref, ALU immediates, bitfield ops, `sync`, and CP0 transfer selectors. It is a dense diagnostic suite for signed/unsigned immediate bounds and subfield width checks.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-lui.s`
Focuses on `lui` under MIPS16e2 with `%hi/%lo`, labels, constants, and a symbol `baz` defined via `.set`. Purpose is to verify relocation acceptance and constant handling for `lui`; study note: `%lo(...)` on `lui` is intentionally part of the coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-mt-err.s`
Feature-gating negative test for MT ASE instructions `evpe/dvpe` when either `mips16e2` or `mt` is disabled mid-file. It ensures GAS enforces the combined feature requirement rather than checking only one flag.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-mt-sub.s`
Wrapper enabling `mips64r2`, `mips16e2`, and `mt`, then including `mips16e2-mt.s`. Its role is configuration coverage for the shared MT-in-MIPS16e2 corpus.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-mt.s`
Positive test for MIPS16e2 MT ASE instructions: `ehb`, `dmt/emt`, and `dvpe/evpe` with and without explicit register operands. The role is straightforward opcode and operand coverage under `.set mips16`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-reloc-error.s`
Negative relocation test for MIPS16e2-only instructions such as `ext/ins`, `sync`, `ll/sc`-family, `cache/pref`, and `mfc0/mtc0` using `%lo(bar)` where plain immediates are required. It checks that relocation expressions are rejected even when the base opcode itself is valid.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-sub.s`
Wrapper enabling `mips64r2` and `mips16e2`, then including `mips16e2.s`. It retests the shared MIPS16e2 corpus under a specific ISA level.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2.s`
Main MIPS16e2 corpus. Important structure comes from helper macros (`mem9pos`, `mem9neg`, `mem`, `alu*`, `bit`) that generate large boundary sets for GP-relative memory ops, LL/SC/cache/pref, immediate ALU ops, bitfield ops, moves, sync variants, `rdhwr`, interrupt enable/disable, and CP0 transfers. Integration role is broad backend coverage for MIPS16e2 encoding and diagnostics; study note: the macros are effectively a spec of valid operand ranges.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-cp2.s`
Coverage file for MIPS32 coprocessor-2 instructions, including branch forms, raw `cop2`, and register transfers with/without select fields. The `ifndef r6` guards show version-sensitive opcodes; risk is ISA-version gating and selector field printing/acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-dsp.s`
Large positive corpus for the MIPS DSP ASE on MIPS32. It spans arithmetic, shifts, accumulators, extraction/insertion, comparisons, loads, branches, and DSP control transfers; its integration role is wide opcode coverage, with the main study value in the immediate boundary choices and accumulator-operand forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-dspr2.s`
Positive coverage for DSP ASE Rev2 instructions on MIPS32, extending the Rev1 set with new arithmetic, alignment, and accumulator ops. It is mostly opcode-surface validation; compare against `mips32-dsp.s` to see what Rev2 adds.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-dspr3.s`
Single-op test for DSP Rev3 `bposge32c`. Minimal by design, so its role is presence/encoding verification rather than range stress.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-imm.s`
Tests that MIPS32 accepts 20-bit immediates for `wait` and `sdbbp`. The risk area is width truncation or misinterpretation of the immediate field.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-mt.s`
Very broad MIPS MT ASE corpus for MIPS32, covering `dmt/dvpe/emt/evpe`, `fork/yield`, massive `mftc0/mttc0` selector coverage, GPR/HI/LO/DSP/FPU/CP2 moves, `mftr/mttr`, and `pause`. Its role is comprehensive opcode/selector acceptance testing for the MT backend; the obvious risk is selector-field range or aliasing bugs.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-sf32.s`
Small FP32 test for literal float loads and basic convert/truncate ops. Integration role is checking single-precision immediate loading (`li.s`) and common conversion mnemonics under MIPS32.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-sync.s`
Simple `sync` operand-range test for classic MIPS32, using values `0,1,2,30,31` plus bare `sync`. It validates assembler acceptance and mnemonic normalization for the pre-r2 sync encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32.s`
Baseline MIPS32 CPU corpus. Key coverage includes `clo/clz`, multiply-accumulate family, `pref`, `cache`, TLB ops, `wait`, `break`, and `sdbbp`, with `r6` guards documenting ISA-specific exclusions. Study note: the comments around `break` explain a historical semantic change in single-argument interpretation, making this file part regression test and part policy lock.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32r2-cp2.s`
Tiny MIPS32r2 coprocessor-2 extension test for `mfhc2` and `mthc2`. Its role is to verify acceptance of the high-half CP2 transfer mnemonics introduced with r2.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32r2-fp32.s`
Minimal r2 FP32 test for `mfhc1` and `mthc1` on even FP registers. It specifically stays within 32-bit-FPU legality, so it complements the illegal tests below.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32r2-ill-fp64.s`
Negative/edge test for `ext`/`ins` position/size constraints plus `mfhc1/mthc1` on both even and odd registers in the file’s stated FP64 context. The immediate fields are arranged to hit every boundary and overflow mode explicitly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32r2-ill-nofp.s`
Same `ext`/`ins` constraint suite as the other illegal files, but without FP instructions. It isolates pure integer diagnostic behavior from any FPU feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32r2-ill.s`
Illegal-test counterpart for FP32 mode: same `ext`/`ins` edge matrix plus odd-register `mfhc1/mthc1` cases marked as warnings. Its role is to lock down both hard errors and warning-level diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32r2-sync.s`
Expanded r2 sync test covering mnemonic aliases like `sync_wmb`, `sync_mb`, `sync_acquire`, `sync_release`, and raw numeric encodings. This is about alias-to-immediate mapping as much as instruction acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32r2.s`
Baseline non-FP MIPS32r2 corpus covering `ehb`, `ext/ins`, hazard-barrier jumps, `rdhwr`, rotate aliases, `seb/seh`, `synci`, `wsbh`, `di/ei`, `rdpgpr/wrpgpr`, and `pause`. Study note: the rotate cases are intentionally written with official mnemonics while comments mention traditional disassembly names.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips4-branch-likely.s`
Very small MIPS4 FP-branch-likely test for `bc1fl` and `bc1tl` with FCC registers. Purpose is to ensure these mnemonics are accepted only in the intended ISA level.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips4-fp.s`
MIPS4 FP corpus covering branch conditions, fused multiply-add/subtract forms, conditional moves, reciprocal/rsqrt, indexed loads/stores, and `prefx`. Integration role is wide FP opcode coverage for the MIPS4 assembler path.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips4.s`
Small non-FP MIPS4 test for `movn/movz` and `pref`. It mainly checks ISA gating and the historical `pref` mnemonic clash noted in comments.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips4010.s`
CPU-specific corpus for R4010-like instructions such as `flushi`, `flushd`, `madd/maddu`, `ffc/ffs`, `selsl/selsr`, `waiti`, `wb`, and `addciu`. Its role is CPU-tuned opcode acceptance rather than generic ISA coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips4100.s`
Tiny CPU-specific test for power-management instructions `hibernate`, `standby`, and `suspend`. This is presence/encoding coverage for a narrow architecture extension.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips4650.s`
Small R4650-oriented test for `mad`, `madu`, and three-operand `mul`. It checks CPU-specific aliases/opcodes and their operand handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips5-fp.s`
MIPS5 paired-single FP corpus. It covers `.ps` arithmetic, comparisons with FCCs, pack/unpack and conversion ops, indexed FP memory ops, and warning cases using `fcc3`. The main study point is paired-single-specific instruction families and FCC restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64-cp2.s`
Minimal MIPS64 CP2 test for 64-bit transfer instructions `dmfc2` and `dmtc2`, with and without select fields. Its role is the 64-bit counterpart to the MIPS32 CP2 coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64-dsp.s`
Large MIPS64 DSP ASE corpus adding 64-bit vector/DSP instructions, accumulators, extraction, packing, replicate, and `ldx`. It is broad opcode-surface validation for the 64-bit DSP backend, with many immediate edge values chosen to stress field boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64-mdmx.s`
Extensive MDMX vector-media instruction corpus using `$v*` registers and immediate/element forms. Integration role is very wide opcode and operand-shape coverage for the MDMX assembler path; study note: many instructions are tested in immediate, register, and element-indexed variants back-to-back.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64-mips3d.s`
Large MIPS-3D FP extension corpus with `bc1any*`, `cabs.*`, paired-single conversions, reciprocal/rsqrt refinement steps, and warning cases for invalid FCC choices. Its main risk surface is condition-code validation and correct opcode selection across many FP type suffixes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64.s`
Tiny base MIPS64 CPU test for `dclo` and `dclz`. It is just a sanity check that 64-bit count-leading instructions assemble in the expected ISA mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64r2-ill.s`
Negative test for `dext*` and `dins*` macro/instruction position/size constraints across `dext`, `dextm`, `dextu`, `dins`, `dinsm`, and `dinsu`. This is an important validator suite because the legality rules depend jointly on position, size, and which concrete opcode the macro should resolve to.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64r2.s`
Positive MIPS64r2 corpus for `dext*`/`dins*` macro resolution, 64-bit rotate aliases, and byte/halfword swap ops `dsbh`/`dshd`. Study note: the comments document which macro invocations should lower to `dext`, `dextm`, or `dextu` and similarly for `dins*`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mipsr6@attr-gnu-4-1-msingle-float.s`
Minimal attribute-emission test containing only `.gnu_attribute 4,1`. Its role is not opcode coverage but verifying the object attribute section records the requested numeric attribute pair.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mipsr6@attr-gnu-4-1-msoft-float.s`
Same minimal attribute pattern as the previous file: `.gnu_attribute 4,1`. This likely exists as a filename-driven test-matrix entry; from visible content, the only observable behavior is attribute emission.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mipsr6@attr-gnu-4-2-mdouble-float.s`
Single-line attribute test for `.gnu_attribute 4,2`. It complements the `4,1` cases by checking emission of a different numeric value for the same tag.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mipsr6@mips32r2-ill.s`
R6-flavored copy of the MIPS32r2 illegal test, but notably only even-register `mfhc1/mthc1` cases remain. It checks which r2-era forms remain legal or specially handled under the r6 configuration.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mipsr6@mips4-fp.s`
Very small r6-scoped file retaining only `recip.*` and `rsqrt.*` from the older MIPS4 FP set. It likely verifies those mnemonics’ treatment in an r6 context without the rest of MIPS4 baggage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mipsr6@mips5-fp.s`
Tiny r6-scoped paired-single test for `cvt.s.pl` and `cvt.s.pu`. It isolates how these MIPS5 FP mnemonics are handled in an r6 assembler configuration.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-check-warn.s`
Uses `.module mips1` then `.module fp=64` before assembling `add.s`. This is a module-directive consistency/warning test: the combination should provoke a diagnostic policy check rather than just encode instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-check.s`
Similar to the warning file, but adds `.module mips32r2` after `.module mips1` and `.module fp=64`. The role is to test how later module directives override or validate earlier ones.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-defer-warn1.s`
Minimal `.module gp=32` test followed by an `addiu`. It appears to check deferred module warnings tied to GP width rather than immediate instruction legality.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-defer-warn2.s`
Companion to the previous file, but with `.module gp=64`. The pair forms a configuration matrix for GP-width module handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-mfp32.s`
Module-directive-only test selecting `fp=32`, `doublefloat`, and `hardfloat`. Purpose is attribute/module-state emission rather than code generation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-mfp64-noodd.s`
Module-state test selecting `fp=64`, `doublefloat`, `hardfloat`, and `nooddspreg`. This checks that odd-single-register policy can be represented independently of 64-bit FP width.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-mfp64.s`
Module-state test for `fp=64`, `doublefloat`, `hardfloat`, and `oddspreg`. It complements the `nooddspreg` variant by toggling the odd-register policy.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-mfpxx.s`
Module-state test for `fp=xx`, `doublefloat`, and `hardfloat`. Study note: `fp=xx` is about flexible FP mode signaling, so this file is mainly for attribute/module encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-msingle-float.s`
Module-state file selecting `fp=32`, `singlefloat`, and `hardfloat`. It is a directive-only configuration test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-msoft-float.s`
Module-state test selecting `fp=32`, `doublefloat`, and `softfloat`. The interesting combination is visible in the directives themselves; no instructions are needed.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-override.s`
Single `.module mips2` directive. This is a minimal override/attribute-emission test with no instruction noise.

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-set-mfpxx.s`
Combines module directives with `.set push/.set pop` scoped overrides for `fp=32` and `fp=64`, then assembles `add.s` and `add.d`. Its role is to verify temporary `.set fp=*` changes override module defaults without permanently mutating surrounding state.

## `sources/binutils-gdb/gas/testsuite/gas/mips/move.s`
Tiny alias/canonicalization test comparing `move` to `addu`, `daddu`, and `or` with `$0`. It exists to confirm assembler/disassembler treatment of the move pseudoinstruction.

## `sources/binutils-gdb/gas/testsuite/gas/mips/msa-branch.s`
Large MSA branch-delay interaction test using `bz.*` and `bnz.*` across element widths and with preceding MSA, scalar single-precision, and scalar double-precision instructions. Its role is to verify reordering/scheduling and branch encoding around vector-condition branches.

## `sources/binutils-gdb/gas/testsuite/gas/mips/msa-relax.s`
MSA relaxation-range test: forward branches from `foo` to `bar`, then back across a `0x20000` byte gap. It validates long-range handling for all `bz.*`/`bnz.*` element-size variants.

## `sources/binutils-gdb/gas/testsuite/gas/mips/msa.s`
Primary MSA corpus covering a huge fraction of the ISA: shifts, bit ops, arithmetic, compares, loads/stores, saturating ops, permutes, branches, scalar/vector transfers, floating-point vector ops, control-register moves, `move.v`, and `lsa`. Its role is broad opcode and operand-shape coverage for the MSA backend; study note: immediate endpoints and branch-range boundary formulas are deliberately exhaustive.

## `sources/binutils-gdb/gas/testsuite/gas/mips/msa64.s`
Small MSA64 extension test adding 64-bit-only operations such as `fill.d`, `copy_s.d`, `insert.d`, and `dlsa`. It complements the main MSA corpus by covering 64-bit scalar integration points.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mul.s`
Macro test for `mul`, plus register-only `mulo` and `mulou`, with immediate cases spanning small, sign-edge, and large constants. Integration role is to validate pseudoinstruction expansion strategy and diagnostic rules for overflow-checking variants.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mul64.s`
64-bit counterpart testing `dmul`, `dmulo`, and `dmulou`. It is mainly a sanity check that the 64-bit macro family expands and validates like the 32-bit one.

## `sources/binutils-gdb/gas/testsuite/gas/mips/n32-consec.s`
Minimal relocation/layout test using `.long .` in both `.text` and `.data`. Purpose is to check consecutive section-relative self references and emitted values in an n32 context.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nal.s`
Single-function test for the `nal` instruction followed by `jr $ra`. It validates assembler support for this call-like mnemonic in a normal function envelope.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nan-2008-override.s`
Directive-only test toggling `.nan legacy` then `.nan 2008`. Its role is to verify later NaN-mode directives override earlier ones.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nan-2008.s`
Single `.nan 2008` directive test. It exists purely to check mode emission/acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nan-error-1.s`
Negative test for invalid `.nan foo`. It should exercise directive parser diagnostics rather than instruction logic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nan-error-2.s`
Empty-file companion for NaN-mode testing. From visible content, its role is likely “no explicit `.nan` directive” behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nan-legacy-override.s`
Directive override test in the opposite order: `.nan 2008` then `.nan legacy`. It verifies last-wins behavior symmetrically.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nan-legacy.s`
Single `.nan legacy` directive test. This is the baseline legacy-NaN mode case.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-1.s`
Tests `lw/sw` with maximum signed 16-bit displacements under `.set noat`. Purpose is to confirm these encodings still work without temporary `$at` synthesis when the offset fits directly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-2.s`
Negative/edge test for `lw $27, 0x8000($27)` under `noat`. Since the offset exceeds signed 16-bit range, the risk is illegal macro expansion that would need `$at`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-3.s`
Companion out-of-range test for `lw` with `-0x8001($27)`. It checks the lower bound failure case under `noat`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-4.s`
Tests `lw $27, symbol($27)` under `noat`. This is about rejecting or specially handling symbol-based addressing that would normally synthesize `$at`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-5.s`
Store-side counterpart to `noat-2.s` using `sw` with `0x8000($27)`. Same risk: hidden `$at` use must not slip through.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-6.s`
Store-side lower-bound overflow test for `sw -0x8001($27)`. It complements `noat-5.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-7.s`
Store-side symbol-address test under `noat`. Its role is validating that symbolic displacement handling respects the no-temporary-register constraint.

## `sources/binutils-gdb/gas/testsuite/gas/mips/nop.s`
Single `nop` sanity test. It is the smallest possible canonicalization/encoding smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/noreorder.s`
Regression-style file around `.set noreorder` with alignment, delayed loads, explicit `.word 0`, and comments describing cases that historically changed behavior. The integration role is to pin down scheduling/reordering bugs triggered by alignment and raw-data directives in a function body.

## `sources/binutils-gdb/gas/testsuite/gas/mips/octeon-ill.s`
Negative Octeon-specific diagnostic suite covering out-of-range bit indices, `cins/exts` field errors, invalid CP2/cop2 usage, and immediate range issues in `seqi/snei`. It checks both Octeon opcode gating and operand validation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/octeon-pref.s`
Enumerates `pref` hints `0` through `31`. Purpose is exhaustive acceptance coverage for Octeon prefetch hint values.

## `sources/binutils-gdb/gas/testsuite/gas/mips/octeon-saa-saad.s`
Exercises Octeon `saa`/`saad` with plain, zero-offset, symbol, absolute, base+offset, oversized offset, and `%lo(foo)` addressing forms. This is primarily an addressing-mode and operand-range test for those specialized memory ops.

## `sources/binutils-gdb/gas/testsuite/gas/mips/octeon.s`
Primary Octeon instruction corpus covering arithmetic, bit-test branches, `cins/exts`, privileged moves, MTM/MTP, population count ops, equality/inequality macros, specialized syncs, and vector multiply variants. Study note: several `seq/sne` lines are intentionally written in forms that should macro-lower differently depending on immediate size.

## `sources/binutils-gdb/gas/testsuite/gas/mips/octeon2.s`
Octeon2-specific corpus for `qmac*`, indexed byte/halfword/word/doubleword loads, load-and-add family (`laa`, `laad`, `lawd`, etc.), and zero-cache-block ops `zcb/zcbt`. It is broad positive coverage of second-generation Octeon extensions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/octeon3.s`
Small Octeon3 test focusing on two-operand `mtm*`/`mtp*` forms. Its role is version-specific operand-shape acceptance for the third-generation encoding changes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/odd-float.s`
Simple FP register-parity test using odd FP registers in `lwxc1` and `swxc1`. It helps verify configurations that permit odd FP register usage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-1.s`
Tests mid-function `.option pic0` / `.option pic2` switching under `.abicalls` around repeated `la $2, bar`. Purpose is to ensure PIC state changes affect macro expansion immediately and locally.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-2.s`
Negative parser test for malformed `.option pic*` directives. It should diagnose invalid option names and spacing patterns.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-0.s`
PIC-enabled function using `.cpload $25`, then `la $2, bar`, and switching to `pic0` at end. This checks interaction between PIC mode, GP setup, and relaxation for a simple return path.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-1.s`
Same simple structure as `-0`, but starts in `pic0` and flips to `pic2` after the function. It complements the previous file by testing non-PIC assembly of `la` in the same layout.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-2.s`
Long-branch PIC relaxation test with `.cpload`, a far `b bar`, and a huge `.space`. Integration role is checking whether PIC mode influences branch relaxation and GP-related code emission over long distances.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-3.s`
Non-PIC counterpart to `-2` with the same far branch. Compare outputs to see what PIC state changes in long-branch handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-4.s`
Another long-branch relaxation case, but with an explicit delay-slot `nop` and a halfword-sized gap (`0x7ffe << 1`). The key risk is boundary-sensitive relaxation when the exact encoded distance is near a cutoff.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-5.s`
Non-PIC counterpart to `-4`. Like the earlier pairs, it exists to isolate PIC-state effects on exactly the same control-flow shape.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-vxworks-1.s`
Directive-only test for `.option pic1` and `.option pic3`. From visible content it is a parser/acceptance check for alternate PIC option spellings or platform-specific semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-vxworks-2.s`
Directive-only test for `.option pic0` and `.option pic2`. It complements the previous file by covering the even-numbered variants.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-1.s`
Tests `.org 0x100000` after a branch to `lbar` in normal MIPS mode. Purpose is to verify large location-counter jumps do not break branch fixups to later labels.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-10.s`
Boundary test using `.org 0x10` plus a large `.space` before defining `bar/lbar`. It checks that a smaller explicit origin combined with padding still preserves correct branch relocation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-11.s`
MIPS16 `.org` test with `la $2, lbar`, `.org 0x4`, and aligned symbol assignments `bar = .`, `lbar = .`. Its role is to verify location-counter manipulation and alignment under MIPS16 code generation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-12.s`
microMIPS version of the `.org` test using `addu`, `beqz`, `.org 0x6`, and padding. It checks microMIPS instruction-size interactions with location-counter movement.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-2.s`
MIPS16 large-origin test using `.org 0x1000`. Like `org-11.s`, it mixes MIPS16 address materialization with symbol definitions tied directly to `.`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-3.s`
microMIPS large-origin test using `.org 0x1000`. It is the microMIPS counterpart to the MIPS16 and regular-MIPS cases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-4.s`
Normal MIPS `.org 0xc` test with large trailing `.space`. It checks branch fixup stability when the location counter is manually advanced early.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-5.s`
MIPS16 near-origin test using `.org 0x2`. The small origin plus later `.align 2` stresses instruction-size/alignment handling in compact mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-6.s`
microMIPS near-origin test using `.org 0x4`. It mirrors the MIPS16 small-origin case for the microMIPS encoding space.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-7.s`
Normal MIPS `.org 0x8` test. This is another distance/alignment variant for branch-to-later-label correctness.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-8.s`
MIPS16 short-range `.org 0x2` test with only `0xfc` bytes of padding. It is a smaller-distance companion to the larger MIPS16 origin cases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-9.s`
microMIPS short-range `.org 0x4` test with `0x7a` bytes of padding. It serves the same role as `org-8.s` but under microMIPS.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-1.s`
Classic `%hi(foo-.)` / `%lo(foo-.)` PC-relative expression test inside a function, with `foo` placed after an `0x8008` byte gap. Purpose is verifying split relocations on symbol-minus-dot expressions over a nontrivial distance.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-2.s`
Data-section test for byte/half/word/quad initializers of `frob-.`. It validates that PC-relative expression assembly works in data relocations, not just instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-3.s`
Mixed code/data PC-relative test: instruction `%hi/%lo`, `%got(foo-.)($gp)`, then byte/half/quad data entries. The important dependency is GOT relocation handling for a PC-relative expression, which is a higher-risk combination than plain `%hi/%lo`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-4.s`
Pure data-expression test with variants like `foo-(.-4)` and `foo+8-.`. Its role is checking assembler simplification and relocation correctness for different algebraic spellings of PC-relative offsets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hi16-orphan-addend.s`
Tests `auipc` with `%pcrel_hi(symbol + addend)` and `li` with `%pcrel_lo(symbol + addend)` where the addends are large and seemingly unmatched. The purpose is to make sure orphaned hi/lo relocations preserve addends rather than mispairing or dropping them.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hilo-match.s`
Complex MIPS64r6 matching test for `%pcrel_hi/%pcrel_lo` pairs across multiple symbols, local labels, stores, loads, and `jialc`. Key symbols include `__var1`, `__var3`, `var4/5/6`, `func3/4`, and `hilo_match`; its role is verifying linker-visible hi/lo pairing logic in the presence of interleaving and different sections. Risk is mismatching a `%pcrel_lo` to the wrong prior `%pcrel_hi` when several are live at once.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hilo.s`
Focused MIPS64r6 `%pcrel_hi/%pcrel_lo` test around range boundaries and very large code separation created by `.rept 49152`. It exercises both direct `addiu` pairing and the pattern where `%pcrel_lo` is first materialized into a temporary and then added to `auipc`; boundary cases like `0x7ff8/0x800c` and `0xfff0/0x10010` are the core study points.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-1.s`
Branch-relocation test with four `b bar` instructions, plus optional `.set mips3` or `.set mips64r6` around `bar`. It checks relocation emission for repeated same-target branches across ISA settings and a very small callee body.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-4.s`
Much broader relocation test mixing classic `b`, r6 `bc`, `beqzc`, `lwpc`, `ldpc`, and `%pcrel_hi/%pcrel_lo` sequences, with optional reversed symbol order controlled by `ifdef reverse`. Its role is to validate relocation records and hi/lo pairing regardless of target order in the file.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-6.s`
Pure boundary-expression test for r6 PC-relative branch/load instructions using `(. + 4) +/- limit` style formulas and an `offset` parameter. It directly targets maximum/minimum encodable distances for `b`, `bc`, `beqzc`, `lwpc`, and `ldpc`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/perfcount.s`
Small test for R10000-style performance counter instructions `mtps`, `mfps`, `mtpc`, and `mfpc`. Its role is simple opcode acceptance for this niche extension.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pr12915.s`
Tiny regression snippet mixing `%hi/%lo` symbol loads, `.set noreorder`, `mfc0`, and `addu $28, 4`. It is likely tied to a reported assembler bug around reordering or hazard treatment after CP0 access.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pr14798.s`
Minimal regression file with just a global `foo` label and `nop`. From visible content, its purpose is likely to reproduce a symbol-table or section-layout issue rather than an instruction encoding bug.

## `sources/binutils-gdb/gas/testsuite/gas/mips/pr19977.s`
Regression test for TLS relocations with large addends using `%tprel_hi/%tprel_lo` and `%dtprel_hi/%dtprel_lo` against both a local TLS symbol `$loc0` and section symbol `.tdata`. The important risk is addend preservation and correct relocation pairing in TLS address materialization.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5.s`
Single-instruction MIPS R5 test for `eretnc`. It is just a presence/encoding smoke test for the R5-only return-from-exception variant.
