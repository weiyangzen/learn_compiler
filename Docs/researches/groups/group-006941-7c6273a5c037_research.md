## `sources/llvm-project/llvm/test/MC/RISCV/rvzdinx-aliases-valid.s`
Purpose: checks `+zdinx` assembler/disassembler alias handling for double-precision-in-integer-register form. Important config/symbols: `-M no-aliases` vs default printing, `fmv/fabs/fneg`, `fgt/fge` canonicalizing to `flt/fle`, and omitted rounding-mode aliases defaulting to `dyn` for fused/basic FP ops. Dependencies/integration: exercises `llvm-mc`, `llvm-objdump`, and RISC-V alias tables on both RV32/RV64; risk/study note: only valid alias paths are covered here, not rejection cases.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzdinx-valid.s`
Purpose: verifies raw encodings and round-trip disassembly for `+zdinx` instructions. Important config/symbols: fused ops, arithmetic, `fsqrt`, sign-injection/min-max, conversions, compares/classify, integer conversions, and all rounding modes (`rne/rtz/rdn/rup/rmm/dyn`). Dependencies/integration: validates assembler encoding and objdump decode consistency across RV32/RV64; risk/study note: strong opcode coverage, but no negative diagnostics or relocation forms.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-aliases-valid.s`
Purpose: checks that `flh`/`fsh` aliases print identically under `+zfbfmin`. Important config: both alias and no-alias modes, RV32/RV64, and object/disassembly round-trips with `--no-print-imm-hex`. Integration role: minimal alias smoke test for BF16 memory ops; risk/study note: very narrow coverage, only zero-offset forms.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-invalid.s`
Purpose: negative parser/feature-gating coverage for `+zfbfmin,+d`. Important symbols/config: simm12 range checks for `flh/fsh`, malformed memory operands, invalid FP/GPR class usage for `fmv.x.h` and `fmv.h.x`, and explicit rejection of `zfhmin` conversion instructions (`fcvt.*.h`). Dependencies/integration: tests MC diagnostics and extension gating text; risk/study note: good operand validation, but no positive BF16 arithmetic here.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-valid.s`
Purpose: validates legal `+zfbfmin` encodings and disassembly. Important symbols/config: `flh/fsh` boundary immediates, `%lo(2048)` relocation-form operands, `fmv.x.h`, `fmv.h.x`, and BF16 conversion ops `fcvt.s.bf16` / `fcvt.bf16.s` with optional rounding. Dependencies/integration: ties parser, encoder, relocation printing, and objdump decode together; risk/study note: memory and conversion coverage is solid, but extension interaction is only partially shown via `+f` in object runs.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfh-aliases-valid.s`
Purpose: verifies alias lowering/printing for full `+zfh` half-precision instructions. Important symbols/config: pseudo aliases `fmv/fabs/fneg`, compare aliases `fgt/fge`, `flh/fsh`, and omitted-rounding aliases for arithmetic, sqrt, and `fcvt` both to and from integer. Dependencies/integration: covers assembler/disassembler alias tables on RV32/RV64 and objdump round-trips; risk/study note: broad alias coverage, but no invalid inputs.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfh-pseudos.s`
Purpose: tests pseudo-instruction expansion of symbol-based `flh`/`fsh` forms under `+zfhmin` and `+zfbfmin`. Important symbols/config: `flh fa2, a_symbol, a2` and `fsh fa2, a_symbol, a3` must expand to `auipc` plus `%pcrel_lo` access sequences with generated local labels. Dependencies/integration: exercises assembler pseudo expansion and PC-relative relocation syntax; risk/study note: focused on expansion form only, not final relocation objects.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfh-valid.s`
Purpose: full encoding/disassembly regression for `+zfh`. Important symbols/config: half loads/stores with boundary immediates and `%lo` forms, fused/basic half arithmetic, sign/min/max, comparisons/classify, integer<->half moves/conversions, and rounding-mode variants. Dependencies/integration: core MC encoding coverage for Zfh across RV32/RV64; risk/study note: this is the main positive conformance test for half-precision scalar ops.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-aliases-valid.s`
Purpose: alias smoke test for minimal half-precision extension `+zfhmin`. Important config: only `flh`/`fsh` aliases are present, checked under alias/no-alias modes and object round-trip. Integration role: distinguishes minimal extension behavior from full `zfh`; risk/study note: intentionally narrow.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-invalid.s`
Purpose: negative coverage for `+zfhmin`. Important symbols/config: simm12 range errors, malformed memory syntax, bad register classes for `fmv.x.h`/`fmv.h.x`, and explicit rejection of full `Zfh` instruction `fmadd.h`. Dependencies/integration: tests parser diagnostics and extension gating wording; risk/study note: useful for separating `zfhmin` from `zfh`.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-valid.s`
Purpose: validates legal `+zfhmin,+d` encodings. Important symbols/config: `flh/fsh`, `%lo` reloc-like immediates, moves between half and integer regs, and conversion set `fcvt.s.h`, `fcvt.h.s`, `fcvt.d.h`, `fcvt.h.d` with optional rounding where allowed. Dependencies/integration: confirms minimal half extension plus `D` interaction on RV32/RV64; risk/study note: arithmetic beyond conversions is intentionally absent.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfinx-aliases-valid.s`
Purpose: checks alias behavior for `+zfinx`, where FP scalar ops use integer registers. Important symbols/config: `fmv/fabs/fneg`, compare aliases, CSR aliases (`frcsr/fscsr`, obsolete `frsr/fssr`, `frrm/fsrm/fsrmi`, `frflags/fsflags/fsflagsi`), and omitted-rounding aliases for FP ops. Dependencies/integration: spans instruction aliases plus CSR-name printing in assembler/disassembler; risk/study note: this file is important because it couples ISA extension enablement with otherwise base-ISA CSR aliases.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfinx-valid.s`
Purpose: positive encoding/disassembly coverage for `+zfinx`. Important symbols/config: fused/basic single-precision arithmetic, `fsqrt`, sign/min/max, integer conversions, compares/classify, and explicit rounding-mode encodings. Dependencies/integration: validates Zfinx integer-register operand mapping and decode on RV32/RV64; risk/study note: no memory ops here because Zfinx removes FP register-file dependence rather than adding loads/stores.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzhinx-aliases-valid.s`
Purpose: alias coverage for `+zhinx` half-precision operations in integer registers. Important symbols/config: `fmv/fabs/fneg`, `fgt/fge` canonicalization, and omitted-rounding aliases for fused/basic arithmetic, sqrt, and integer conversions. Dependencies/integration: mirrors `zfh` alias behavior but routed through integer-register operand classes; risk/study note: no load/store aliases because HINX variants avoid FP register memory ops.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzhinx-valid.s`
Purpose: encoding/disassembly regression for `+zhinx`. Important symbols/config: fused/basic half arithmetic, `fsqrt`, sign/min/max, compares/classify, integer<->half conversions, and rounding-mode variants, all using GPR operands. Dependencies/integration: confirms MC support for HINX encoding/printer paths on RV32/RV64; risk/study note: complementary to `rvzfh-valid.s`, but without FP register-file or half memory instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzhinxmin-valid.s`
Purpose: minimal positive coverage for `+zhinxmin`. Important symbols/config: only `fcvt.s.h` and `fcvt.h.s`, including default/dynamic and explicit `rup` rounding behavior. Dependencies/integration: checks the reduced HINX-minimal conversion subset; risk/study note: tiny scope, but it isolates the extension boundary cleanly.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbom-invalid.s`
Purpose: negative tests for cache-block management extension `+zicbom`. Important symbols/config: missing operands, bad operand formatting, enforced zero-only offsets for `cbo.clean/flush/inval`, and rejection of `cbo.zero` without `Zicboz`. Dependencies/integration: stresses MC operand parser and feature gating; risk/study note: good shape validation, no relocation behavior.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbom-valid.s`
Purpose: positive encoding/disassembly checks for `cbo.clean`, `cbo.flush`, and `cbo.inval`. Important symbols/config: both bare `(reg)` and explicit `0(reg)` forms must encode identically. Dependencies/integration: verifies canonical printer behavior for cache-block management ops on RV32/RV64; risk/study note: intentionally excludes nonzero offsets because ISA forbids them.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbop-invalid.s`
Purpose: negative coverage for prefetch hint syntax and extension gating. Important symbols/config: malformed operands, out-of-range or non-32-byte-multiple offsets, symbol rejection, and explicit rejection of `cbo.*` instructions from sibling zicbo extensions. Dependencies/integration: validates special immediate semantics for prefetch hints; risk/study note: makes clear these hints are not generic load/store immediates.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbop-valid.s`
Purpose: positive tests for `prefetch.i/r/w` and their relationship to `ori`. Important symbols/config: offsets at `-2048` and `2016`, note that prefetch hints are always available even without `+zicbop`, and objdump should decode certain `ori x0, rs1, imm` patterns back as `prefetch.*`. Dependencies/integration: covers assembler acceptance, alias-like disassembly, and coexistence with ordinary `ori`; risk/study note: disassembly policy is subtle and called out by the inline FIXME.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicboz-invalid.s`
Purpose: negative tests for `+zicboz`. Important symbols/config: requires exactly one memory operand with zero offset for `cbo.zero`, and rejects `cbo.clean/flush/inval` without `Zicbom`. Dependencies/integration: parser and feature-gating regression; risk/study note: mirrors zicbom negative structure.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicboz-valid.s`
Purpose: positive encoding/disassembly for `cbo.zero`. Important config: `(t0)` and `0(t0)` are equivalent encodings across RV32/RV64. Integration role: minimal smoke test for the zeroing subextension; risk/study note: single-instruction scope.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicond-invalid.s`
Purpose: negative tests for `+zicond` conditional-zero instructions. Important symbols/config: rejects operand modifiers on registers, invalid register names, immediates where registers are required, and too many/few operands for `czero.eqz/nez`. Dependencies/integration: tight parser validation for a small new instruction family; risk/study note: no feature-gating cases since `-mattr=+zicond` is present.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicond-valid.s`
Purpose: positive encoding/disassembly for `czero.eqz` and `czero.nez`. Important symbols/config: simple 3-register forms only, checked on RV32/RV64. Dependencies/integration: smoke tests the encoder/decoder for Zicond; risk/study note: minimal but sufficient because the instruction family is tiny.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntl-invalid.s`
Purpose: negative syntax tests for non-temporal locality hints `ntl.*`. Important config: no operands are allowed, and the file also verifies this even without `+zihintntl` because the hints are always available per psABI guidance. Dependencies/integration: mostly parser-shape validation rather than feature gating; risk/study note: behavior intentionally diverges from normal extension-controlled instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntl-valid.s`
Purpose: validates how `ntl.*` assemble/disassemble. Important symbols/config: `ntl.p1/pall/s1/all` encode as specific `add zero, zero, <reg>` HINT forms, and are accepted with or without `+zihintntl`. Dependencies/integration: checks alias-free printer output and psABI-driven always-available acceptance; risk/study note: this relies on non-obvious alias semantics, so it is a policy regression test more than an ISA one.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntlc-invalid.s`
Purpose: negative syntax tests for compressed `c.ntl.*` forms. Important config: no operands allowed; these tests assume `+zihintntl,+c` during parsing. Dependencies/integration: parser-shape coverage for compressed hint mnemonics; risk/study note: extension availability is not the focus here.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntlc-valid.s`
Purpose: positive coverage for both regular and compressed `ntl` hints. Important symbols/config: `c.ntl.*` requires `C`, remains available without explicit `+zihintntl`, and has separate `CHECK-NO-C` diagnostics proving compressed forms fail without `C`. Dependencies/integration: mixes encoding, disassembly, psABI policy, and extension gating in one file; risk/study note: high-value regression for alias/feature interactions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintpause-aliases-valid.s`
Purpose: alias test for `pause`. Important symbols/config: `pause` must print as `fence w, 0` with `-M no-aliases`, and as `pause` otherwise; acceptance also works without `+zihintpause` per psABI note. Dependencies/integration: checks both assembler and objdump alias tables; risk/study note: primarily a policy/pretty-print regression.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintpause-valid.s`
Purpose: positive encoding/disassembly for relevant `fence` HINT encodings. Important symbols/config: verifies `fence w,0`, `fence 0,w`, and `fence 0,0` encodings under `+zihintpause`. Dependencies/integration: base fence encoding coverage that underlies the `pause` alias; risk/study note: useful alongside the alias file to separate raw opcode checks from mnemonic policy.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzimop-valid.s`
Purpose: positive tests for `+zimop` MOP instructions. Important symbols/config: covers `mop.r.0`, `mop.r.31`, `mop.rr.0`, and `mop.rr.7` encodings/disassembly. Dependencies/integration: minimal MC coverage for the instruction family on RV32/RV64; risk/study note: only a few boundary opcodes are sampled.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzknh-valid.s`
Purpose: encoding/disassembly smoke tests for `+zknh` SHA-256 helper instructions. Important symbols/config: `sha256sig0/1` and `sha256sum0/1`. Dependencies/integration: validates crypto extension mnemonic recognition and opcode mapping; risk/study note: limited to four instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzksed-valid.s`
Purpose: positive coverage for `+zksed` SM4 instructions. Important symbols/config: `sm4ed` and `sm4ks` with immediate lane index `3`; objdump uses `--no-print-imm-hex`. Dependencies/integration: small regression for scalar crypto op encoding; risk/study note: immediate-range negatives are not tested here.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzksh-valid.s`
Purpose: positive coverage for `+zksh` SM3 permutation helpers. Important symbols/config: `sm3p0` and `sm3p1`. Dependencies/integration: smoke tests crypto extension decode/encode on RV32/RV64; risk/study note: narrow family coverage.

## `sources/llvm-project/llvm/test/MC/RISCV/scoped-relaxation.s`
Purpose: verifies that `.option relax` is sticky at file scope once used. Important symbols/config: `.dword function - .`, `.option push/pop`, `.option relax`, `.option norelax`, and expected `R_RISCV_ADD64`/`R_RISCV_SUB64` reloc pairs. Dependencies/integration: exercises assembler option state and relocation emission via `llvm-readobj`; risk/study note: subtle policy test around option scoping rather than instruction encoding.

## `sources/llvm-project/llvm/test/MC/RISCV/smctr-ssctr-valid.s`
Purpose: checks `sctrclr` for either `+smctr` or `+ssctr`. Important config: positive runs for both extensions on RV32/RV64 and negative runs without either extension. Dependencies/integration: validates feature aliasing where one mnemonic is shared by machine- and supervisor-level variants; risk/study note: single-instruction extension gate test.

## `sources/llvm-project/llvm/test/MC/RISCV/smrnmi-invalid.s`
Purpose: negative operand test for `mnret`. Important config: `mnret 0x10` must fail under `+smrnmi`, proving no operands are accepted. Dependencies/integration: parser-shape regression for a privileged return instruction; risk/study note: minimal but precise.

## `sources/llvm-project/llvm/test/MC/RISCV/smrnmi-valid.s`
Purpose: positive encoding/disassembly test for `mnret` under `+smrnmi`. Important symbols/config: uses `-M no-aliases` and object round-trip on RV32/RV64. Dependencies/integration: baseline MC support test for the Smrnmi extension; risk/study note: one-instruction scope.

## `sources/llvm-project/llvm/test/MC/RISCV/supervisor-csr-names.s`
Purpose: validates supervisor CSR symbolic names against numeric encodings. Important symbols/config: broad set including `sstatus`, `sie`, `stvec`, `stimecmp`, `senvcfg`, `sscratch`, `satp`, `scontext`, `sstateen*`, AIA CSRs (`siselect`, `sireg*`, `stopei`, `stopi`), and control-transfer CSRs (`sctrctl/status/depth`), with alias disassembly to `csrr`. Dependencies/integration: tests CSR name table, numeric fallback, and alias printer on RV32/RV64; risk/study note: large mapping surface, valuable when CSR inventories change.

## `sources/llvm-project/llvm/test/MC/RISCV/symbolize-operands.s`
Purpose: verifies objdump `--symbolize-operands` output for branches, jumps, calls, and local labels. Important symbols/config: `.LBB*` labels, `blez`, `j`, `beqz/bnez`, `jal`, `call`, and numeric branch targets that should render as `<L*>` or `<.text+...>`. Dependencies/integration: couples assembler label layout with disassembler symbolization formatting; risk/study note: formatting-sensitive test.

## `sources/llvm-project/llvm/test/MC/RISCV/tail-call-invalid.s`
Purpose: negative coverage for `tail` pseudo syntax. Important symbols/config: operand must be a bare symbol name; `%pcrel_*`, `%hi/%lo`, numeric operands, and `@` suffixes other than deprecated/ignored `@plt` are rejected. Dependencies/integration: tests pseudo parser restrictions and diagnostic wording; risk/study note: guards against accepting reloc-expression forms that should be internal to expansion.

## `sources/llvm-project/llvm/test/MC/RISCV/tail-call.s`
Purpose: checks `tail` pseudo expansion and relocations. Important symbols/config: `tail foo/bar/zero/f1/ra/foo@plt`, expected `R_RISCV_CALL_PLT`, and register choice change from `t1` to `t2` when `+experimental-zicfilp` is enabled. Dependencies/integration: covers pseudo expansion, relocation emission, symbol/register-name ambiguity, and extension-specific scratch-register policy; risk/study note: strong integration test.

## `sources/llvm-project/llvm/test/MC/RISCV/target-abi-invalid.s`
Purpose: negative coverage for `-target-abi` validation. Important symbols/config: rejects unknown ABIs, 32-bit ABIs on RV64, 64-bit ABIs on RV32, hard-float ABIs without required `F/D`, RV32E/RV64E ABI restrictions, and fatal `ILP32E` with `D` extension cases. Dependencies/integration: exercises front-end target configuration logic rather than instruction parsing; risk/study note: diagnostic text and fatal-error behavior are part of the contract.

## `sources/llvm-project/llvm/test/MC/RISCV/target-abi-valid.s`
Purpose: validates ELF header flags produced from legal `-target-abi` selections. Important symbols/config: `CHECK-NONE`, `EF_RISCV_FLOAT_ABI_SINGLE`, `EF_RISCV_FLOAT_ABI_DOUBLE`, and `EF_RISCV_RVE` across RV32/RV64 with `+f/+d` and `ilp32e/lp64e`. Dependencies/integration: ties MC target configuration to ELF flag emission via `llvm-readobj`; risk/study note: complements the invalid ABI file by checking observable object metadata.

## `sources/llvm-project/llvm/test/MC/RISCV/tlsdesc.s`
Purpose: verifies TLS descriptor relocation syntax and diagnostics. Important symbols/config: `%tlsdesc_hi`, `%tlsdesc_load_lo`, `%tlsdesc_add_lo`, `%tlsdesc_call`, RV32 `lw` vs RV64 `ld`, optional `R_RISCV_RELAX`, and explicit invalid-usage checks under `ERR`. Dependencies/integration: high-value relocation test spanning assembler syntax, operand-class validation, and object disassembly; risk/study note: one of the more ABI-sensitive MC tests in this set.

## `sources/llvm-project/llvm/test/MC/RISCV/user-csr-names.s`
Purpose: validates user-level CSR symbolic names and aliases. Important symbols/config: `cycle/time/instret`, `ssp`, and `hpmcounter3` through `hpmcounter31`, with numeric CSR equivalents and alias disassembly like `rdcycle/rdtime/rdinstret`. Dependencies/integration: exercises CSR name table and alias printer across RV32/RV64; risk/study note: large repetitive mapping, good at catching table drift.

## `sources/llvm-project/llvm/test/MC/RISCV/vendor-symbol.s`
Purpose: ensures vendor relocation marker symbols do not collide with user-defined assembly symbols of the same names. Important symbols/config: `.option exact`, Qualcomm `qc.e.bgeui`, Andes `nds.bbc/bbs`, relocations `R_RISCV_VENDOR`, `R_RISCV_QC_E_BRANCH`, `R_RISCV_NDS_BRANCH_10`, and symbol-table expectations showing local ABS vendor identifiers plus separate global code labels. Dependencies/integration: tests assembler symbol handling and vendor relocation plumbing; risk/study note: subtle namespace/sema regression test.

## `sources/llvm-project/llvm/test/MC/RISCV/xaifet-amo-valid.s`
Purpose: exhaustive positive-and-gated coverage for `+xaifet` AMO, load/store, and CSR space on RV64 only. Important symbols/config: many `aif.amo*` scalar and SIMD memory ops, acceptance of both `(reg)` and `0(reg)` forms, large CSR name surface like `aif.matp` and `aif.tensor_*`, and explicit failure when extension is absent or on RV32. Dependencies/integration: broad MC parser/encoder/disassembler coverage for a vendor extension plus CSR-name gating; risk/study note: huge surface area, but mostly spot checks rather than combinatorial validation.

## `sources/llvm-project/llvm/test/MC/RISCV/xaifet-simd-valid.s`
Purpose: broad positive-and-gated coverage for `+xaifet` SIMD/scalar/vector-like arithmetic and masking ops on RV64. Important symbols/config: many `aif.*` FP/INT ops, conversions, memory forms, rounding modes, mask ops (`aif.maskand`, `aif.mov.m.x`), and failure when `XAIFET` is missing or on RV32. Dependencies/integration: stresses vendor instruction table completeness and disassembler mnemonics; risk/study note: coverage is breadth-first, so semantic corner cases are outside scope.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-fixups-diagnostics.s`
Purpose: diagnostic test for Andes branch fixups. Important symbols/config: `nds.bbc` to an out-of-range label and an unaligned label should trigger “fixup value out of range” and “must be 2-byte aligned”. Dependencies/integration: tests late fixup resolution rather than parse-time immediate checks; risk/study note: valuable distinction from immediate-range parsing tests.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-invalid.s`
Purpose: negative operand-range coverage for `+xandesperf` on RV32-style widths. Important symbols/config: bit-index immediates, 7-bit compare immediates, branch displacements, `bfos/bfoz` fields, GP-relative signed offsets with width/alignment constraints for byte/half/word variants. Dependencies/integration: parser and immediate-check coverage for Andes custom instruction formats; risk/study note: many operand classes are enumerated explicitly.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-relocation.s`
Purpose: verifies relocation emission for Andes vendor branch instructions referencing symbols. Important symbols/config: `nds.bbc/bbs/beqc/bnec foo`, with paired `R_RISCV_VENDOR ANDES` and `R_RISCV_NDS_BRANCH_10 foo`. Dependencies/integration: checks both displayed symbolic assembly and object relocation plumbing; risk/study note: good complement to the raw encoding tests.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-rv64-invalid.s`
Purpose: RV64-specific negative coverage for `+xandesperf`. Important symbols/config: widened bit-index limits, `lwugp` aligned-range checks, and 8-byte aligned `ldgp/sdgp` offset constraints. Dependencies/integration: ensures operand validators are XLEN-sensitive; risk/study note: important because RV32 and RV64 immediate classes differ.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-rv64-valid.s`
Purpose: RV64-only positive tests for Andes extension instructions not present in RV32 coverage. Important symbols/config: `nds.lea.*.ze`, `nds.lwugp`, `nds.ldgp`, and `nds.sdgp`. Dependencies/integration: supplements shared valid coverage with RV64-only encodings; risk/study note: focused extension delta file.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-valid.s`
Purpose: main positive encoding/disassembly coverage for `+xandesperf` on RV32 and RV64. Important symbols/config: branch/custom compare ops, `bfo*`, `lea.*`, GP-relative add/load/store families, and bit-find/mismatch ops like `nds.ffb`, `ffzmism`, `ffmism`, `flmism`. Dependencies/integration: baseline assembler/disassembler regression for Andes performance ISA; risk/study note: object checks distinguish RV32 vs RV64 branch target printing.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvbfhcvt-valid.s`
Purpose: positive-and-gated coverage for Andes vector BF16 conversion extension. Important symbols/config: `nds.vfwcvt.s.bf16` and `nds.vfncvt.bf16.s`, with failure when `+xandesvbfhcvt` is absent. Dependencies/integration: tests vendor vector mnemonic registration on RV32/RV64; risk/study note: minimal instruction surface.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvdot-valid.s`
Purpose: positive-and-gated coverage for Andes vector dot-product extension. Important symbols/config: `nds.vd4dots/vd4dotu/vd4dotsu.vv`, each with and without `v0.t` masking. Dependencies/integration: validates vector masked/unmasked encodings and extension gating on both XLENs; risk/study note: focused on one instruction family.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvpackfph-valid.s`
Purpose: positive-and-gated coverage for Andes packed FP16 vector extension. Important symbols/config: `nds.vfpmadt.vf` and `nds.vfpmadb.vf`, masked and unmasked. Dependencies/integration: vector instruction-table smoke tests on RV32/RV64; risk/study note: small surface, mostly opcode registration.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvsinth-valid.s`
Purpose: positive-and-gated coverage for Andes small-int handling vector extension. Important symbols/config: `nds.vfwcvt.f.n/nu/b/bu.v` with optional `v0.t`, plus `nds.vle4.v`. Dependencies/integration: checks vector conversion/load mnemonics and mask bit handling; risk/study note: despite filename, it includes both conversion and load forms.

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvsintload-valid.s`
Purpose: positive-and-gated coverage for Andes vector INT4 load extension. Important symbols/config: `nds.vln8.v` and `nds.vlnu8.v`, masked and unmasked. Dependencies/integration: tests vector load opcode registration on RV32/RV64; risk/study note: tiny, purpose-built file.

## `sources/llvm-project/llvm/test/MC/RISCV/xmips-invalid.s`
Purpose: negative tests for several MIPS-on-RISC-V vendor extensions. Important symbols/config: bad operands for `mips.pause/ehb/ihb`, `mips.pref` offset range and arity, `mips.ccmov` arity/type, load/store pair shape errors, and extension-specific gating for `Xmipscbop`, `Xmipscmov`, and `Xmipslsp`. Dependencies/integration: parser and feature gating across multiple vendor subextensions; risk/study note: covers mixed extension bundles well.

## `sources/llvm-project/llvm/test/MC/RISCV/xmips-valid.s`
Purpose: positive encoding/disassembly coverage for enabled MIPS vendor extensions on RV64. Important symbols/config: `mips.pause/ehb/ihb`, `mips.pref`, `mips.ccmov`, and pair load/store instructions `swp/sdp/ldp/lwp`. Dependencies/integration: checks mnemonic registration, operand syntax, and disassembler formatting under a combined `-mattr` set; risk/study note: no RV32 variant here.

## `sources/llvm-project/llvm/test/MC/RISCV/xqccmt-invalid.s`
Purpose: negative immediate-range tests for Qualcomm compressed table-jump extension. Important symbols/config: `qc.cm.jt` must be `[0,31]`; `qc.cm.jalt` must be `[32,255]`. Dependencies/integration: very focused parser validation for compressed immediate domains; risk/study note: no feature-gating check in this file.

## `sources/llvm-project/llvm/test/MC/RISCV/xqccmt-user-csr-name.s`
Purpose: verifies symbolic CSR name `jvt` under `+experimental-xqccmt`. Important symbols/config: named CSR and numeric `0x017`, with disassembly aliasing back to `csrr`. Dependencies/integration: ensures extension-specific CSR table entries exist on RV32/RV64; risk/study note: single-CSR mapping test.

## `sources/llvm-project/llvm/test/MC/RISCV/xqccmt-valid.s`
Purpose: positive and no-extension-gated coverage for Qualcomm 16-bit table jumps. Important symbols/config: `qc.cm.jt` at bounds `0/1/31`, `qc.cm.jalt` at bounds `32/255`, and `CHECK-NO-EXT` diagnostics when the extension is absent. Dependencies/integration: exercises compressed encoding/printer behavior with explicit `--mattr=-c,+experimental-xqccmt` disassembly settings; risk/study note: strong boundary-value coverage.

## `sources/llvm-project/llvm/test/MC/RISCV/xqci-fixups.s`
Purpose: verifies Qualcomm fixups resolve in-assembler when possible. Important symbols/config: `qc.e.beqi`, `qc.e.j`, `qc.e.li`, `qc.li`, absolute symbol `abs_sym = 8`, and expectation that no `R_RISCV` relocations remain. Dependencies/integration: tests fixup application, constant folding, and large-distance branch/jump resolution; risk/study note: relocation absence is the key observable.

## `sources/llvm-project/llvm/test/MC/RISCV/xqcia-invalid.s`
Purpose: extensive negative operand and feature-gating coverage for Qualcomm uC arithmetic extension. Important symbols/config: rejects `x0` for required nonzero GPR operands, bad arity, out-of-range immediates for `qc.wrapi`, and absent-extension diagnostics across `qc.shlsat`, `shlusat`, `addsat`, `addusat`, `subsat`, `subusat`, `wrap`, `norm*`. Dependencies/integration: strong parser contract test for custom operand classes; risk/study note: distinguishes extension-disabled diagnostics from operand-class diagnostics.

## `sources/llvm-project/llvm/test/MC/RISCV/xqcia-valid.s`
Purpose: positive encoding/disassembly coverage for Qualcomm uC arithmetic instructions. Important symbols/config: `qc.shlsat`, `shlusat`, `addsat`, `addusat`, `subsat`, `subusat`, `wrap`, `wrapi`, `norm`, `normu`, `normeu`. Dependencies/integration: baseline MC support test for the extension in both alias and no-alias modes; risk/study note: good opcode sampling, no explicit boundary immediates besides `wrapi 2047`.

## `sources/llvm-project/llvm/test/MC/RISCV/xqciac-invalid.s`
Purpose: negative coverage for Qualcomm address-calculation extension. Important symbols/config: operand-class errors excluding `x0`, arity failures, immediate range checks for compressed `qc.c.muliadd`, large immediate rejection for `qc.muliadd`, and `qc.shladd` shift-range checks, plus extension-gating diagnostics. Dependencies/integration: tests custom immediate/operand rules and dependency on `+xqciac`; risk/study note: `+zba` interaction is only in the valid file.

## `sources/llvm-project/llvm/test/MC/RISCV/xqciac-valid.s`
Purpose: positive encoding/disassembly coverage for Qualcomm load-store address calculation instructions, including compression patterns. Important symbols/config: `qc.c.muliadd`, `qc.muliadd`, `qc.shladd`, and alias/compression interplay with `sh1add/sh2add/sh3add` and `+zba`. Dependencies/integration: validates both direct custom mnemonics and pattern-based compression/aliasing behavior; risk/study note: especially useful for regression on custom instruction selection into compressed forms.
