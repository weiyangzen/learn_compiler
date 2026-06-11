## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-error-vu0.s`
Negative R5900 VU0 macromode test: `text_label`, `.set noreorder/noat`, and hundreds of deliberately malformed vector forms exercise suffix/register validation; it integrates as assembler-diagnostic coverage, with study value in the operand legality matrix rather than runtime behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-fix.s`
Positive short-loop workaround test for `-mfix-r5900`: `test_mfix_r5900` has 3-, 6-, and 7-instruction loops and comments describe expected delay-slot NOP insertion; this checks hazard-fix codegen boundaries, with risk concentrated in exact loop-size counting.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-full-vu0.s`
Broad positive VU0 macromode coverage: `text_label` enumerates most COP2 vector, transfer, and control mnemonics under `.set noreorder/noat`; it is a parser/encoder/disassembler catalog, and comments plus implicit-suffix examples are the main study aids.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-full.s`
Comprehensive positive R5900 core test: `stuff` covers scalar, FP, quadword, multimedia, pipeline1, bug-prone instructions, ISA pushes to enable `ll/sc` and `lld/scd`, plus short-loop fix behavior; integration is full assembler feature coverage, with risk in alias/opcode ambiguity and fixup side effects.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-no-fix.s`
Counterpart to the short-loop workaround test: `test_no_mfix_r5900` proves `-mno-fix-r5900` suppresses delay-slot NOP insertion; it validates option gating rather than instruction semantics, and the single loop is the only meaningful symbol.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-nollsc.s`
Negative ISA-availability test: `stuff` emits `ll/sc/lld/scd` on R5900 under `.set noreorder/noat`, asserting these instructions must be rejected unless ISA level is overridden; study note is that ISA selection, not syntax, is the point.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-vu0.s`
Positive COP2/VU transfer and branch test: `text_label` covers `lqc2/sqc2`, `cfc2/ctc2`, `qmfc2/qmtc2`, and `bc2*` branches, with `.set at` toggles for large offsets; this integrates as focused VU0 access/branch coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900.s`
Smaller positive R5900 smoke test: `stuff` samples core R5900 opcodes, quadword load/store, perf-counter/pipeline1 ops, a few packed instructions, and in-file short-loop workaround cases; useful for quick feature presence checks, but not exhaustive.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900@isa-override-1.s`
ISA-override regression test: `foo` alternates `.set mips3`, `.set mips0`, and push/pop around `ld`, `or`, and `dli` to ensure temporary ISA changes do not leak; integration is option-stack correctness, with risk around directive scoping.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r6-64-removed.s`
Negative MIPS64r6-removal test: under `.set reorder`, it emits legacy 64-bit instructions like `daddi`, `dmult*`, `ddiv*`, `ldl/ldr/sdl/sdr` that r6 removed; this is strictly assembler-diagnostic coverage for ISA deprecations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r6-64.s`
Positive MIPS64r6 test: covers new arithmetic (`dmul/dmuh/dmod*`), addressing (`dlsa`, PC-relative loads), `lld/scd`, `dalign`, `dbitswap`, and pair atomics `lldp/scdp`; integration is encoding/range coverage, with study emphasis on PC-relative boundary expressions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r6-reg-constraints.s`
Constraint test for r6 compact branches: uses zero and nonzero GPR combinations across `blezc/bgezc/.../beqc/bnec` plus `daui`; it validates operand-class restrictions more than relocation behavior, so register-position legality is the key note.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r6-removed.s`
Large negative MIPSr6 test: many legacy branches, FP compares, paired-single ops, traps, unaligned accesses, multiply-accumulate forms, and `jalx` are emitted to ensure rejection; integration is removal diagnostics, with comments and dg metadata absent here but implied by the harness.

## `sources/binutils-gdb/gas/testsuite/gas/mips/r6.s`
Large positive MIPSr6 catalog: covers new FP compare/select forms, zero-compare branches, 3-operand integer divide/mod/mul, PC-relative loads, overflow branches, compact branches/jumps, EVA/LL/SC/cache, and system ops; this is a central r6 encoder/relaxation regression source.

## `sources/binutils-gdb/gas/testsuite/gas/mips/reginfo-1.s`
Tiny reginfo-related input: FP loads/adds likely force register usage bits in `.reginfo`; there are no labels or directives beyond raw instructions, so its integration role is to drive object metadata generation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/reginfo-2.s`
Direct `.reginfo` section construction test: writes raw `0xdeadbeef` into `.reginfo`, likely to verify assembler acceptance or linker handling of explicit metadata; risk is low because behavior is section-format rather than instruction-centric.

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-bc1any.s`
Relaxation stress test for `bc1any2*` and `bc1any4*`: `foo` branches to distant `bar` after `.space 0x20000`; this integrates with branch-relaxation logic, and distance forcing is the only important mechanism.

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-bposge.s`
Same pattern for `bposge32/64`: `foo` targets far `bar` with large padding to force relaxation/stub choices; study note is that only reachability matters, not program semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-offset.s`
Offset-relaxation regression in PIC code: `foo` uses `.abicalls`, `.cpload`, and `beq $4,$0, bar + 4` across 128 KiB to test branch-to-symbol-plus-offset relaxation; key dependencies are PIC prologue directives and long-distance layout.

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-swap1.s`
Branch relaxation with delay-slot swapping: `foo` contains many `b/beq/bc1t/jr/jalr` cases paired with movable and nonmovable preceding instructions, mode toggles, and long padding to `bar`; it validates swap safety heuristics and hazard exclusions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-swap2.s`
Branch-likely swap test: `foo` repeats the swap/non-swap matrix using `beql` with register, load/store, and trapping predecessors; integration is branch-likely relaxation correctness, with risk in delay-slot annul semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-swap3.s`
Negative-ish swap test around relaxed macros: `foo` uses `la` before `jr` and `beqz` plus `.insn` to ensure branch swapping is not attempted when the previous instruction is itself a relaxable macro; this targets scheduler conservatism.

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax.s`
General MIPS relaxation source: `foo` and `bar` contain the standard family of conditional, likely, FP, and link branches separated by a 128 KiB body; it is the baseline long-branch expansion/regression file.

## `sources/binutils-gdb/gas/testsuite/gas/mips/rfe.s`
Single-instruction privilege test: `foo` emits `rfe` under `.set noreorder` with padding for stable disassembly; integration is simple opcode availability/disassembly verification.

## `sources/binutils-gdb/gas/testsuite/gas/mips/rm7000.s`
Small RM7000-specific sequence: `mul`, `mad`, `madu`, `mflo`, `mthi` checks opcode acceptance and any implicit hazard handling; the “No delay needed” comment is the main study clue.

## `sources/binutils-gdb/gas/testsuite/gas/mips/rol.s`
Macro-expansion test for 32-bit `rol/ror`: `foo` exercises register/immediate/zero and wraparound immediates like 32, 33, 63; integration is macro lowering and immediate normalization, not hardware opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/rol64.s`
64-bit rotate macro test: `drol/dror` are exercised with register and immediate counts across 0..127; study focus is count folding and `dror32`-style lowering boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/mips/save-err.s`
Negative test for MIPS `save` pseudo syntax/constraints: lines are annotated `# error` or `# OK` to cover arity, register classes, and frame-size legality; it integrates as pseudo-parser diagnostics with comments serving as oracle.

## `sources/binutils-gdb/gas/testsuite/gas/mips/save-sub.s`
Configuration wrapper: sets `arch=interaptiv-mr2` then includes `save.s`, reusing the same source under a specific architecture; integration is directive-scoped reuse, with no standalone logic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/save.s`
Positive SAVE/RESTORE pseudo test: `func` enumerates unextended/extended forms, sreg/areg/static areg mixes, ranges, and matching `restore` forms; it validates macro parsing/encoding more than control flow.

## `sources/binutils-gdb/gas/testsuite/gas/mips/sb.s`
Macro-addressing stress test for `sb` and related store macros: it defines local/external/common symbols and emits absolute, based, symbol+offset, and out-of-range forms; integration is address-materialization and relocation choice coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/sb1-ext-mdmx.s`
Positive SB-1 MDMX subset test: `text_label` covers `.ob` forms plus SB-1 extensions `pabsdiff`, `pabsdiffc`, and `pavg`; it validates parser acceptance across immediate/vector/element-selector operands, with no runtime intent.

## `sources/binutils-gdb/gas/testsuite/gas/mips/sb1-ext-ps.s`
Focused SB-1 paired-single extension test: `text_label` checks `div.ps`, `recip.ps`, `rsqrt.ps`, `sqrt.ps`; this is minimal opcode coverage for the PS subset.

## `sources/binutils-gdb/gas/testsuite/gas/mips/sdata-gp.s`
Small-data GP test: symbol `c0101` lives in `.sdata` and `test` loads it with `lw $2,c0101`; integration is GP-relative relocation/placement behavior, with no extra control flow.

## `sources/binutils-gdb/gas/testsuite/gas/mips/set-arch.s`
Directive-scoping test for many MIPS architectures: repeated `.set arch=...` blocks gate CPU-specific instructions from 4010 through mips5, mips32/r2, mips64, VR41xx, VR54xx, VR55xx, and reset to default; it is a broad architecture-selection regression source.

## `sources/binutils-gdb/gas/testsuite/gas/mips/smartmips.s`
Positive SmartMIPS feature test: `stuff` covers rotates, `lwxs`, `maddp/multp`, `mflhxu/mtlhx`, and `pperm`; integration is opcode availability for the SmartMIPS ASE.

## `sources/binutils-gdb/gas/testsuite/gas/mips/stabs-symbol-type.s`
Minimal debug-directive test: `foo` emits `.stabd 0,0,0` in `.text`; this likely validates stab handling without codegen complexity.

## `sources/binutils-gdb/gas/testsuite/gas/mips/sync.s`
Simple sync-variant test: `foo` emits `sync`, `sync.p`, and `sync.l`; integration is mnemonic suffix parsing and disassembly stability.

## `sources/binutils-gdb/gas/testsuite/gas/mips/tls-ill.s`
Negative TLS-relocation test: under `.abicalls`, it emits unsupported `%dtprel/%tprel/%gottprel` combinations with `addiu`; integration is relocation-diagnostic coverage rather than TLS code generation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/tls-o32.s`
Positive O32 TLS model test: `fn` has full ABI prologue/epilogue and demonstrates General Dynamic, Local Dynamic, Initial Exec, and Local Exec sequences, with `.tbss` and `.tdata` symbols `tlsvar_*`; this is the main TLS relocation/source-pattern reference.

## `sources/binutils-gdb/gas/testsuite/gas/mips/tls-relw.s`
Relocation-directive test: `.tprelword` and `.dtprelword` are placed among ordinary `.word`s to verify emitted TLS word relocations and relative offsets; purpose is object relocation layout, not execution.

## `sources/binutils-gdb/gas/testsuite/gas/mips/trap20.s`
Positive 20-bit trap-immediate test: `teq/tge/tgeu/tlt/tltu/tne` are exercised with optional codes across range; integration is operand-width encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/trunc.s`
Tiny macro test: `trunc.w.d` and `trunc.w.s` with explicit rounding operand check pseudo expansion/acceptance; no labels besides `foo`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/uld.s`
Macro test for unaligned 64-bit load `uld`: mirrors the symbol/immediate coverage pattern used in other unaligned macro tests, stressing address synthesis and relocation handling rather than aligned load semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/uld2.s`
Harder `uld` warning test: `text_label` uses base register equal to destination in some cases, comments marking warnings; integration is macro hazard diagnostics for scratch-register conflicts.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ulh-pic.s`
PIC-specific unaligned macro test: various `ulh/ulhu/ulw/ush/usw` symbol references ensure correct initial address materialization in position-independent mode; comments explicitly say actual load/store behavior is tested elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ulh-reloc.s`
Relocation-form test for `ulh`: `func` exercises boundary displacements, `%lo/%hi/%gp_rel`, symbol+constant combinations, and both `$4`/`$5` bases; integration is relocation splitting inside macro expansion.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ulh.s`
General `ulh` macro test: absolute, based, symbolic, and large-offset forms plus one `ulhu` sanity check cover address lowering and relocation selection; it is the positive baseline for unaligned halfword loads.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ulh2.s`
Warning-focused `ulh/ulhu` test: base-only small-offset cases and destination/base aliasing are marked `# warns`; the assembler’s hazard warnings are the real oracle.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ulw-reloc.s`
Relocation-form test for `ulw`: same structure as `ulh-reloc.s` but with word-alignment boundary cases (`0x7fc..0x8000`, `0x37ffc..0x38000`); useful for studying macro offset decomposition.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ulw.s`
Positive `ulw` macro test: many numeric and symbol forms probe how unaligned word loads expand and relocate; it serves as the standard macro-coverage source.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ulw2.s`
Harder `ulw` warning test: `text_label` covers low offsets and destination/base alias warnings; as with other “2” files, hazard diagnostics matter more than encoding breadth.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-1.s`
Alignment/target-kind stress test for classic MIPS branches: `foo` branches to macro-generated `bar*` labels with object/function symbol types, byte offsets, and microMIPS target section; integration is branch-to-unaligned/mixed-ISA target checking.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-2.s`
Same as `unaligned-branch-1.s` but target symbols are global, so it exercises any symbol-binding differences in branch/alignment diagnostics and relaxation logic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-micromips-1.s`
microMIPS-origin variant: `foo` is in `.set micromips` and exercises `bal/bals/bne/b/bnez` to byte-offset object/function targets; it validates alignment rules from a microMIPS caller’s side.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-micromips-2.s`
Global-symbol version of the previous microMIPS branch test, adding binding visibility to the same target-alignment matrix.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-mips16-1.s`
mips16-origin branch alignment test: `foo` uses compact `b`/`bnez` to object/function labels at varying byte offsets; this checks that the assembler/linker path rejects or rewrites impossible targets correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-mips16-2.s`
Global-symbol counterpart to the mips16 branch alignment test, again probing symbol-binding effects on diagnostics/relaxation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-r6-1.s`
MIPS32r6 branch-alignment test: `foo` uses `bc`, `beqzc`, and legacy `beqz` against mixed-ISA microMIPS targets; integration is r6 compact-branch handling with unaligned and mode-switched destinations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-r6-2.s`
Control variant with `.set mips0` and `.set mips0` targets instead of explicit r6/microMIPS enablement, testing default-ISA path behavior for the same branch alignment cases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-r6-3.s`
Global-symbol version of the r6-to-microMIPS branch alignment test, adding visibility/export effects to the same offset matrix.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-branch-r6-4.s`
Global-symbol `.set mips0` control for the previous file, completing the matrix of r6/default and local/global target behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-jump-1.s`
Classic MIPS jump alignment stress test: `foo` emits `jalx/jal/j` to object/function symbols and byte offsets in a microMIPS region; integration is long-jump target-mode/alignment validation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-jump-2.s`
Global-symbol version of the classic MIPS unaligned jump test, checking whether exported symbol status changes fixup behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-jump-micromips-1.s`
microMIPS jump alignment test: `foo` uses `jalx/jal/jals/j` to mixed target types and misaligned offsets; this is the jump analogue of the branch matrix.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-jump-micromips-2.s`
Global-symbol counterpart to the microMIPS unaligned jump test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-jump-mips16-1.s`
mips16 jump alignment test: `foo` emits `jalx/jal` to mixed target offsets and returns with `jr $ra`; integration is jump encoding/diagnostic behavior from mips16 mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/unaligned-jump-mips16-2.s`
Global-symbol version of the mips16 unaligned jump matrix.

## `sources/binutils-gdb/gas/testsuite/gas/mips/usd.s`
Unaligned 64-bit store macro test: same symbol/immediate coverage pattern as `uld.s`, validating macro address generation and relocation forms for `usd`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ush.s`
Unaligned halfword store macro coverage: many absolute, based, and symbolic forms stress `ush` lowering; there is no control flow, so relocation choice is the main study topic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/usw.s`
Unaligned word store macro coverage, structurally identical to `ush.s` but for `usw`; integration is macro expansion and relocation behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/virt.s`
Positive virtualization ASE test: `foo` emits guest CP0 transfers `mfgc0/mtgc0`, `hypcall`, and global TLB ops `tlbginv*`, `tlbg*`; integration is opcode availability under `.set noreorder`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/virt64.s`
64-bit virtualization extension test: `foo` checks `dmfgc0/dmtgc0`; small but important for 64-bit CP0 guest transfer encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vr4111.s`
Minimal VR4111 feature test: only `dmadd16` and `madd16` appear, so this file exists to pin opcode acceptance for that CPU.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vr4120-2.s`
Workaround-selection test for `-mfix-vr4120`: labeled blocks (`r21`, `r23`, `r24`, `vr4181a_md1`, `vr4181a_md4`) arrange hazardous multiply/divide/accumulate sequences where GAS may need nop scheduling; comments define the errata scenarios.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vr4120.s`
Positive VR4120 opcode and hazard test: sequences start with `mflo` to provoke nop insertion around `dmacc*` and `macc*` families; integration is instruction support plus interlock scheduling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vr4130.s`
Large VR4130 errata workaround test built with macros `check2`, `check3`, and `main`: it systematically varies `mfhi/mflo` distance, `.set noreorder`, branches, and multiply/divide consumers, then repeats in `mips16`; the comments are effectively the expected scheduling spec.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vr5400-ill.s`
Negative VR5400 MDMX syntax test: malformed selector forms, wrong register classes (`$v` vs `$f`), bad brackets, and invalid immediates ensure diagnostics fire; there is no harness metadata here, so error expectations are inferred from the source shape.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vr5400.s`
Positive VR5400 CPU test: `stuff` covers integer DSP-like ops, debug/perf-monitoring, and a sizable MDMX set built through `nsel2/nsel3` macros; integration is broad opcode/operand acceptance for this CPU.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vr5500.s`
Positive VR5500 test: similar to VR5400 integer/debug/perf coverage but adds `prefx`, `wait`, `ssnop`, `clo/dclo/clz/dclz`, `luxc1/suxc1`, and TLB ops; comments note known disassembler ambiguity for `pref`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/vxworks1.s`
VxWorks relocation/macro test: `la/lw/sw/ulw/usw` reference local and global data symbols, likely checking target-specific symbol treatment and small-data/addressing rules; the runtime content is irrelevant.

## `sources/binutils-gdb/gas/testsuite/gas/mips/xlr-ext.s`
Positive XLR extension test: `text_label` uses `daddwc`, `ldaddw*`, `swapw*`, and message instructions `msgwait/msgld/msgsnd`; integration is assembler support for XLR-specific mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/xpa-err.s`
Negative XPA toggle test: `foo` assembles one `mfhc0`, disables `xpa`, then attempts `mthc0`; this isolates directive-controlled feature rejection.

## `sources/binutils-gdb/gas/testsuite/gas/mips/xpa-virt-err.s`
Negative combined-feature test: `mfhgc0/mthgc0` are attempted while toggling `noxpa` and `novirt`, proving XPA virtualization instructions require both features enabled; directive state transitions are the entire point.

## `sources/binutils-gdb/gas/testsuite/gas/mips/xpa.s`
Positive XPA/XPA+virt test: `test_xpa` covers `mfhc0/mthc0` and `mfhgc0/mthgc0` with plain and select-field operands under `noat/noreorder/nomacro`; integration is opcode/operand acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/1cjmp1b.s`
MMIX forward/backward numeric-label test using `1:` and `1f/1b`; purpose is parser resolution of local labels, with no other semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/1hjmp1b.s`
Same numeric-label test in MMIXAL “H/F/B” style (`1H`, `1F`, `1B`), validating alternate local-label syntax resolution.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/align-1.s`
Alignment sanity test: `BYTE/WYDE/TETRA/OCTA/SWYM` are interleaved with labels `a/b/c/Main` to verify natural alignment and aligned symbol values for data and instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/basep-1.s`
Simple MMIX base-plus-offset relocation test: `b GREG @`, `a TETRA 42`, then `LDO $43,a+52`; integration is GREG-based address folding.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/basep-10.s`
Weak-symbol/GREG interaction test: weak `w1/w3` and local `w4` are mixed with `GREG` definitions and `LDA` uses to ensure base-plus-offset handling stays correct with symbol weakness.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/basep-11.s`
Weak-symbol base-plus-offset test without explicit GREG definitions, ensuring relocations against weak/local symbols are still handled correctly by the assembler pipeline.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/basep-2.s`
Extended base-plus-offset coverage: multiple `GREG` bases across separate `LOC` regions and mixed `LDO/LDA` against both nearby and older symbols test address-base selection across sections/locations.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/basep-3.s`
Shows `PUSHGO` can participate in base-plus-offset addressing: `GREG fn` plus `PUSHGO $42,fn`; this is a focused relocation-form regression.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/basep-8.s`
COMM-symbol base-plus-offset test: `.comm/.lcomm` symbols are used before and after declarations in `LDA`, probing how GAS treats common storage as relocation bases.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/basep-9.s`
Variant of the COMM-symbol test with `GREG` definitions for some common symbols, checking which can legally anchor base-plus-offset optimization.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/bspec-1.s`
Basic `BSPEC/ESPEC` test: encloses `TETRA forw` inside a block-specific section marker; integration is MMIX-specific special-section directive handling.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/bspec-2.s`
Extended `BSPEC` test with multiple spec numbers and mixed `TETRA/OCTA`, checking repeated block handling and coexistence of different spec IDs.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/builtin1.s`
Built-in-name handling test: local symbol `rJ IS 20` coexists with `GET/PUT` special-register operands `rJ` and `:rJ`; it verifies parser context distinguishes built-in special registers from ordinary symbols.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/byte-1.s`
Valid `BYTE` sequence test: mixes strings, hex, integers, and symbol arithmetic (`number IS 42`) across labels `label/lab2`; integration is constant parsing and data emission.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/bz-c.s`
Constant-reaching test: `BZ` to large constants `i1/i2` ensures far constant expressions are accepted rather than mis-range-checked as branches.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/comment-1.s`
Parser robustness test for MMIX comments: nearly every instruction and pseudo is followed by naked comment text after operands; integration is tokenization and end-of-line comment handling.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/comment-2.s`
Minimal comment regression: `Main POP 123456 ignore; x y z` checks comment parsing on an operand-bearing instruction.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/comment-3.s`
Special-case parser test: `im GREG @ home` ensures `@` in comment-like position is not misread as an operator when parsing GREG expressions.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/cons-1.s`
Constant-emission edge case: empty `OCTA` should produce a single zero expression; integration is pseudo handling of omitted operands.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/cons-2.s`
Character-constant data test: `BYTE` and `OCTA` use `'a'`, `'b'`, `';'`, etc., validating character-literal encoding in MMIX syntax.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bpo1.s`
Negative base-plus-offset test: `SAVE` and `UNSAVE` with symbol operands must be rejected; dg annotations show expected diagnostics, making this an assembler-error oracle.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bpo2.s`
Negative test for missing GREG base: `LDO $43,a+52` without suitable GREG should error, proving base-plus-offset relocations are not silently passed through.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bpo3.s`
Larger missing-GREG negative matrix: multiple `LDO/LDA` uses across `LOC` regions all expect “no suitable GREG definition”; study note is that address-base synthesis is mandatory here.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bpo4.s`
Negative `PUSHGO` base-plus-offset test: without a suitable GREG, `PUSHGO $42,fn` must fail, extending the previous rule to control-transfer forms.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bpo5.s`
Negative constant-symbol mix test: `IS` constants and undefined-like names are used in `LDO/LDA` base-plus-offset positions, all expected to fail without GREG support.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bpo6.s`
Negative common/weak-symbol merging test: some `LDA` uses against common or weak symbols should work while others must fail, verifying GAS does not over-merge potentially linker-merged symbols.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bspec-1.s`
Negative `BSPEC` nesting test: `BSPEC` without matching `ESPEC` at EOF must error.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bspec-2.s`
Negative nested-`BSPEC` test: a second `BSPEC` while one is active must be rejected.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bspec-3.s`
Negative stray-`ESPEC` test: `ESPEC` without a preceding `BSPEC` must error.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bspec-4.s`
Negative repeated-`ESPEC` test: after a valid close, another `ESPEC` must still error.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-bspec-5.s`
Validation test for `BSPEC` argument range/type: legal `0` and `65535` are contrasted with `65536`, symbols, and `-1`; integration is expression classification for directive operands.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-builtin.s`
Negative built-in-name test under `-no-predefined-syms`: symbols `RJ` and `other` should not satisfy `GET/PUT` special-register operands, proving the parser still validates actual register names.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-byte1.s`
Preformatter error test: unterminated strings inside `BYTE` should trigger file-level diagnostics; comments note parser confusion but accept that any clear error is sufficient.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-byte2.s`
Range/type test for `BYTE`: negative, >255, and non-pure-number expressions are rejected while valid boundary forms succeed; local numeric labels also appear in expressions.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-case.s`
Case-sensitivity test: lowercase MMIXAL pseudos like `is`, `greg`, and `local` should not be accepted; this guards mnemonic namespace rules.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-fb-1.s`
Negative local-label syntax test: `1H`/`2H` alone on a line and mixing `H` labels with dot-pseudos should error; integration is frontend syntax policing.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-fb-2.s`
Negative indeterminable local-label/`LOC` test: forward/backward numeric labels combined with unresolved sections and unknown symbols should trigger “indeterminable” or “unknown” diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-greg1.s`
Capacity test for anonymous `GREG` allocation: `.rept 223` intentionally exceeds the register pool, expecting “too many GREG registers allocated.”

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-insn.s`
Operand-range/type error test: malformed `FLOT` and oversized `LDA` Z-field operands must be rejected; it targets instruction operand encoding checks directly.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-is-1.s`
Negative `IS` syntax test: `IS` requires a label field, so unlabeled forms should error even when referencing local labels.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-1.s`
Negative `LOC` monotonicity test: after `LOC #200`, stepping backward to `#100` must error.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-10.s`
Same backward-step test in high-address segment `#80 << 56`, showing the rule applies regardless of segment base.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-2.s`
Backward-step `LOC` test in segment `#20 << 56`; same integration role as the other `err-loc-*` files.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-3.s`
Alignment-vs-location error test: after `LOC ... + #202`, emitting `OCTA` should fail because required alignment exceeds the chosen absolute location.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-4.s`
Instruction alignment test: `SWYM` at `LOC #201` should error because code must be TETRA-aligned.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-5.s`
Absolute-location alignment test with `.p2align 0` and `SWYM` at odd absolute address; purpose is rejecting unaligned data/code at fixed locations.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-6.s`
Same unaligned absolute-location test but in plain low address space (`LOC #201`).

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-7.s`
Unaligned absolute-location test using `TETRA` instead of `SWYM`, proving the rule applies to data too.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-8.s`
Low-address variant of the previous `TETRA` absolute-alignment error case.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-loc-9.s`
Backward-step `LOC` test in segment `#70 << 56`; same monotonicity rule across segment bases.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-local1.s`
Negative `LOCAL` placement test: `LOCAL 128` before entering code/data must error, then data is established via `LOC Data_Segment`; integration is directive placement validation.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-local2.s`
Minimal variant proving `LOCAL` outside code/data is an error even without later recovery.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-ser-1.s`
Negative serial-number operator test: `&a` in expressions should trigger “serial number operator is not supported”; comments note extra parser noise is expected.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-set.s`
`SET` operand-range test: register and symbol forms are legal, but `Y IS 967` makes `SET $7,Y` overflow the allowed immediate field.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/err-swym1.s`
Negative `SWYM` operand-count/range test: too-large and negative byte fields plus too many operands are explicitly enumerated to validate strict encoding bounds.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/expr-1.s`
Expression-evaluation sanity test from TAOCP: `Main OCTA #ab<<32+k&~(k-1)` with `k IS #cdef00`; useful as a parser precedence/reference sample.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/fb-1.s`
Positive FB-label/GREG test: `9H GREG ...` and later `MOR $45,9B,56` ensure local numeric labels work inside GREG definitions and references.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/fb-2.s`
Broader forward/backward numeric label test across `IS`, `LOC`, `BYTE`, `GREG`, `LDA`, `OCTA`, and `WYDE`; this is the positive counterpart to the FB error cases.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/get-op.s`
Operand-kind test for `GET`: mixes symbolic and literal destination registers plus special-register names `rJ/rG/rZZ`; integration is operand parser classification.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/geta-c.s`
Far-constant `GETA` test: large constants `i1/i2` should assemble without range failure, similar to `jump-c.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/geta-op.s`
Operand-pattern test for `GETA`, branches, and `PUSHJ`: uses local labels, symbols `X/X0`, and numeric expressions to validate allowed register/immediate combinations.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg1.s`
MMIXAL `GREG` feature test: named, anonymous, symbol-based, and `@`-based GREGs are defined before code label `Main`; it checks allocation, merging, and symbol binding behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg2.s`
GNU-syntax `.greg` analogue of `greg1.s`, including use-before-definition and anonymous forms; integration is directive parsing outside MMIXAL syntax.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg3.s`
GREG relocation use test: global `areg GREG Main+4` is later consumed in `LDOU`; this verifies GREG symbols can participate in address operands.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg4.s`
Tiny control-transfer/GREG test: `GREG @` followed by `GO $0,x` checks using the current location as a base register anchor.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg5.s`
Data-segment/`LOC`/`GREG` interaction test: `x IS Data_Segment+4`, data is placed at `y`, then `GREG x` is used before returning to code for `LDA $44,y`.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg6.s`
Variant where `GREG y` is defined and later `LDA $44,x+88` is emitted, checking symbol-vs-absolute base handling across `LOC` switches.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg7.s`
Absolute-location variant with `x IS 4` and `GREG x`, ensuring non-section-relative constants in GREG definitions behave correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg8.s`
Companion absolute-location variant with `GREG y` and later `LDA $44,x+88`; useful for comparing symbol and constant bases.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/greg9.s`
Capacity positive test: `.rept 222` allocates the maximum anonymous GREG count without overflowing, complementing `err-greg1.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/group-1.s`
Single-line ELF group-section syntax test: `.section .text,"axG",@progbits,.foo,comdat` validates COMDAT/group attribute parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/hex.s`
Hex-literal syntax test: `#`-prefixed MMIXAL hex values are used in `SETL` expressions, checking literal parsing and arithmetic mixing.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/hex2.s`
Additional hex/local-label parsing test: `setl` uses `#1F`, `#1B2F`, `0x...`, and numeric labels `0:/1:/9:` to ensure no ambiguity between hex suffixes and backward labels.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/is-1.s`
Positive `IS` with here-labels: several `H/F/B` labels define constants that are later emitted in `TETRA`; integration is local-label arithmetic in symbol definitions.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/jmp-op.s`
Simple `JMP` operand test: local labels `here/there/at` are used in small cycles to ensure plain jump operands parse and relocate correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/jump-c.s`
Far-constant `JMP` acceptance test using large constants `i1/i2`; like `GETA`/`PUSHJ` constant tests, it ensures no spurious range failure.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/list-insns.s`
Very large MMIX instruction catalog: `Main` and local numeric labels exercise almost the entire ISA and operand taxonomy, making this the primary positive parser/encoder reference for MMIX tests.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/list-pseudoints.s`
Pseudo-op listing sanity test: lowercase `tetra/octa/wyde/byte` under labels `start/start2` validate pseudo parsing and output formatting.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/list-textfirst.s`
Section-order sanity test: data is emitted before `.text`, then a `.byte` instruction in `there`; integration is listing/section switching correctness.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/loc-1.s`
Positive `LOC` round-trip test: code at `Main`, data at `m2`, then back to code via `LOC m2+24`; this checks section switching and symbol addressing without errors.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/loc-2.s`
Tests `LOC` before any code so `Main` gets the correct absolute position after initial placement at `256`; useful for symbol-value initialization.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/loc-3.s`
Positive multi-segment `LOC` test switching between high data and low code, then back via symbol-relative `LOC`; integration is legal forward movement across sections.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/loc-4.s`
Miscellaneous `LOC` paths: starts with code, moves to `Data_Segment`, then to absolute `#10`; intended to hit otherwise untested location-counter transitions.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/loc-5.s`
Another `LOC` path test using a code label `t`, data segment placement, a high absolute segment, and a return to `t+4`; useful for mixed absolute/symbolic location control.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/loc-6.s`
Regression for high absolute `LOC #8000000000000000`: ensures GAS does not misinterpret it as negative or reject it, then `GETA` references `Boot`.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/loc-7.s`
Companion high-address `LOC` regression with two nearby 64-bit absolute locations and labels `Boot/Toot`; again the point is acceptance of large absolute counters.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/local-1.s`
Positive `LOCAL` directive test: symbols and literal register numbers are declared local, followed by code to satisfy placement restrictions; integration is symbol-visibility directive handling.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/locall1.s`
Local-symbol stripping test: various labels resembling compiler-generated `L:*`/`LC:*` are marked global or left local to check which names survive as local symbols.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/odd-1.s`
Assorted odd-operand sanity test: mixes `GREG`, `RESUME`, `TRIP`, `UNSAVE`, `TRAP`, `CMPU`, `SET`, and `BYTE` with unusual operand classes to hit obscure parser paths.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/op-0-1.s`
Zero-valued symbol operand test: `zero0/1/2 IS 0` are used in `JMP`, `GETA`, and `PUSHJ`; integration is ensuring zero-valued symbols don’t get special-cased incorrectly.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/pop-op.s`
`POP` operand-kind test: immediate and symbol-defined 16-bit fields are mixed to validate the `POP` instruction’s operand parser.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/pr25331.s`
Large real-world MMIXAL/GNU hybrid regression from generated C: it uses `LOC`, `.section`, `IS`, ABI-like stack frame setup, symbol globals, and many data/control operations; study note is that its value is realistic layout/symbol handling, not human readability.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/prefix1.s`
`PREFIX` directive test: successive prefixes (`pre`, `fix`, `:aprefix`, `:` reset) are applied to labels and references, ensuring symbol renaming composes correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/prefix2.s`
Prefix-vs-register-name sanity test: `PREFIX pre` then `:Main ADDU $1,$22,$233` ensures prefixes do not interfere with register token parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/prefix3.s`
GREG/prefix interaction test: prefixes change between GREG definition and use (`a1`, `a2`, `someplace`), verifying definitions are bound to resolved symbols, not current textual prefix state.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/pseudo-1.s`
Pseudo-string emission test: `Main TETRA "    ",#a,0` checks mixed string and numeric arguments in a data pseudo.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/pushgo-op.s`
Extensive `PUSHGO` operand taxonomy test: symbolic and literal X/Y/Z fields are combined across optional forms, making it the main operand-acceptance source for this instruction.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/pushj-c.s`
Far-constant `PUSHJ` test: large constants `i1/i2` should assemble without range rejection, mirroring `JMP`/`GETA` constant cases.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/put-op.s`
`PUT` operand-kind test: special registers `rJ/rG/rZZ` are paired with symbolic, register, and zero-valued operands; integration is parser classification for `PUT`.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/reg-op.s`
All-register operand test (`$`-type): several FP arithmetic instructions mix symbolic and numeric register operands to validate register-expression parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/reg3-op.s`
Three-operand register/constant test: integer ALU instructions are exercised where the third operand may be register or immediate, covering parser dispatch between forms.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/regt-op.s`
Large test for “T”-type operands: load/store/go-style instructions are exercised with register, register+offset, and optional-offset forms; this is a core MMIX addressing-mode parser source.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/regx-op.s`
“X”-type operand test: `PRELD/PREGO/SYNCD/PREST/STCO/SYNCID` use constant first operands and varied second/third operands to validate mixed immediate/register encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/regy-op.s`
“Y”-type operand test for `NEG/NEGU`: mixes constant and symbolic Y with register/immediate Z, exercising the special second-operand encoding rules.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/relax1.s`
Large MMIX relaxation boundary test: `JMP/GETA/PUSHJ/B*` targets are placed just within and just beyond reach using carefully chosen `.space` gaps; integration is stub generation and relaxation threshold correctness.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/relax2.s`
Sectioned `PUSHJ` stub boundary test generated with `.irp`: multiple text sections create cases where one or more required stubs may themselves become unreachable; this is a high-value relaxation/stub-placement regression.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/reloc16.s`
Relocation-width test for 16-bit extern references: `SETL`, `POP`, and `SWYM` reference `foo/bar/baz` with addends, checking emitted 16-bit relocation records.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/reloc8.s`
8-bit relocation test: `SYNCD`, `NEGU`, `SWYM`, `TRIP`, and `RESUME` reference externs plus local `localsym`; integration is byte-sized relocation emission.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/reloclab.s`
Label-relocation and relaxation test: extern labels are used in `GETA/PUSHJ/BOD/JMP` while local `here/there` references are mixed in; this checks that external relocations coexist with local relaxation.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/resume-op.s`
`RESUME` operand test: symbolic values `X/XX` and explicit `0/1` validate the restricted operand class for this instruction.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/round2-op.s`
Two-operand rounding instruction test: `FLOT/FLOTU/SFLOT/FINT/FIX/FIXU` are used without explicit rounding mode to ensure the shorter forms parse correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/roundi-op.s`
Round-type “R/I” operand test: explicit rounding modes like `ROUND_OFF`, numeric aliases, and mixed immediates validate mode-field parsing for float conversion instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/roundr-op.s`
Round-type operand test focused on result-rounding instructions `FINT/FIX/FIXU/FSQRT`; purpose is parser/encoding of the rounding-mode slot.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/save-op.s`
`SAVE` operand-class test: register aliases `X/X0` confirm only allowed register numbers are accepted in the `SAVE` pseudo.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/set.s`
`SET` mapping test: register and symbol destinations plus immediates exercise how `SET` lowers to `OR(I)`/`SETL`-style encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/swym-op.s`
Operand-kind test for `SWYM/TRAP/TRIP`: symbolic 24-bit and split-field forms validate flexible immediate parsing across these system instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/swym-opreg1.s`
Mixed register/immediate operand test for `SWYM/TRAP/TRIP`, including invalid-looking but syntactically interesting cases; useful for seeing which positions accept registers versus pure constants.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/swym-opreg2.s`
Single regression case: `Main TRAP foo+567` checks relocation/addend handling for the compact one-operand form.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/sym-1.s`
Symbol-name syntax test: leading/trailing `:` on globals and locals are used deliberately to verify exactly one leading colon is stripped and trailing label colons are handled correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/sync-op.s`
`SYNC` operand test: zero, one, symbol-defined, and large immediates validate the allowed range/class of the synchronization code operand.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/two-op.s`
Two-operand 16-bit immediate instruction test: `SETH/SETMH/ORH/.../ANDNL` use symbolic and literal 16-bit fields to validate immediate parsing and lowering.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/unsave-op.s`
`UNSAVE` operand-class test mirroring `save-op.s`: verifies only valid register forms are accepted in the second operand.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/weak1.s`
Weak-symbol relocation test: weak `foo` is both branch target (`PUSHJ`) and data reference (`.quad foo`), checking weak binding in code and data relocations.

## `sources/binutils-gdb/gas/testsuite/gas/mmix/zerop-1.s`
Zero-operand instruction test: naked `TRAP`, `SWYM`, `TRIP`, `JMP`, and `POP` forms ensure GAS allows omitted operands where MMIXAL does.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/add.s`
Positive MN10200 arithmetic test: `add/addc/addnf` cover register-register and immediate-to-data/address-register forms, mostly exercising operand encoding widths and signed immediate ranges.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/bcc.s`
Branch-condition catalog for MN10200: `foo` is targeted by all standard conditional branches and `bra`, providing baseline branch encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/bccx.s`
Extended-condition branch catalog: `beqx/bnex/.../bnsx` verify the alternate “x” branch family parses and encodes.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/bit.s`
Small bit-manipulation test: `btst`, `bset`, and `bclr` cover immediate and register-memory forms; integration is operand-class coverage for bit instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/cmp.s`
Comparison instruction coverage: register/data/address combinations plus immediate ranges to data/address registers verify `cmp` encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/ext.s`
Extension-op test: `ext/extx/extxu/extxb/extxbu` cover sign/zero extension variants for data registers.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/logical.s`
Logical-op coverage: `and/or/xor/not` with registers, immediates, and `psw` destination exercise special-register acceptance and immediate-size rules.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/mov1.s`
Basic move/load test: register moves, special-register transfers (`psw/mdr`), and memory loads with base+displacement forms validate common MN10200 addressing modes.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/mov2.s`
Additional load/address-register test: indexed loads, absolute loads, and memory-to-address-register forms extend the coverage started in `mov1.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/mov3.s`
Store-path test: data/address-register stores to base+disp, indexed, and absolute destinations validate write encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/mov4.s`
Completes move coverage with address-register stores, absolute writes, and immediate moves into data/address registers.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/movb.s`
Byte-move test: `movb` covers byte loads/stores through displacement, indexed, and absolute modes; integration is size-specific addressing encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/movbu.s`
Unsigned-byte load test: `movbu` exercises base, displaced, indexed, and absolute forms, focusing on zero-extension load variants.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/movx.s`
Extended-width move test: `movx` load/store variants check the separate opcode family for extended transfers.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/muldiv.s`
Minimal multiply/divide coverage: `mul`, `mulu`, and `divu` validate arithmetic opcode presence for this architecture.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/other.s`
Miscellaneous control-flow/system test: `jmp/jsr` in absolute and register-indirect forms plus `rts/rti/nop`; study note is that it is a catch-all opcode presence file.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/shift.s`
Shift/rotate opcode test: `asr/lsr/ror/rol` on data registers provide baseline encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mn10200/sub.s`
Subtraction coverage: register, address-register, immediate, and `subc` variants mirror the add/cmp tests for the subtract family.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/add.s`
MN10300 positive add test: same role as the MN10200 version but adds stack-pointer immediate forms, reflecting the larger ISA’s operand set.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33-2.c`
Test generator for AM33 2.0 instructions: defines register name tables, operand emitters (`freg/areg/dreg`, PC-relative offsets), macro helpers, and grouped instruction definitions used via `../all/test-gen.c`; integration is source-generation of golden assembler/disassembler tests, with main risks in manual bit-placement logic and dynamic string construction.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33-2.s`
Generated AM33 2.0 positive catalog: grouped labels like `dcpf`, `bit`, `fmovs`, `sfparith`, `condjmp` enumerate many operand/value combinations; it is the concrete output of `am33-2.c` and serves as a broad encoder/disassembler oracle.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33.s`
AM33 feature test: covers extended `call`, `movm`, special register transfers (`usp/ssp/msp/pc/epsw`), cache/system ops, and large-mask register lists like `exreg0/all`; integration is CPU-specific mnemonic acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33_2.s`
AM33 ISA smoke test: mixes core integer ops, extended registers (`xr*`), memory modes, MAC variants, saturation, swap, and bit search; useful as a compact positive opcode sampler.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33_3.s`
Immediate/displacement-focused AM33 test: 16-bit immediates and `(...,sp)`/postincrement addressing are applied across ALU, moves, MAC, and combined forms; integration is operand-width encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33_4.s`
Large-displacement AM33 test around `0x1ffeff`: same instruction families as `am33_3.s` but targeting wider displacement/immediate paths and absolute memory modes.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33_5.s`
Even larger immediate/displacement test around `0x7ffefdfc`, plus `dmach*`, 4-register multiply forms, and negative stack displacements; integration is wide-operand encoding edge coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33_6.s`
Combined-operation encoding test: synthetic mnemonics like `add_add`, `cmp_mov`, `sub_asl` vary register and literal forms, targeting fused/compound instruction encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33_7.s`
Continuation of compound-encoding tests: completes remaining `cmp/sub/mov` literal cases and adds `and_*` and `dmach_*` fused operations.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/am33_8.s`
Final compound-encoding block: covers `xor_*`, `swhw_*`, `or_*`, `sat16_*`, and conditional load forms like `mov_llt`; it is specialized encoder coverage for less-common AM33 patterns.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/bcc.s`
MN10300 branch-condition catalog mirroring the MN10200 file, providing baseline encoding coverage for all standard conditions.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/bit.s`
More extensive bit-op test than MN10200: includes large immediates and memory targets with displacement and absolute addressing for `btst/bset/bclr`.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/cmp.s`
Comparison coverage for MN10300, including immediates to address registers and larger displacement ranges; integration is standard operand encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/ext.s`
Extension-op smoke test: `extb/extbu/exth/exthu` variants confirm the richer sign/zero-extension instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/extend.s`
AM33 extension-feature test: `putx/getx`, `mulq/mulqu`, `sat16/sat24`, and `bsch` validate non-core arithmetic/data-path opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/logical.s`
Logical-op coverage with larger immediates and `psw` destination forms; integration is immediate-range and special-register acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/loop.s`
Loop-condition opcode test: `leq/lne/lgt/lge/lle/llt/lhi/lcc/lls/lcs/lra/setlb` cover loop/branch-condition helpers unique to this ISA.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/mov1.s`
Core move/load test: expands on MN10200 with stack-pointer addressing and `psw` transfer placement differences; integration is common data movement coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/mov2.s`
Additional load/address-register coverage: includes `(131071,sp)` and `mov (32,a1),sp`, testing stack-pointer and address-register destination encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/mov3.s`
Store coverage with stack-pointer destinations added to the base/indexed/absolute matrix.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/mov4.s`
Completes move/store coverage by adding address-register stores to stack slots and immediates into both data and address registers.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/mov5.s`
AM33 stack-pointer immediate move boundary test: `mov` into `sp` uses small, large positive, and negative 23-bit edge values; useful for immediate-range verification.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/movbu.s`
Unsigned-byte load/store coverage with stack-pointer, indexed, and absolute forms; integration is byte-size addressing and zero-extension behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/movhu.s`
Unsigned-halfword load/store analogue of `movbu.s`, validating size-specific encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/movm.s`
Register-list move test: `movm` between `(sp)`/`(usp)` and bracketed register sets exercises list parsing and special-stack-register support.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/movpc.s`
AM33 special-register move test: `mov pc,<reg>` is emitted for all `a/d/r` registers, confirming PC as a legal source.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/muldiv.s`
Minimal multiply/divide coverage for MN10300 including signed `div` in addition to `divu`.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/other.s`
Miscellaneous control/system test: `clr/inc/inc4`, `jmp`, `call/calls`, `ret/retf/rets/rti/trap/nop/rtm` provide a general opcode-availability sweep.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/pr11973.s`
Regression for symbol/address expression handling: `.org`, `.equ` chains define high addresses like `sub_7BC01234`, then `call` references them from later procedures; integration is long-address resolution rather than instruction diversity.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/pr997.s`
Tiny data-expression regression: `msglen=.-msg-1` followed by `msglen=msglen & 0xff` checks symbol reassignment and arithmetic in the data section.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/relax.s`
Branch relaxation test for AM33_2: several sections (`.rlcb`, `.rlfcb`, `.rscb`, etc.) place conditional and float-conditional backward branches just beyond short/long thresholds using `.fill`; integration is relaxation length selection.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/shift.s`
Shift/rotate coverage with both register and immediate counts, plus `asl2`; this is the standard MN10300 shift encoding test.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/sub.s`
Subtraction coverage: register and large-immediate forms plus `subc` validate subtract-family encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mn10300/udf.s`
Undefined/custom instruction family test: many `udfNN` and `udfuNN` variants are exercised with register and varied immediate widths, serving as a dense opcode-space parser test.

## `sources/binutils-gdb/gas/testsuite/gas/mri/char.s`
MRI syntax character-constant test: `dc.b/dc.l` use single, multi-character, and doubled-quote character literals to verify MRI literal parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mri/comment.s`
MRI comment-format test: `*`, `;`, inline text, and comma-led trailing comment forms coexist with `xref/xdef/equ/dc.l`; integration is lexical/comment parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mri/common.s`
MRI common-section test: `common` declarations are mixed with data emission and symbol references, checking common symbol creation and reuse.

## `sources/binutils-gdb/gas/testsuite/gas/mri/constants.s`
MRI constant-syntax test: binary, octal, decimal, hex, and character constants are defined with `equ` and consumed by `moveq.l`; useful as a compact literal-syntax reference.

## `sources/binutils-gdb/gas/testsuite/gas/mri/empty.s`
Empty MRI macro test: macro `SBT` accepts various argument texts including parenthesized content; integration is macro invocation parsing when the body emits nothing.

## `sources/binutils-gdb/gas/testsuite/gas/mri/equ.s`
Minimal MRI `EQU` directive test: `SYMBOL EQU 4` under `XDEF` verifies the directive maps to a global absolute symbol.

## `sources/binutils-gdb/gas/testsuite/gas/mri/expr.s`
MRI expression-operator test: relational, shift, logical, string, and grouped operators are used in `equ` definitions, targeting expression parser semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mri/float.s`
MRI floating-constant test: `dc.d/dc.s` use unusual hex and exponential syntaxes like `:1234_...` and `1_e_1`; integration is floating literal parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mri/for.s`
Structured MRI `for` pseudo-op test: loop forms with `to/by` and `downto`, plus `break/next`, validate higher-level control-structure expansion.

## `sources/binutils-gdb/gas/testsuite/gas/mri/if.s`
Structured MRI `if/else/endi` test: nested comparisons with `<gt>`, `and`, `or` verify control-structure parsing and condition syntax.

## `sources/binutils-gdb/gas/testsuite/gas/mri/label.s`
MRI label/comment style test: `LABEL DC.L SYMBOL` plus `*`/`!` comments checks non-colon labels and alternate comment leaders.

## `sources/binutils-gdb/gas/testsuite/gas/mri/moveml.s`
MRI register-list alias test: `asdf reg a0-a2/d2-d7` and `fdsa equ $16000` are used with `movem.l` in all directions; integration is MRI register-mask syntax and symbol substitution.

## `sources/binutils-gdb/gas/testsuite/gas/mri/repeat.s`
Structured MRI `repeat/until` test: empty and counted loops verify expansion of repeat constructs and condition parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mri/semi.s`
Macro/comment punctuation test: macros emit `'; '` and `': '`, ensuring semicolon and colon characters are handled correctly in MRI macro bodies and data strings.

## `sources/binutils-gdb/gas/testsuite/gas/mri/while.s`
Structured MRI `while/endw` test: both empty and incrementing loops validate parsing of while-form control structures.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/attr-430-small.s`
MSP430 ABI attribute test: `.mspabi_attribute` entries declare ISA 430 and small code/data models; integration is ELF attribute section emission.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/attr-430x-large-any.s`
Attribute variant for 430x large model with `.gnu_attribute 4,2` marking “Any” data region; purpose is combined ABI/GNU attribute emission.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/attr-430x-large-lower.s`
Same large-model attribute test but with `.gnu_attribute 4,1` for “Lower” data region, covering the alternate data-region value.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/bad.s`
Negative MSP430(X) test: malformed size suffixes, out-of-range `adda` immediates, and interrupt-state hazard patterns (`eint/dint`, SR writes) are combined to exercise diagnostics and warnings; comments are the expected behavior spec.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/either-data-bss-sym.s`
Section-placement test: symbols `a` and `b` are placed in `.either.data` and `.either.bss` with a trivial looping `main`; integration is section naming and symbol typing, not instruction logic.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/empty.s`
Minimal non-empty object test: `foo` contains a single `.word 0`, likely used as a baseline/empty-file regression.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/errata_fixes.s`
Positive errata-fix insertion test: `errata` emits patterns for CPU4/11/12/19 where GAS should encode safe forms or insert NOPs around `push`, PC writes, `cmp/bit pc`, and CPUOFF-setting instructions.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/errata_warns.s`
Warning-oriented errata test: many suspicious SR/PC/stack-offset patterns should provoke warnings rather than automatic fixes; comments precisely state the errata rules being exercised.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/fini-array.s`
Section-emission test for `.fini_array`: contains a `.short 42` plus a trivial `main`, so the main role is ELF section typing/alignment.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/high-data-bss-sym.s`
Skeleton file with only `main`; likely paired with linker scripts or driver options to check placement when high data/bss sections are synthesized externally, so visible source content is intentionally minimal.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/init-array.s`
`.init_array` section emission test mirroring `fini-array.s`, with a trivial `main`; integration is constructor-array section generation.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/low-data-bss-sym.s`
Low-memory data/bss section placement test: `a` and `b` live in `.lower.data` and `.lower.bss`, while `main` loops forever; useful for section naming and symbol metadata validation.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/msp430x.s`
Large positive MSP430X catalog: `foo` covers extended arithmetic, addressing modes, 20-bit immediates, aliases, `calla/bra`, stack/register block ops, repeated shifts, and interrupt-related aliases; this is the main assembler feature coverage file for MSP430X.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/nop-dint.s`
Warning test for missing NOPs after interrupt disable: `DINT` and equivalent SR-clearing aliases are separated by ordinary instructions to check common 430/430x post-disable hazard diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/nop-eint.s`
Warning test for missing NOPs around interrupt enable on 430x: `EINT` and SR-setting aliases are followed by ordinary instructions, plus chained `EINT/DINT` cases; integration is hazard-warning logic.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/nop-int.s`
Mixed interrupt-enable/disable hazard test: `fn1` contains canonical `EINT`, `DINT`, alias forms, and chained combinations with comments describing 430 vs 430x expectations; this is the clearest study note for interrupt-NOP policy.

## `sources/binutils-gdb/gas/testsuite/gas/msp430/nop-unknown-intr.s`
Unknown-interrupt-state warning test: moves from memory/registers into `R2/SR` are followed by non-NOP instructions to ensure GAS warns when it cannot determine whether interrupts changed.


