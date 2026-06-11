## `sources/llvm-project/llvm/test/MC/RISCV/zfa-valid.s`
Purpose: exhaustive positive/negative MC test for RISC-V `Zfa` floating-point instructions across RV32/RV64. It covers `fli.{s,d,h,q}` literal loading with canonical decimal/hex spellings plus `min/inf/nan`, `fminm/fmaxm`, `fround/froundnx` with rounding-mode defaults and overrides, `fcvtmod.w.d`, and quiet-compare mnemonics (`fltq/fleq` plus `fgtq/fgeq` aliases); dependencies are `llvm-mc`, `llvm-objdump`, `FileCheck`, and `-mattr=+zfa,+q,+zfh`; integration role is assembler/disassembler/encoding stability, with main risk being the huge duplicated matrix hiding regressions in canonical printing or extension gating.

## `sources/llvm-project/llvm/test/MC/RISCV/zfa-zfhmin-zvfh-valid.s`
Purpose: narrow compatibility test proving `fli.h` is accepted when half support comes from `Zvfh` alongside `Zfhmin`. Important configuration is `-mattr=+zfa,+zfhmin,+zvfh`; integration role is guarding the feature-combination logic for half-precision Zfa instructions; risk is that this is only a single-instruction probe, so broader Zvfh/Zfa interactions are out of scope.

## `sources/llvm-project/llvm/test/MC/RISCV/zibi-invalid.s`
Purpose: negative diagnostics for experimental `Zibi` branch-with-immediate instructions `beqi` and `bnei`. It checks two operand classes separately: compare immediates must be non-zero and in `[-1, 31]`, and branch offsets must be 2-byte aligned and in `[-4096, 4094]`; integration role is parser/validator coverage for `+experimental-zibi`; risk is tight coupling to exact diagnostic text and operand-column locations.

## `sources/llvm-project/llvm/test/MC/RISCV/zibi-long-conditional-jump.s`
Purpose: relaxation/expansion behavior for `beqi`/`bnei` when branch targets are in range vs out of range. In-range cases stay single instructions, while out-of-range cases invert the branch and emit `jal zero, ...`; dependencies are `+experimental-zibi`, optional `+relax`, `.fill`, and objdump disassembly; study note: this file is about instruction selection after range analysis, not raw encodings.

## `sources/llvm-project/llvm/test/MC/RISCV/zibi-valid.s`
Purpose: positive encoding/disassembly coverage for `beqi` and `bnei` plus missing-extension failures. Important cases hit signed compare-immediate boundaries, near-limit branch offsets, and an unresolved symbol form (`undef+1`) that disassembles as inverted branch plus jump with `R_RISCV_JAL`; integration role is end-to-end MC/object/relocation coverage for `Zibi`; risk is that printed target addresses vary with layout, so the test relies on canonical objdump behavior.

## `sources/llvm-project/llvm/test/MC/RISCV/zicfilp-invalid.s`
Purpose: negative bound check for `lpad` immediate encoding. The only visible rule is that the immediate must fit `[0, 1048575]`; the comments also record that `lpad` is intentionally accepted by assembler/disassembler even without `Zicfilp`, so this file isolates range checking rather than feature gating.

## `sources/llvm-project/llvm/test/MC/RISCV/zicfilp-valid.s`
Purpose: positive test for `lpad` assembly/disassembly both with and without `+experimental-zicfilp`. Important symbol/config detail: `lpad 22` prints as `auipc zero, 22` in the asm stream while disassembly still shows `lpad 22`; integration role is canonicalization coverage for a permanently-available instruction spelling; risk is alias-printing drift between assembler and disassembler.

## `sources/llvm-project/llvm/test/MC/RISCV/zicfiss-invalid.s`
Purpose: negative operand validation for shadow-stack instructions. It enforces special register restrictions: `sspopchk` only `ra/t0`, `c.sspush` only `ra`, `c.sspopchk` only `t0`, `sspush` only `ra/t0`, and `ssrdp` cannot target `x0`; dependencies are `+experimental-zicfiss,+zcmop,+c`; integration role is operand-class validation, with risk tied to exact error wording.

## `sources/llvm-project/llvm/test/MC/RISCV/zicfiss-valid.s`
Purpose: positive encoding coverage for `sspopchk`, `sspush`, `ssrdp`, and `ssamoswap.{w,d}` variants. The comments encode an important dependency split: MOP-based instructions require `Zimop`, while `ssamoswap` still requires `Zicfiss` and `+a`; RV64 `.d` forms are gated by `.ifdef RV64`; integration role is feature-policy coverage, and the main risk is regressions in that non-obvious extension split.

## `sources/llvm-project/llvm/test/MC/Sparc/Directives/data.s`
Purpose: directive parser/pretty-printer coverage for SPARC data directives. It shows `.proc` and `.register` are accepted but ignored, checks `.byte/.half/.uahalf/.word/.uaword`, and proves `.nword` maps to `.word` on SPARC32 and `.xword` on SPARC64; integration role is assembler directive compatibility, especially with GNU as behavior.

## `sources/llvm-project/llvm/test/MC/Sparc/Misc/elf-feature.s`
Purpose: ELF header flag emission based on feature bits. `-mattr=+vis` must set `EF_SPARC_SUN_US1`, `+vis2` must set `EF_SPARC_SUN_US3`, and plain `sparcv9` leaves flags at zero; integration role is object-writer metadata correctness rather than instruction encoding.

## `sources/llvm-project/llvm/test/MC/Sparc/Misc/elf-machine-type.s`
Purpose: verify ELF machine type selection from triple and feature options. Visible rules are `sparc -> EM_SPARC`, `sparc +v8plus -> EM_SPARC32PLUS`, and `sparcv9 -> EM_SPARCV9`; integration role is backend object-format identity.

## `sources/llvm-project/llvm/test/MC/Sparc/Misc/little-endian.s`
Purpose: ensure SPARC little-endian targets emit reversed instruction byte order and apply fixups to the correct byte lanes. It uses `call %g1` and `ba .BB0` under `sparcel-linux-gnu`; study note: this is a backend byte-order test, not an ISA semantic test.

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/expr.s`
Purpose: expression folding and relocation formation for SPARC operands. It covers constant folding (`0x400|9`, shifts), symbol arithmetic (`symEnd-symStart`), relocation-bearing specifiers (`%hi(sym+10)`), addend-carrying calls/adds, OSA2011 `cwbe/cxbe` with `R_SPARC_5`, and `.` behaving like a temp symbol; risk is mixed absolute/reloc expression handling.

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/reloc-directive.s`
Purpose: `.reloc` directive parsing, printing, and object emission. Important symbols/configuration are section-relative offsets like `.+8`, relocation kinds in native and BFD spellings, and symbol/addend operands (`.data+2`, `foo+3`, absolute `8/9`); integration role is manual relocation emission support; risk is ordering sensitivity in relocation tables.

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation-specifier-pic.s`
Purpose: compare PIC and non-PIC relocation kinds produced by the same SPARC V9 source. Visible dependencies are `--position-independent`, GOT/PLT patterns (`_GLOBAL_OFFSET_TABLE_`, `AGlobalVar`, `.LC0`, `bar`, `value`), and relocation-family switches such as `PC22/PC10` vs `HI22/LO10`, `GOT22/GOT10`, and `WPLT30` vs `WDISP30`; integration role is relocation-mode selection.

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation-specifier.s`
Purpose: broad relocation-specifier matrix for SPARC and SPARC V9. It covers classic `%lo/%hi/%h44/%m44/%l44`, PC-relative `%pc22/%pc10`, V9 `%hix/%lox`, GOTDATA ops, folded absolute `.set` expressions, and TLS LE/IE/LD/GD relocation families; integration role is the main specifier grammar/relocation mapping test; study note: the embedded `FIXME` comments show current printer limitations, so this file also documents known gaps.

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation.s`
Purpose: baseline relocations without explicit specifiers. It exercises calls to local/other-section/undefined symbols, branch relocations of several widths, data relocations in `.word/.xword/.byte/.half`, and a final `a-.` expression case; integration role is default relocation inference coverage complementary to the specifier test.

## `sources/llvm-project/llvm/test/MC/Sparc/leon-instructions.s`
Purpose: CPU-specific opcode availability for LEON-family targets. It checks `umac` and `smac` encodings across `leon3`, `ut699`, `gr712rc`, `leon4`, and `gr740`; integration role is `-mcpu` feature tables rather than generic SPARC parsing.

## `sources/llvm-project/llvm/test/MC/Sparc/leon-pwrpsr-instruction.s`
Purpose: GR740-specific encoding test for `pwr ... %psr`. It covers immediate and register source forms and a boundary-looking immediate `32`; risk is special-register operand handling on a vendor CPU extension.

## `sources/llvm-project/llvm/test/MC/Sparc/lit.local.cfg`
Purpose: test-suite gating. The file marks the SPARC MC directory unsupported unless `"Sparc"` is present in `config.root.targets`; integration role is preventing irrelevant failures on non-SPARC builds.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-alu-instructions.s`
Purpose: large core ALU smoke test for shared SPARC V8/V9 instructions. Important symbols are arithmetic/logic ops, cc-setting and carry variants, shifts by register/immediate, multiply/divide forms, `nop`, `sethi`, `restore`, and trap-arithmetic families like `taddcc`; integration role is encoder/parser baseline coverage for common integer ISA.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-asm-errors.s`
Purpose: negative diagnostics for generic SPARC assembly. It checks `set` immediate bounds, V8 vs V9 `membar` failures, and shift-count range validation (`sll 32`, `slx 64`); integration role is architecture-sensitive error handling.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-atomic-instructions.s`
Purpose: atomic/memory-barrier coverage for `stbar`, `swap[a]`, and `ldstub[a]`. The same encodings are checked on V8 and V9, while V9 disassembly prefers named ASIs like `#ASI_SNF`; integration role is both opcode encoding and arch-dependent pretty-printing.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-cas-instructions.s`
Purpose: availability and parsing tests for `cas/casl/casx/casxl/casa/casxa`. V9 accepts them, plain V8 rejects them, and `-mattr=+hasleoncasa` exercises a narrower LEON behavior with immediate ASIs; study note: this file mixes feature gating with ASI parsing/canonicalization, so failures can come from either path.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-coproc.s`
Purpose: coprocessor register load/store encoding coverage. It spans `%c4/%c19/%c30`, `%csr`, `%cq`, single vs double transfers, and register/immediate addressing; integration role is preserving uncommon coprocessor register classes in the assembler.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-crypto.s`
Purpose: feature-gated SPARC crypto ISA coverage under `+crypto`. It includes AES round/key expansion ops, Camellia, CRC32C, DES, hash opcodes (`md5/sha*`), and Montgomery helpers (`mpmul/montmul/montsqr`); risk is breadth, since many opcodes differ only in low sub-op fields or small immediates.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-ctrl-instructions.s`
Purpose: exhaustive control-flow syntax and encoding test. It covers `call`, `jmp`, `jmpl`, integer branches and aliases, floating-point branches, coprocessor branches, annul `,a` forms, `rett`, and dot/local-label expressions; integration role is parser synonym normalization plus branch/call encoding coverage.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-directive-xword.s`
Purpose: verify `.xword` directive availability depends on target kind. It must error on 32-bit `sparc` and succeed on `sparc64` and `sparcv9`; integration role is directive legality by object model.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-fp-instructions.s`
Purpose: broad floating-point ISA coverage for SPARC V9. It checks conversions between int/single/double/quad/xword, unary ops, arithmetic, compares with and without `%fcc2`, high FP registers (`%f32+`), and FP memory operands including `%fq`; risk is aliasing between double/quad register numbering and V9-only register space.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-mem-asi-instructions.s`
Purpose: negative validation for alternate address space syntax. It covers malformed ASI tags, non-constant ASI operands, out-of-range ASI numbers, `%asi` being V9-only, and illegal addressing-mode/ASI combinations; integration role is robust parser diagnostics around a tricky SPARC-specific operand class.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-mem-instructions.s`
Purpose: large memory-op matrix for loads, stores, alternate-space variants, and `flush`. Important coverage includes width/sign variants, register vs immediate addressing, numeric ASIs with V9 named-printing, and alias spellings like `stub/stsb`, `stuh/stsh`, `iflush`; integration role is baseline memory encoding plus alias normalization.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-misc-instructions.s`
Purpose: tiny alias/canonicalization check for `unimp` and `illtrap`. It proves both spellings and omitted immediates normalize to `unimp 0`; integration role is preserving legacy mnemonic compatibility.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-natural-instructions.s`
Purpose: Solaris “natural” instruction aliases that change meaning with target width. `.nword`, `ldn/stn/ldna/stna/casn`, `slln/srln/sran`, `clrn`, and `%ncc` all select 32-bit or 64-bit forms depending on target; integration role is width-polymorphic mnemonic expansion, with obvious regression risk because the same source intentionally assembles differently on SPARC32 vs SPARC64.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-nop-data.s`
Purpose: alignment fill policy in object emission. After `.align 16`, the section dump must contain repeated SPARC NOP words instead of zero padding; integration role is code-section layout correctness.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-osa2011.s`
Purpose: feature-gated OSA2011 instruction coverage. It spans word/xword conditional branches (`cwb*`, `cxb*`) in reg/reg and reg/imm forms, floating multiply-add extensions (`fpmaddx`, `fpmaddxhi`), and `pause`; risk is large condition-code surface area with closely related encodings.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-special-registers.s`
Purpose: read/write encoding coverage for SPARC special registers. It validates `%y`, `%psr/%wim/%tbr`, `%fsr/%fq`, and the V8/V9-overloaded `%asr2`..`%asr6` names vs `%ccr/%asi/%tick/%pc/%fprs`; study note: the comments explicitly document a known gap where V8 still accepts V9 alternate names.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-synthetic-instructions.s`
Purpose: pseudo-instruction lowering for common SPARC synthetics. It covers `cmp/tst/ret/retl/save/restore/set/not/neg/inc/dec/bit-test/set/clear/toggle/clr/mov/wr`, and the tail section highlights V8 vs V9 differences in `set` expansion around sign/boundary cases; integration role is assembler macro expansion rather than raw opcode decode.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-traps.s`
Purpose: non-V9 trap mnemonic coverage without explicit condition-register operands. It enumerates `ta/tn/tne(te)/tg/tle/.../tvs` plus aliases like `tnz` and `tz` across register, immediate, reg+reg, and reg+imm forms; integration role is condition-code parser/encoder stability.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-ua2005.s`
Purpose: feature gating for UA2005 instructions `allclean`, `invalw`, `otherw`, and `normalw`. Integration role is small but direct: confirm the extension flips these opcodes from diagnostic to valid encoding.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-ua2007.s`
Purpose: UA2007 fused multiply-add/subtract coverage. It checks `fmadd*`, `fmsub*`, and negated variants in single/double forms under `+ua2007`; integration role is extension availability and opcode differentiation.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-v9-traps.s`
Purpose: V9 trap encoding with explicit `%icc` and `%xcc`, plus `sir`. It mirrors the trap condition matrix from the V8-style file but adds condition-register selection into the encoding; integration role is V9 control-register-sensitive trap parsing.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-vis.s`
Purpose: very broad VIS1 extension coverage under `+vis`. It includes packed arithmetic, pack/unpack/expand, multiply helpers, alignment ops, FP logical ops, compares, `edge*`, `pdist`, `array*`, and `shutdown`; risk is the sheer opcode surface, where many instructions differ only by small sub-op fields.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-vis2.s`
Purpose: VIS2 incremental coverage. It adds `bmask`, `bshuffle`, `siam 0..7`, and `edge*n`/`edge*ln` forms, with explicit disabled-feature line diagnostics; integration role is extension-step regression protection over VIS1.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-vis3.s`
Purpose: VIS3 incremental coverage for integer, FP, conversion, and alias opcodes. It checks `addxc/addxccc`, `cmask*`, half add/sub, logical compare ops, negated arithmetic, FP lane shifts, `lzcnt`/`lzd`, move-int/FP transfer helpers, `pdistn`, and multiply-high ops; risk is that multiple semantic families are grouped under one feature gate.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc64-alu-instructions.s`
Purpose: verify 64-bit V9 integer ops are available both on a 32-bit triple with `-mcpu=v9` and on a native 64-bit triple. Covered symbols are `sllx/srlx/srax/mulx/sdivx/udivx`; integration role is CPU-vs-triple feature exposure policy.

## `sources/llvm-project/llvm/test/MC/Sparc/sparc64-branch-offset.s`
Purpose: object/disassembly test for SPARC64/V9 branch offset bit packing. It specifically stresses forward/backward encodings for `brz/brlez/brlz/brnz/brgz/brgez` and OSA2011 `cwb*`/`cxb*` reg/reg and reg/imm branches, with comments calling out the risk that offset bits might trample condition/immediate fields; integration role is low-level encoder correctness for nonstandard branch layouts.
