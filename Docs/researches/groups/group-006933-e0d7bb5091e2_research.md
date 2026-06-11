## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixups.s`
Purpose: exhaustive MC test for PPC64 symbol modifier parsing, fixup kind selection, emitted encodings, and ELF relocation mapping across big- and little-endian targets. Important symbols are `target`, `base`, `.TOC.@tocbase`, `__tls_get_addr`, and the `ERR`-guarded invalid expressions; it covers branch fixups, 16-bit/DS-form address pieces, TOC/GOT/TLS/DTPREL/TPREL families, and data relocations in `.data`. Dependencies/integration: `llvm-mc`, `llvm-readobj`, and FileCheck; this is effectively a spec for how the PowerPC assembler maps operand suffixes like `@ha`, `@toc@l`, `@got@tlsgd`, etc. Risks/study notes: the test is dense and brittle by design, especially around endianness-specific fixup offsets and addends; it is a good index of supported relocation spellings and where assembly-time constant folding must win over relocation emission.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-initial-cfa.s`
Purpose: verifies `.cfi_startproc` on PPC64 emits the expected minimal `.eh_frame` CIE/FDE and `.rela.eh_frame` relocation for both endian variants. Important configuration is the Linux GNU triple and the expected raw section bytes, showing no special divergence between “STATIC” and “PIC” checks here beyond naming. Integration role: guards unwinder metadata generation in the MC layer, not codegen proper. Risk/study note: because the file compares raw `.eh_frame` payload bytes, any CFI encoding change, even benign, will require synchronized updates.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry-error1.s`
Purpose: negative test for `.localentry` operand validation. Important symbols are `sym` and external `remote_sym`; it checks that the localentry value must be an absolute power of two, not an arbitrary integer or non-absolute symbol reference. Integration role: protects assembler diagnostics for ELFv2 local entry metadata. Risk/study note: tiny file, but it captures two separate semantic validators that could regress independently.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry-symbols.s`
Purpose: validates that `.localentry` metadata survives through symbol typing, weak aliases, `.symver`, `.set`, and FreeBSD-flavored symbol presentation. Important symbols are `foo`, `__impl_foo`, `func`, `weak_func`, and `err`; `.abiversion 2` is required context because localentry is ELFv2-specific. Integration role: checks symbol table `Other` bits (`0x60`) rather than relocations or code bytes. Risk/study note: this is mostly a symbol semantics test; the PR44284 tail guards against a historical crash when a `.set` target is later redefined.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry.s`
Purpose: tests basic `.localentry` behavior for local functions, branch relocation selection, ABI flag implication, and symbol assignment copying of `Other` bits. Important symbols are `callee1`, `callee2`, `caller`, `caller_other`, `copy1`, and `copy2`; `callee1` gets a localentry offset while `callee2` does not. Integration role: verifies assembler/linker contract that branches to symbols with localentry keep relocations, while plain local symbols may resolve directly within a section. Risk/study note: the `.text.other` case is useful because it forces cross-section relocation behavior, not just same-section resolution.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-operands.s`
Purpose: operand-acceptance and encoding smoke test for core PPC64 register, immediate, memory, branch, and unary-expression forms. Important coverage includes numeric vs `%rN` register spelling, signed/unsigned 16-bit immediates, DS-form address constraints for `ld`, branch immediates, and expression operators like `~` and `!` with `@l`. Integration role: front-end parser/encoder regression coverage rather than relocation-heavy behavior. Risk/study note: this file is a concise map of alias printing (`li`, `lis`) versus canonical instructions (`addi`, `addis`).

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-prefix-align-labels.s`
Purpose: checks alignment-NOP insertion for 8-byte prefixed instructions (`paddi`) relative to nearby labels. Important symbols are labels `1:`, `2:`, `3:`; the key invariant is that the inserted `nop` lands after `1:` but before the same-line `2:` label so branch targets remain stable (`1f` -> `0x3c`, `2f` -> `0x40`). Integration role: guards MC fragment/layout logic for Power10-style prefixed instructions. Risk/study note: same-line label/instruction placement is the tricky edge case.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-prefix-align.s`
Purpose: verifies that 8-byte prefixed instructions never cross 64-byte boundaries; assembler must insert a 4-byte `nop` when needed. Important symbols are `LAB1` and `LAB2`, which exercise label placement both on the prefixed instruction line and before a forced alignment point. Integration role: layout policy test for prefixed instruction fragments and branch target stability. Risk/study note: comments document exact byte offsets; any padding policy change will ripple through many checks.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-psubis.s`
Purpose: tests `psubis` as an alias for prefixed `paddis` with negated immediate or symbol expression. Important configuration is `-mattr=+isa-future-instructions,+prefix-instrs`; important symbol is `target`, whose reference becomes `-target` with `fixup_ppc_imm32`. Integration role: validates alias lowering, sign handling across 32-bit immediate split between prefix/instruction, and special pretty-print aliasing to `plis` when `RA=0`. Risk/study note: symbolic negation is the subtle part; the fixup value itself is negated rather than using a different relocation kind.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-regs.s`
Purpose: verifies CFI register-name parsing for PPC64 GPRs, FPRs, LR/CTR/VRSAVE, CR fields, and vector registers. Important symbols/configuration are purely directive-based: `.cfi_startproc`, many `.cfi_offset` directives, and FileCheck against the printed canonical register names. Integration role: assembler-level DWARF register mapping coverage. Risk/study note: the repeated `r22`/`f22`/`v22` lines look intentional in the test text and effectively ensure parsing does not assume monotonic unique registers.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-reloc-directive-pcrel.s`
Purpose: exercises `.reloc` with PC-relative optimization relocation `R_PPC64_PCREL_OPT` around `pld ...@got@pcrel` sequences, including arithmetic expressions in the first and third operands. Important symbols are `.Lpcrel*` labels, `vec`, and functions like `Minimal`, `Plus`, `AlignPLD*`; it also covers variable label assignments like `.Lpcrel101=.-8`. Integration role: this is a layout-sensitive assembler relocation test for Power10 PC-relative GOT loads plus optimization hint relocation placement. Risk/study note: prefixed-instruction alignment NOPs must not break `.reloc` target math; several functions specifically guard that.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-reloc-directive.s`
Purpose: basic `.reloc` directive round-trip and object relocation emission test for PPC64, including both ELF names and BFD aliases. Important expressions include relocations against `.data`, `foo+4`, constants, and types like `R_PPC64_ADDR32`, `R_PPC64_REL16_HI`, `BFD_RELOC_16`, etc. Integration role: validates parser/pretty-printer/object writer consistency for manual relocation directives. Risk/study note: it distinguishes symbol-plus-addend relocations from pure absolute addends, so changes in relocation printing can break it.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-relocs-01.s`
Purpose: verifies classic ELFv1 PPC64 relocation emission involving `.opd`, `.toc`, and text references. Important symbols are `access_int64`, `.L.access_int64`, `.LC1`, `number64`, and external `sin`; important sections are `.opd`, `.toc`, `.text`, and `.data`. Integration role: checks ABI-specific function descriptor and TOC relocation generation (`R_PPC64_ADDR64`, `R_PPC64_TOC`, `R_PPC64_TOC16_DS`, `R_PPC64_REL24`). Risk/study note: `.opd` is ABI-sensitive legacy behavior, so this file is a compact reference for ELFv1 function descriptors.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-01.s`
Purpose: tests local-exec and initial-exec-style TLS relocation emission for a 4-byte TLS object using many indexed load/store instructions with `@tls`. Important symbol is thread-local `t` in `.tbss`; key relocations are `R_PPC64_TPREL16_HA`, `R_PPC64_TPREL16_LO`, `R_PPC64_GOT_TPREL16_*`, and repeated `R_PPC64_TLS`. Integration role: ensures non-D-form indexed TLS memory ops still attach the generic TLS relocation. Risk/study note: broad instruction coverage makes it useful when changing operand classification for TLS forms.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-double-01.s`
Purpose: TLS relocation coverage for an 8-byte `.tbss` symbol accessed with floating-point indexed double instructions (`lfdx`, `stfdx`). Important symbol is `myDouble`; relocation expectations mirror the scalar TLS pattern but with fewer `R_PPC64_TLS` uses. Integration role: confirms floating-point indexed ops accept `@tls` the same way integer ops do. Risk/study note: narrow file, but it prevents type-specific gaps in TLS operand handling.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-float-01.s`
Purpose: same as the previous file but for 4-byte float accesses with `lfsx`/`stfsx`. Important symbol is `myFloat` in `.tbss`. Integration role: complements the integer and double TLS relocation tests to cover scalar FP width variants. Risk/study note: small but useful to catch opcode-class-specific relocation acceptance bugs.

## `sources/llvm-project/llvm/test/MC/PowerPC/pr38945.s`
Purpose: regression test for parsing and folding negated constants with relocation specifier syntax like `(NUMBER)@l`, `-(NUMBER)@l`, and `(-NUMBER)@l`. Important symbol/config is the assembler constant `NUMBER = 0x6ffffff9`; checks prove the low 16-bit extraction and unary minus precedence produce expected signed immediates. Integration role: parser/expression-folding regression only. Risk/study note: this is about expression grammar, not relocation emission.

## `sources/llvm-project/llvm/test/MC/PowerPC/relocation-specifier-err.s`
Purpose: negative test for unsupported PowerPC relocation-specifier usage. Important invalid forms are `bl foo@toc`, `addi ... foo@plt`, `paddi ... foo@toc`, `ld %r5, p_end - .(%r5)`, and `.quad foo@toc`. Integration role: keeps diagnostics strict so unsupported modifier/instruction combinations do not silently misassemble. Risk/study note: each line exercises a different operand context, so the same error text masks different validator paths.

## `sources/llvm-project/llvm/test/MC/PowerPC/st-other-crash.s`
Purpose: crash regression around symbol `st_other` handling for a COMDAT text section plus `.localentry`. Important symbol is mangled constructor `_ZN4llvm11SmallVectorIcLj0EEC2Ev`; `.section ...,"axG"...comdat` and `.localentry` should yield symbol `Other = 0x40` in `.group`. Integration role: symbol table robustness test rather than codegen. Risk/study note: the odd-looking section/symbol relationship is exactly the crash-prone corner.

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-gd-obj.s`
Purpose: verifies general-dynamic TLS relocation generation in integrated assembly for ELFv1-style PPC64 with `.opd`. Important symbols are `main`, `.L.main`, TLS object `a`, and `__tls_get_addr`; key relocations are `R_PPC64_GOT_TLSGD16_HA`, `R_PPC64_GOT_TLSGD16_LO`, `R_PPC64_TLSGD`, and `R_PPC64_REL24`. Integration role: end-to-end object relocation test for GD model call sequence. Risk/study note: combines `.opd` ABI details with TLS, so failures may come from either layer.

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-ie-obj.s`
Purpose: initial-exec TLS object relocation test. Important instructions are `addis/ld` through `a@got@tprel` plus `add ... a@tls`; key relocations are `R_PPC64_GOT_TPREL16_HA`, `R_PPC64_GOT_TPREL16_LO_DS`, and `R_PPC64_TLS`. Integration role: validates IE model sequence lowering in assembler/object writer. Risk/study note: uses `.opd` and a synthetic external variable access pattern similar to codegen output.

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-ld-obj.s`
Purpose: local-dynamic TLS object relocation test using `@got@tlsld`, `@tlsld`, and `@dtprel` modifiers. Important symbols are hidden TLS object `a` and `__tls_get_addr`; relocations cover GOT TLSLD, `R_PPC64_TLSLD`, branch call, and DTPREL high/low pieces. Integration role: validates the two-step LD sequence before per-symbol DTPREL addressing. Risk/study note: `a` is hidden/local but still exercises dynamic model syntax.

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-ld-v2-abi.s`
Purpose: exhaustive ELFv2 local-dynamic TLS modifier coverage across short, medium, large, adjusted, and non-adjusted DTPREL forms, plus data relocation `R_PPC64_DTPREL64`. Important symbols are functions `short_offset`, `medium_offset`, `medium_not_adjusted`, `large_offset`, `not_adjusted`, and TLS object `i`; `.localentry` and `.abiversion 2` establish ABI v2 code shape. Integration role: acts as the PPC64 ELFv2 DTPREL modifier matrix. Risk/study note: valuable study file for mapping each suffix (`@ha`, `@highera`, `@highesta`, etc.) to exact relocation names.

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-le-v2-abi.s`
Purpose: ELFv2 local-exec TLS counterpart to the previous file, covering all `@tprel` modifier families and both code/data relocations. Important functions are `short_offset_ds`, `short_offset`, `medium_offset`, `medium_not_adjusted`, `large_offset`, and `not_adjusted`; TLS object `i` plus data object `j` drive `R_PPC64_TPREL64` in `.data`. Integration role: matrix test for TPREL relocation selection on D-form, DS-form, 32-bit and 64-bit synthesized offsets. Risk/study note: this and the LD-v2 file together define the supported LE/LD operand vocabulary.

## `sources/llvm-project/llvm/test/MC/PowerPC/vsx.s`
Purpose: very broad encoding test for PPC64 VSX/VMX/Power9 floating-point/vector instructions, including loads/stores, arithmetic, conversions, direct moves, quad-precision, classification, and byte-reverse/permute operations. Important symbols/config are only RUN triples; the file is essentially a large instruction catalog with BE/LE byte expectations and alias coverage (`mfvrd`, `mtvrd`, etc.). Integration role: backend MC encoder/printer regression suite for VSX and later ISA additions. Risk/study note: because it is exhaustive and flat, it is best used as an instruction availability/encoding reference, not as a semantic example.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-after-relax.s`
Purpose: tests that `.balign` after linker-relaxable code still gets `R_RISCV_ALIGN`, and that subsection ordering can conservatively affect relaxability. Important symbols are `_start`, `l0`, `l2`, and optional `LATE`; options `+c,+relax` and `.option norelax` deliberately interact. Integration role: validates MC fragment bookkeeping for alignment relocations across subsections and `.org`. Risk/study note: this is about section-fragment state, not instruction semantics; the `CHECK0` case shows behavior before the late subsection is introduced.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-non-executable.s`
Purpose: verifies label differences across alignment in a non-executable alloc section produce `ADD64/SUB64` relocations when relaxation is enabled. Important symbols are `.L1`, `.L2`, and external `func`; section `.dummy` is alloc-only, not executable. Integration role: protects relocation generation for symbolic subtraction in non-text sections containing instructions. Risk/study note: the distinction between executable/non-executable section flags is the point of the test.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-norvc.s`
Purpose: checks alignment padding strategy in `.option norvc` code when prior relaxable code may shrink due to RVC. Important configuration is `-mattr=+relax` with and without `-riscv-align-rvc=0`; emitted NOP bytes and `R_RISCV_ALIGN` addends differ accordingly. Integration role: validates worst-case padding calculation independent of current local RVC enablement. Risk/study note: it encodes a policy choice: default padding assumes potential 2-byte shrink opportunities.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/bigendian-fixups.s`
Purpose: validates that on big-endian RISC-V, instruction encodings remain little-endian while data directives follow target endianness, and same-object fixups resolve without relocations. Important symbols are `.LBB0`, `.LBB1`, `.LBB2`, `val`, and `data_label`; fixup kinds include `hi20`, `lo12_i/s`, `pcrel_hi/lo`, `jal`, and `branch`. Integration role: regression test for BE RISC-V MC encoding and assembler fixup application. Risk/study note: this is a high-value reference because it states the architectural rule explicitly: BE affects data, not instruction byte order.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/data-directive-specifier.s`
Purpose: tests `%pltpcrel` and `%gotpcrel` in `.word` directives, relocation emission, addends, sign extension across RV32/RV64, and misuse diagnostics. Important symbols are `g`, `l`, `extern`, and `data1`; relocations are `R_RISCV_PLT32` and `R_RISCV_GOT32_PCREL`. Integration role: data-directive counterpart to instruction-level pcrel modifiers. Risk/study note: restrictions are strict: only `.word`, and only relocatable expressions, which the `ERR` block documents.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/expr-err.s`
Purpose: negative test for invalid non-relocatable expressions inside RISC-V relocation operators. Important symbol is `tls`, mixed with `.Ltmp1` in subtraction expressions; operators covered include `%hi`, `%lo`, `%tprel_*`, `%tls_*_pcrel_hi`, `%pcrel_hi`, `%got_pcrel_hi`, and `%pcrel_lo`. Integration role: assembler expression validator coverage. Risk/study note: every failure is “expected relocatable expression,” but each operator has its own acceptance rules underneath.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/expr.s`
Purpose: tests relocatable expressions with explicit addends in branch/jump forms and how relaxation preserves relocations for link-time resolution. Important symbols are `.LBB0`, `.LBB1`, `.LBB2`, and external `relax`; forms include `jal .LBB0+16`, `beq ... .LBB1+32`, and compressed jumps. Integration role: checks that MC accepts symbolic-plus-constant targets and emits proper relocation kinds (`CALL_PLT`, `JAL`, `BRANCH`, `RVC_JUMP`) when needed. Risk/study note: compressed local branches can fully resolve while external call sites stay linker-relaxable.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/leb128.s`
Purpose: tests relocation-backed `.uleb128` differences in relaxable sections, including `SET_ULEB128/SUB_ULEB128` pairs and suppression mode via `-riscv-uleb128-reloc=0`. Important symbols are `w`, `w1`, `w2`, external `foo`, and `ERR`-guarded invalid cross-section/undefined expressions. Integration role: DWARF-like location/range encoding support in MC for linker-relaxable RISC-V sections. Risk/study note: the relocated stored bytes intentionally do not account for later relaxation, so readers need relocations to interpret final values correctly.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/mc-dump.s`
Purpose: asserts internal `-debug-only=mc-dump` fragment dumping for relaxable code and alignments. Important configuration is `REQUIRES: asserts` and `-mattr=+relax`; it shows `MCSection` state, data fragments, fixups, and linker-relaxable align fragments around `call ext` and `.p2align 3`. Integration role: internal-debug-format regression for MC developers. Risk/study note: this is tightly coupled to debug output structure, so it is intentionally brittle and high-maintenance.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/relocations.s`
Purpose: comprehensive relocation catalog for RISC-V instruction and data forms, including `%hi/%lo`, TLS, PC-relative, GOT, TLSDESC, branch/jump, and raw `.long/.quad`. Important symbols are `foo`, `.L0`-`.L5`, and `a_symbol`; important relocations include standard HI20/LO12 pairs, `TPREL_*`, `PCREL_*`, `GOT_HI20`, `TLS_GOT_HI20`, `TLS_GD_HI20`, `TLSDESC_*`, and `R_RISCV_JAL`. Integration role: canonical MC relocation mapping reference. Risk/study note: it distinguishes printer output from object relocation output and covers same-object GOT references explicitly to prevent over-folding.

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/sub-expr.s`
Purpose: tests relocation emission for symbol subtraction in data directives when linker relaxation may change layout. Important globals/symbols are `G1`, `G2`, `G3`, `.L1`, `.L2`, `.L3`, and external `extern`; data emits `.dword/.word/.half/.byte` differences. Integration role: validates generation of `ADD*/SUB*` relocation pairs instead of fixed constants in relax mode, while no such data relocations appear without relaxation. Risk/study note: it demonstrates that even local symbol differences are not always foldable once relaxable code/alignment sits between them.

## `sources/llvm-project/llvm/test/MC/RISCV/XTHeadBa-invalid.s`
Purpose: negative parser/range test for T-Head address-generation instruction `th.addsl`. Important checks cover too few operands and immediate range enforcement `[0,3]`. Integration role: extension-specific diagnostic coverage for `+xtheadba`. Risk/study note: minimal but ensures the custom instruction’s extra immediate operand is validated distinctly from standard RISC-V ops.

## `sources/llvm-project/llvm/test/MC/RISCV/XTHeadBa-valid.s`
Purpose: valid encoding/disassembly test for `th.addsl` across all four immediate values. Important configuration is `-mattr=+xtheadba` on RV32 and RV64; the only symbol-level content is instruction variants with immediates `0..3`. Integration role: extension opcode/operand encoder coverage. Risk/study note: paired with the invalid file, it defines the accepted immediate domain exactly.

## `sources/llvm-project/llvm/test/MC/RISCV/XTHeadVdot-valid.s`
Purpose: valid encoding plus feature-gating test for T-Head vector dot-product instructions, with and without mask operands and with vector/vector versus vector/scalar forms. Important configuration is `--mattr=+xtheadvdot`; important mnemonics are `th.vmaqau`, `th.vmaqa`, `th.vmaqasu`, and `th.vmaqaus`. Integration role: simultaneously checks successful assembly when enabled and precise “instruction requires XTHeadVdot” failure when disabled. Risk/study note: good reference for masked/unmasked encoding differences inside a vendor extension.

## `sources/llvm-project/llvm/test/MC/RISCV/XVentanaCondOps-valid.s`
Purpose: encoding/disassembly test for Ventana conditional mask operations `vt.maskc` and `vt.maskcn`. Important configuration is `-mattr=+xventanacondops`; coverage includes zero-register and general-register cases. Integration role: vendor-extension opcode acceptance and disassembly spelling. Risk/study note: small, but because these are nonstandard instructions, even mnemonic spelling changes would surface here.

## `sources/llvm-project/llvm/test/MC/RISCV/Zawrs-valid.s`
Purpose: verifies acceptance and encoding of the standard `Zawrs` wait-on-reservation-set instructions `wrs.nto` and `wrs.sto`. Important configuration is `-mattr=+zawrs` on RV32 and RV64. Integration role: feature flag and opcode coverage. Risk/study note: this file intentionally checks only assembly/disassembly, not ELF flags; `Ztso.s` uses the same pattern.

## `sources/llvm-project/llvm/test/MC/RISCV/Ztso.s`
Purpose: validates that `+ztso` is recognized and does not alter instruction printing/selection. Important instructions are `fence iorw, iorw`, `fence.tso`, and `fence.i`; the test explicitly notes ELF flag handling lives elsewhere. Integration role: feature-acceptance smoke test. Risk/study note: because Ztso is mostly declarative here, this protects against accidental parser rejection more than encoding bugs.

## `sources/llvm-project/llvm/test/MC/RISCV/align-fill-byte-zero.s`
Purpose: regression test for `.balign <N>, 0` on RISC-V text, ensuring zero fill is emitted literally rather than translated into NOPs. Important instructions bracket the alignment with `addi a0, a0, 0x1`; checks compare assembly output and object dump bytes. Integration role: padding semantics test for non-default fill values. Risk/study note: zeros in text become `<unknown>` disassembly, which is expected and part of the test.

## `sources/llvm-project/llvm/test/MC/RISCV/align-option-relax.s`
Purpose: verifies `.option relax` can enable relax relocations even when command-line `-mattr=-relax` disables them globally. Important sections are default `.text`, `.text1`, and `.text2`; the first contains `call foo` followed by `.align 4`, which should emit `CALL_PLT`, `RELAX`, and `ALIGN`. Integration role: option-state override test. Risk/study note: it also confirms alignment before the first relaxable instruction does not need relocation tracking.

## `sources/llvm-project/llvm/test/MC/RISCV/align.s`
Purpose: broad RISC-V alignment/relaxation policy test, including NOP insertion sizes, `R_RISCV_ALIGN` emission, interaction with `+c`/`+zca`, non-code sections, explicit fill values, and branches spanning relaxable alignments. Important symbols are `test`, `.LBB0_2`, `.constant_pool`, and the `.text2/.text3/.text3a/.text3b` sections. Integration role: central spec for how MC models alignment in the presence of relaxation and compressed instructions. Risk/study note: this is highly layout-sensitive; it is one of the most important RISC-V MC tests for fragment/relaxation correctness.

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-arch-invalid.s`
Purpose: negative test for invalid `.attribute arch` strings, specifically experimental extensions lacking explicit version numbers. Important configuration is `.attribute arch, "rv32izicfilp"`; expected diagnostic names `zicfilp`. Integration role: protects architecture-string parser policy. Risk/study note: useful reminder that experimental-extension syntax is stricter than stable extension syntax.

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-arch-sifive.s`
Purpose: checks normalization and implied-extension expansion for several SiFive-specific `xsfmm*` and `xsfmmbase` architecture strings. Important symbols are only attribute strings; output shows derived dependencies like `zve32x`, `zvl*`, `f`, and `d`. Integration role: arch-string canonicalization test for vendor extensions. Risk/study note: these checks encode dependency rules, so changes to extension implication policy will surface here.

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-arch.s`
Purpose: very large normalization test for RISC-V `.attribute arch` strings, covering base ISAs, standard extensions, vector subsets, crypto families, vendor/custom extensions, supervisor/machine extensions, and dependency expansion. Important configuration is entirely in dozens of attribute strings; output proves canonical ordering, version defaults, and implied dependencies like `zmmul`, `zca`, `zve*`, `zvl*`, or crypto subextensions. Integration role: this is the main parser/normalizer spec for RISC-V architecture attributes. Risk/study note: it is comprehensive but brittle; use it as a reference for canonical spellings and implication rules rather than a minimal example.

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-with-insts.s`
Purpose: verifies `.attribute arch` alone can enable instruction assembly without `-mattr` or `.option` directives. Important configuration is `.attribute arch, "rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0"`; instructions then cover atomic, compressed, FP fused multiply-add, integer, and RV64 `addw`. Integration role: confirms attribute-driven feature enabling feeds the assembler proper. Risk/study note: this also shows the file’s declared arch can exceed the command-line triple’s baseline capability assumptions.

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-with-option.s`
Purpose: ensures file-level `.attribute arch` overrides conflicting command-line `-mattr` choices for actual assembly and for emitted build attributes. Important setup is `-mattr=+e` versus `.attribute arch, "rv32i2p1"` and instruction `lui x16, 1`, which would be invalid under RV32E. Integration role: precedence test between source-declared architecture and CLI features. Risk/study note: this is a policy assertion, not just a parse test.

## `sources/llvm-project/llvm/test/MC/RISCV/attribute.s`
Purpose: basic `.attribute` directive round-trip for stack alignment, normalized arch, unaligned access, privilege spec fields, and atomic ABI. Important tags are 4, 5, 6, 8, 10, 12, and 14. Integration role: generic assembler attribute parsing/printing coverage, with optional `-riscv-add-build-attributes`. Risk/study note: arch normalization here also implicitly checks `c` expands to `zca`.

## `sources/llvm-project/llvm/test/MC/RISCV/bigendian-data-directives.s`
Purpose: validates that big-endian RISC-V affects `.half/.word/.long/.quad` data byte order, contrasting with little-endian outputs. Important symbol is `byte_data`; checks compare raw `.data` section contents on `riscv32be`, `riscv64be`, `riscv32`, and `riscv64`. Integration role: data-layout endian test complementary to the instruction-endian fixup test. Risk/study note: `.byte` entries remain invariant, making the mixed directive block a clean visual reference.

## `sources/llvm-project/llvm/test/MC/RISCV/cfi-advance.s`
Purpose: tests `.cfi_*` location-advance encoding and relaxation-aware relocation rewriting in `.eh_frame`. Important symbols are `test`, `.L0`, and a separate `.text1` section calling `.L0`; with `+relax`, extra local symbols and `ADD/SUB/SET` relocations appear in `.rela.eh_frame`. Integration role: DWARF frame generation under linker relaxation, plus symbol-table side effects. Risk/study note: this is a subtle interaction between debug info addresses and relaxable layout, not register mapping.

## `sources/llvm-project/llvm/test/MC/RISCV/cfi-regs-invalid.s`
Purpose: negative test for invalid RISC-V CFI register names. Important invalid operands are `x00` and `a8` inside `.cfi_offset`. Integration role: DWARF register-name parser diagnostics. Risk/study note: tiny but necessary because CFI parsers often accept looser syntax than instruction parsers.

## `sources/llvm-project/llvm/test/MC/RISCV/cfi-regs-valid.s`
Purpose: verifies canonical CFI register-name mapping for both numeric `xN` and ABI names across all 32 integer registers. Important directives are two `.cfi_startproc` blocks, one using `x0..x31`, one using `zero..t6`. Integration role: assembler pretty-print and register-map coverage for DWARF directives. Risk/study note: unlike the PPC register test, this file is strictly integer-register focused.

## `sources/llvm-project/llvm/test/MC/RISCV/cnop.s`
Purpose: checks assembler inserts a `c.nop` to preserve 8-byte function alignment when a compressed function body ends at a 6-byte boundary. Important symbols are `alpha` and `main`; `alpha` contains only compressed instructions and `.size` ends before alignment to `main`. Integration role: compressed-instruction layout policy test. Risk/study note: this is about section/function alignment, not explicit `.align` directives.

## `sources/llvm-project/llvm/test/MC/RISCV/compress-cjal.s`
Purpose: tests RV32-only compression of `jal ra, imm` into `c.jal`. Important configuration is `-mattr=+c` on `riscv32`; checks compare alias and no-alias assembly/disassembly forms plus encoding bytes. Integration role: compressed aliasing and opcode selection coverage. Risk/study note: the RV32-only restriction is the key semantic point.

## `sources/llvm-project/llvm/test/MC/RISCV/compress-debug-info.s`
Purpose: ensures instruction compression preserves emitted debug location info. Important configuration is `-g`; the single instruction `addi a0, a1, 0` becomes `c.mv a0, a1` when `+c` is enabled, while `.loc` and `.debug_info` remain correct. Integration role: coupling test between compression and debug metadata emission. Risk/study note: this guards a subtle quality issue rather than relocation or encoding correctness.

## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv32d.s`
Purpose: tests compressed double-precision load/store instructions for both `+c,+d` and `+zcd,+d`, on RV32 and RV64 where applicable. Important mnemonics are `fld/fsd` in stack-pointer and base-register forms, lowering to `c.fldsp`, `c.fsdsp`, `c.fld`, and `c.fsd`. Integration role: extension-gated compressed FP encoder/disassembler coverage. Risk/study note: it checks both legacy `c` umbrella behavior and standalone `zcd`.

## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv32f.s`
Purpose: tests RV32-only compressed single-precision load/store instructions for `+c,+f` and `+zcf,+f`. Important mnemonics are `flw/fsw` in SP-relative and base-relative forms, becoming `c.flwsp`, `c.fswsp`, `c.flw`, and `c.fsw`. Integration role: compressed FP32 encoding coverage and extension gating. Risk/study note: the file explicitly targets RV32-only forms, distinguishing it from the double-precision file.

## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv32i.s`
Purpose: large canonical compression test for core integer/branch/control-flow instructions on RV32 and RV64 with `+c`. Important coverage includes aliases (`mv`, `nop`, `ret`, `ebreak`), stack-pointer special cases (`c.addi16sp`, `c.lwsp`, `c.swsp`), arithmetic/logical compressed forms, and compressed branch/jump encodings. Integration role: primary compressed integer instruction selection/disassembly reference. Risk/study note: many checks depend on alias-vs-no-alias printing, so changes in pretty-printer policy can affect it even when encodings stay correct.
