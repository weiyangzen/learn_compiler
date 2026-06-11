## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-dw-regnums.s`
Purpose: exhaustive positive test that `.cfi_offset` accepts named RISC-V CSRs, including aliases and dropped legacy names, while pinning DWARF register numbering. Important symbols/config: `_start`, `.cfi_startproc/.cfi_endproc`, and the encoded rule noted in comments: DWARF regnum = CSR ID + 4096, offset = CSR ID * 4. Integration/deps: exercises GAS RISC-V CSR name tables plus CFI/DWARF emission; risk is silent ABI drift if CSR aliases or numeric mappings change. Study note: this file is effectively a golden ABI map for CSR-to-DWARF numbering.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-fail-nonexistent.s`
Purpose: negative test for CSR name validation. It enables `+zicsr` then uses `csrr a0, nonexistent`, so GAS must reject unknown CSR identifiers. Integration role is parser/diagnostic coverage; risk is accidental fallback to symbol parsing or numeric acceptance masking bad source.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-insns-pseudo.s`
Purpose: positive coverage for CSR pseudo-instructions and floating-point CSR aliases. Important symbols are the pseudo forms (`rdcycle`, `frcsr`, `fscsr`, `fsrmi`, `fsflagsi`) and comments noting legacy aliases like `frsr`/`fssr`. Dependencies are GAS pseudo-op expansion and CSR alias tables; study note: this is mainly checking canonicalization and operand-shape handling rather than execution semantics.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-insns-read-only.s`
Purpose: operand-form matrix for CSR instructions, especially read-only CSRs like `cycle` and side-effect rules for `csrrw/csrrs/csrrc` variants. It covers explicit instructions plus pseudos (`csrw`, `csrr`, `rdtime`, `frcsr`, etc.) with `zero` and immediate-zero cases, which matter because write behavior depends on operand values. Integration role is assembler acceptance/encoding policy; risk is mishandling special zero-register cases or over-permissive writes to read-only CSRs.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr.s`
Purpose: broad positive catalog of accepted CSR names across privileged-spec revisions, extensions, aliases, and some dropped names. Important configuration is the `csr` macro, which expands each name into both `csrr` and `csrw`, so the file validates read and write spellings uniformly. Dependencies are CSR name databases, extension/version gating, and alias handling; study note: comments record spec provenance, making this a high-value checklist for name-table maintenance. Risk is that any CSR rename/add/drop must be reflected here or regressions will slip into assembler acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/default-cie-version.s`
Purpose: minimal CFI smoke test. With only `.cfi_startproc/.cfi_endproc`, it isolates default CIE version/emission behavior from unrelated instructions. Integration role is EH/CFI defaults; risk is backend changes altering emitted unwind metadata without visible assembly-level changes.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-addiw.s`
Purpose: address-annotation/disassembly test for RV64 `auipc` + `addiw` / `c.addiw` sequences, especially 32-bit sign-extension into 64-bit addresses. Important config is the set of `.set addr_*` expected addresses and `.option norvc` scoping around non-compressed cases. Dependencies are assembler location accounting and disassembler address computation; risk is wrong sign-extension or compressed-PC offset math.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-overflow.s`
Purpose: tests disassembler-rendered target addresses near negative-range and wraparound boundaries, including `lui`-based materialization, `jalr`, GP-relative, and zero-relative forms. Important configuration includes `topbase`, `__global_pointer$`, and many precomputed `addr_*` symbols split by RV32/RV64. Integration role is address pretty-printing and relocation interpretation; risk is overflow/wrap bugs differing by XLEN or base register special-casing.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-topaddr-gp.s`
Purpose: top-of-address-space GP-relative disassembly case. It sets `__global_pointer$` to the highest address and emits loads using positive and negative offsets so the disassembler must resolve wrap-sensitive absolute addresses correctly. Risk centers on signed offset handling when base is already maximal.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-topaddr.s`
Purpose: smallest top-address disassembly edge case. `addr_top` is `-1`/max address, and `lb t0, -1(zero)` checks whether absolute rendering recognizes top-of-space instead of misformatting the signed offset. Integration role is simple regression guard for address canonicalization.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-data.s`
Purpose: disassembly/data rendering coverage for executable sections containing byte blobs of lengths 1 through 24. Important configuration is the sequence of `.section .text.*,"ax"` fragments with raw `.byte` contents. Integration role is text-section data dumping heuristics; risk is odd-length grouping bugs or incorrect instruction-vs-data interpretation.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-partial-insn.s`
Purpose: partial-instruction disassembly test. With `norvc` and a single `nop`, it likely pairs with truncated object extraction elsewhere to ensure incomplete trailing bytes are handled cleanly. Study note: the source itself is intentionally minimal; the interesting behavior is downstream disassembly of partial text.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dw-regnums.s`
Purpose: positive CFI/DWARF register-number lockfile for GPR, FPR, vector registers, and aliases like `fp`. Important symbols/config are `_start`, `.cfi_offset` mappings, and the numeric-vs-ABI-name duplication that checks both parser tables and stable regnums. Dependencies are GAS register-name parsing plus DWARF register maps; risk is ABI-breaking renumbering or alias regressions. Study note: vector registers are included even though comments note real unwind use is unlikely.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/eh-relocs.s`
Purpose: unwind/relocation interaction test. `_func1` uses `lla a1,_func2` inside a CFI-marked function, so GAS must emit both PC-relative address materialization and unwind data cleanly. Risk is EH frame relocations or symbol references being malformed when mixed with prologue directives.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/empty.s`
Purpose: empty-file smoke test. It exercises the assembler driver and RISC-V backend with no content, guarding against assumptions that at least one section/directive exists. Risk is low-level initialization or empty-output handling regressions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/ext.s`
Purpose: tests zero/sign-extension pseudo-instructions across normal and compressed-enabled modes, with RV64-only `zext.w/sext.w` gated by `__64_bit__`. Important config is `.option norvc` followed by `.option arch, +c`, so the same mnemonics are checked under different compression availability. Integration role is pseudo expansion and extension selection; risk is mode-dependent rewrites or wrong RV32/RV64 gating.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fence-fail.s`
Purpose: negative syntax test for malformed `fence` operand lists. The three cases omit predecessor and/or successor sets in invalid ways, so parser diagnostics are the target. Risk is accepting ambiguous memory-order syntax.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fence-tso.s`
Purpose: positive acceptance test for `fence.tso`. Integration role is extension-specific mnemonic parsing and encoding. Study note: isolated single-instruction files like this usually pair with disassembly/encoding expectations elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fixup-local.s`
Purpose: relocation/fixup coverage for local labels, globals, and explicit `%pcrel_hi/%pcrel_lo` pairs. Important symbols are `foo`, `bar`, `.LL0`-`.LL3`; the file mixes `la/lh/sh` macro forms with raw AUIPC+LO relocations. Dependencies are symbol classification and fixup pairing; risk is local-label resolution, pcrel-lo anchor matching, or store/load macro relocation bugs.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/float.s`
Purpose: data directive smoke test for `.float` and `.double`. Integration role is literal parsing and section emission in `.data`. Risk is mostly endianness/encoding regressions in emitted constants.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/float16.s`
Purpose: broad `.float16` literal parser/encoder test, covering normalized numbers, subnormals, maxima/minima, NaN/Inf, signed zero, vectorized directive operands, and raw `0h:` half-bit patterns. Dependencies are half-precision conversion code and special-value parsing. Risk is rounding boundary mistakes or special-case spelling regressions; study note: the explicit `qNaN`/`sNaN` hex forms are useful anchors.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fmv.x.q-rv64-fail.s`
Purpose: negative test for quad-precision move forms on RV64. It emits `fmv.x.q` and `fmv.q.x`, which should be rejected in this configuration. Integration role is instruction availability gating by ISA/XLEN; risk is backend accepting unsupported Q move encodings.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fmv.x.s`
Purpose: alias/canonical-name test for single-precision move instructions. It checks both old/new names (`fmv.x.w` vs `fmv.x.s`, `fmv.w.x` vs `fmv.s.x`) under `+f`. Risk is alias drift or mismatched pretty-printing between parser and disassembler.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/force_reloc.s`
Purpose: verifies relocation generation is forced even for absolute symbols defined with `.set`, especially in PIC mode and GOT-based forms. Important config: `.option pic`, `sym_abs_before` defined before use, `sym_abs_after` after use, and explicit `%got_pcrel_hi/%pcrel_lo`. Integration role is deferred-expression handling and relocation preservation; risk is premature constant folding eliminating needed relocations.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-d-insns-32.s`
Purpose: positive instruction-set sweep for RV32 double-precision FP operations, conversions, loads/stores, fused ops, and rounding-mode forms. Important symbols are label `D` and representative operand edge cases (`x0/x31`, signed immediates, stack/base-address syntaxes, symbol+base loads). Dependencies are D-extension opcode tables and operand validators; risk is missed RV32-only restrictions or memory-immediate range encoding bugs.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-d-insns-64.s`
Purpose: RV64 variant of the D-extension sweep, adding 64-bit integer conversions and `fmv.d.x / fmv.x.d`. Integration role is XLEN-sensitive operand support on top of the generic D tables. Risk is cross-wiring RV32/RV64 conversion availability or move encoding.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-f-insns-32.s`
Purpose: dense positive coverage for RV32 single-precision FP instructions plus FP CSR access pseudos. Important symbols/config include `F`, varied rounding-mode spellings, memory/addressing permutations, and CSR ops like `frcsr`, `fscsr`, `fsrm`. Dependencies are F-extension parser tables, CSR alias handling, and load/store offset validators; risk is broad because this mixes arithmetic, moves, conversions, and CSR pseudos in one file.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-f-insns-64.s`
Purpose: RV64 single-precision FP sweep, adding long-integer conversions while retaining the CSR and arithmetic coverage. Integration role is XLEN-specific gating for F conversions and shared parser paths. Study note: compare directly to the RV32 sibling to see what is XLEN-sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-q-insns-32.s`
Purpose: positive sweep for quad-precision instructions on RV32, including S/D/Q conversions, comparisons, loads/stores, fused ops, and rounding forms. Dependencies are Q-extension opcode tables and assembler operand validators. Risk is especially around rarer instructions/aliases that get less incidental coverage elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-q-insns-64.s`
Purpose: RV64 companion to the quad-precision sweep, adding long-integer conversion forms. Integration role is XLEN-sensitive Q support. Risk is same as the RV32 file plus long-conversion gating.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-zfh-insns.s`
Purpose: positive test for half-precision Zfh instructions, including memory ops, moves, arithmetic, fused ops, integer conversions, cross-format conversions, classification, and comparisons. Important symbols are the `h`-suffixed mnemonics and use of both FP and integer operands. Integration role is parser/encoder coverage for a newer extension; risk is incomplete support or confusion with scalar half-data directives.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fsxxi.s`
Purpose: immediate-form FP CSR pseudo test under `+f`. It checks `fsrmi` and `fsflagsi` with explicit destination registers and the short forms without one. Risk is alias expansion differences between one-operand and two-operand spellings.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/h-ext-32.s`
Purpose: positive coverage for hypervisor extension instructions on RV32, including `hfence.*` and hypervisor loads/stores. Important symbols are the `hlv/hlvx/hsv` families and optional omitted operands on fence instructions. Dependencies are H-extension instruction tables and operand validators; risk is RV32/RV64 divergence, especially where word vs doubleword forms differ.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/h-ext-64.s`
Purpose: RV64 hypervisor-extension sweep, extending the RV32 set with `hlv.wu`, `hlv.d`, and `hsv.d`. Integration role is XLEN-sensitive H support. Risk is encoding overlap or accidental acceptance of RV64-only forms on RV32.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/imply-zicsr-zifencei.s`
Purpose: tests that an ISA string/configuration implicitly enables Zicsr and Zifencei functionality. It exercises many CSR op spellings plus `fence.i` without separately naming those extensions in-file. Integration role is ISA implication logic; risk is extension-dependency graphs changing and silently breaking accepted mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/imply.s`
Purpose: large implication-matrix test for `.option arch` parsing and automatic extension closure. The `imply` macro constructs many `rv{xlen}{base}{ext}` strings and emits `nop`, so success is purely about arch-string acceptance and dependency inference. Integration role is ISA parser policy; risk is high because one changed implication rule can invalidate many real-world arch strings. Study note: this file is a map of currently expected implication relationships, not a semantic instruction test.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/insn-fail.s`
Purpose: negative tests for the generic `.insn` directive. It feeds malformed formats, missing commas, illegal sizes, and oversized raw instruction literals to ensure strict syntax and width bounds. Risk is unsafe acceptance of truncated or nonsensical custom-encoding requests.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/insn.s`
Purpose: positive sweep for `.insn` directive forms, covering R/I/S/B/U/J, compressed formats, opcode name aliases, vector/custom opcodes, raw literals, and very wide literal encodings. Important symbols are `target`, symbolic opcodes like `OP_VE`, and mixed GPR/FPR operands to validate type handling. Integration role is custom-instruction authoring support; risk is parser ambiguity, operand-type acceptance bugs, or width-selection mistakes.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/k-ext-64.s`
Purpose: RV64 crypto/bitmanip extension coverage, especially 64-bit-only rotates, AES64, SHA-512, and SM3/SM4 forms. Dependencies are K-extension subfeature tables and immediate validation (`aes64ks1i`, `sm4ed`, `sm4ks`). Risk is extension partitioning mistakes between generic K and RV64-only subsets.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/k-ext.s`
Purpose: base-width crypto/bitmanip coverage for K-related instructions available outside the RV64-only set. Important symbols include rotates, `zip/unzip`, AES32, SHA-256/512 split ops, and SM3/SM4 forms. Integration role is broad acceptance testing for crypto mnemonics; study note: compare with `k-ext-64.s` to isolate RV64 additions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/l-s-macro.s`
Purpose: validates load/store macro forms that use symbols directly rather than explicit base+offset. Important configuration is RV64 gating for `lwu`; otherwise it covers `lb/lh/lw/ld` and matching stores to `bval/hval/wval/dval`. Integration role is macro expansion and relocation selection; risk is wrong access width or symbol-address lowering.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/la-variants.s`
Purpose: compares `la`, `lla`, and `lga` behavior under `.option nopic` and `.option pic`. It uses external symbol `a` to force non-local treatment and explicitly documents intended semantics in the comment. Integration role is address-macro lowering policy; risk is PIC mode changing `la` incorrectly or `lla/lga` not staying fixed.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/li32.s`
Purpose: positive immediate-materialization coverage for 32-bit `li` pseudo expansion with sign/upper-bit edge cases. The chosen constants exercise small, medium, and negative-looking 32-bit values. Risk is suboptimal or incorrect LUI/ADDI synthesis around sign boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/li64.s`
Purpose: RV64 companion for `li`, extending coverage to full-width constants and tricky sign-extension patterns. Dependencies are multi-instruction constant synthesis logic. Risk is especially high around values that look negative in intermediate 32-bit chunks.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/lla32.s`
Purpose: positive test for `lla` materialization of absolute constants/symbol-like values on RV32. Important config is the set of `.set` values around 0, 0xfff/0x1000 boundaries, max positive, and 0xffffffff. Integration role is address-lowering and range handling; risk is off-by-one hi/lo splitting.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/lla64-fail.s`
Purpose: negative RV64 `lla` case for a value that should not be accepted in this mode/context. With only `.set a, 0xffffffff` then `lla a0, a`, it isolates range/interpretation rules. Risk is backend silently accepting ambiguous 32-bit constants as RV64 locals.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/lla64.s`
Purpose: positive RV64 `lla` coverage across low values, max positive 32-bit, zero, all-ones, and `0xffffffff80000000`. Integration role is 64-bit address materialization and sign-extension policy. Study note: compare with the failing sibling to understand accepted canonical ranges.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/m-ext.s`
Purpose: positive M/Zmmul coverage for multiply/divide/rem operations with RV64 gating for `*w` forms and conditional exclusion of divide/rem when `zmmul` is defined. Dependencies are preprocessor symbols `zmmul` and `rv64`. Integration role is extension feature partitioning; risk is accidental exposure of divide ops under Zmmul-only configs.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv32e.s`
Purpose: attribute-only test for `arch="rv32e"`. Integration role is ELF attribute emission and parser acceptance for reduced-register ISA strings. Risk is metadata drift even when no instructions are present.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv32i.s`
Purpose: verifies arch attribute emission for `rv32i` in combination with PIC addressing expansion. Using `la a0, foo` under `.option pic` forces code generation consistent with the declared ISA. Risk is mismatch between file attributes and chosen relocations/macros.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv32id.s`
Purpose: same pattern as the previous file but for `rv32ifd`, ensuring FP-capable arch attributes coexist with PIC codegen. Integration role is attribute propagation from assembly directives. Risk is stale attribute strings when ISA parsing evolves.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv64iq.s`
Purpose: attribute and PIC-addressing test for `rv64ifdq`. It is a minimal way to pin accepted high-end ISA strings plus relocation behavior. Risk is arch-string parser regressions in complex composite ISAs.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mapping-x.s`
Purpose: targeted mapping-symbol test using explicit `$x:` plus mixed 4-byte and 2-byte `.insn` encodings under `rv32ic`. Integration role is ELF mapping-symbol emission for instruction/data classification in text sections. Risk is incorrect `$x` placement around compressed/non-compressed boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mapping.s`
Purpose: exhaustive mapping-symbol regression file covering cross-section transitions, data in text, odd alignment, zero-sized `.fill`, compression-mode flips, and relaxation interactions. Important config is heavy use of `.option push/pop`, `.option norelax/relax`, multiple `.text.*` sections, and comments documenting expected `$x/$d` insertion/removal. Integration role is binary-tooling correctness for disassemblers and linkers that rely on mapping symbols; risk is subtle because frag merging, alignment padding, and section starts all affect emitted markers. Study note: comments are dense and effectively specify the backend’s cleanup heuristics.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mips-insns.s`
Purpose: positive coverage for vendor `xmips*` extension mnemonics under scoped `.option arch` pushes. It checks subextensions `xmipscbop`, `xmipscmov`, `xmipsexectl`, and `xmipslsp` with representative operand ranges. Integration role is vendor-extension parsing and isolation; risk is bleeding vendor mnemonics into the base ISA or mishandling extension scoping.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-align-2.s`
Purpose: alignment behavior test with relaxation disabled and compressed instructions enabled. A leading byte plus `.align 4` before `nop` stresses padding emission without linker relaxation rewriting it. Risk is assembler inserting relaxable alignment sequences even when forbidden.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-align.s`
Purpose: similar non-relax alignment test but with `norvc`, so all instructions are 4-byte and alignment should be simpler. Integration role is padding emission policy under `norelax`. Risk is inconsistent alignment strategy between compressed and non-compressed modes.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-branch-offset-fail.s`
Purpose: negative range/alignment tests for `j` when relaxation is disabled. It hits upper/lower boundary overflows, label-relative forms that account for instruction size, and an odd-address `c.j` case that violates instruction alignment. Integration role is strict branch-range checking in the assembler rather than deferring to linker relaxations; risk is off-by-one acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-branch-offset-ok.s`
Purpose: positive companion proving exact boundary values for `j` are accepted under `norelax`. Important detail is the explicit adjustment for preceding instruction sizes. Study note: this file and the fail variant together define inclusive branch limits.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-pcrel-offset-fail-64.s`
Purpose: negative PC-relative relocation range test, specifically documented to fail on RV64 while wrapping on RV32. It exercises `%pcrel_hi/%pcrel_lo` around both current-location and label-based boundaries with ±1 overflow adjustments. Integration role is assembler-side pcrel bound checking; risk is XLEN confusion or incorrect high/low pairing at the extremes.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-pcrel-offset-ok.s`
Purpose: positive boundary companion for PC-relative `%pcrel_hi/%pcrel_lo` ranges under `norelax`. It uses the same structural patterns as the fail file but at exact accepted limits. Study note: helpful as the canonical inclusive range specification.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-reloc.s`
Purpose: relocation-emission smoke test with relaxation disabled. It covers `%hi/%lo`, `%pcrel_hi/%pcrel_lo`, `%got_pcrel_hi`, and `call` in one file. Integration role is ensuring non-relaxed assembly still emits the expected relocation forms rather than macro-relaxed alternatives; risk is assembler prematurely optimizing sequences.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/odd-padding.s`
Purpose: padding/alignment test when text contains odd byte counts between instructions. `nop`, `.byte 0`, another `nop`, then `.p2align 2` stresses how the assembler fills to preserve instruction alignment. Risk is disassembler-visible garbage or misaligned return sequence.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/option-arch-fail.s`
Purpose: negative parser test for `.option arch`. It includes invalid pushes/pops, illegal removals of base ISA parts, malformed version strings, incomplete vendor extension versions, and empty `+`. Integration role is arch-string validation and stack discipline; risk is malformed ISA strings being silently normalized.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/option-arch.s`
Purpose: positive `.option arch` scoping/versioning test. It starts with file-level `rv64ic`, then uses push/pop and direct ISA-string replacement to show function-level acceptance can diverge from file attributes without mutating the file-level arch. Dependencies are versioned extension parsing and mode scoping; study note: the inline comments explain intended attribute vs local-assembly separation.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/option-norvc.s`
Purpose: tests that `.option norvc` disables compressed encodings without disabling non-compressed instructions from `c`/`zca`/`zcf`/`zcd`/`zcb`-family enabling. Important config is repeated switches among `.option rvc`, `.option arch, +...`, and `.option norvc`. Integration role is separation of compression-permission from ISA-availability; risk is conflating “compressed ISA present” with “assembler allowed to emit compressed forms.”

## `sources/binutils-gdb/gas/testsuite/gas/riscv/pause.s`
Purpose: single-instruction acceptance test for `pause`. Integration role is mnemonic availability and encoding. Risk is low but useful for guarding rarely used hints.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/reg-syms.s`
Purpose: ensures register names in operand positions are parsed as registers, not as user symbols, across several instruction classes and relocation expressions. Important forms include `%hi(x6)` and `%lo(x8)(x9)`, which would be ambiguous if symbol parsing won. Risk is namespace collisions between registers and symbols in the parser.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/relax-align-2.s`
Purpose: alignment/relaxation coverage with both compressed and non-compressed code, mixed raw data (`.insn`, `.hword`, `.byte`), section pushes, and functions before/after aligned boundaries. Integration role is relaxed padding selection and section-local state tracking. Risk is that alignment changes when instruction widths relax, especially across section switches.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/relax-align.s`
Purpose: simpler relaxation-enabled alignment test. It contrasts `rvc_func`, `non_rvc_func`, and text fragments containing raw data before `.p2align 2`. Study note: this is the baseline version of the richer `relax-align-2.s`.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/relax-reloc.s`
Purpose: same relocation forms as `no-relax-reloc.s` but in the default relaxable mode. Integration role is ensuring relaxable sequences still get correct relocation annotations before the linker potentially rewrites them. Risk is missing `R_RISCV_RELAX`-adjacent behavior or incorrect pairing with AUIPC anchors.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/rounding-fail.s`
Purpose: negative syntax test for FP rounding-mode operand parsing. Both instructions end with a dangling comma after the source operands, which should trigger an error. Risk is lenient parsing accepting incomplete rounding specs.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/shamt-32.s`
Purpose: shift-immediate boundary test on RV32, both without and with compressed mode enabled. It intentionally includes edge and out-of-range-looking shamt values (0, 31, 32, 63) for `slli/srli/srai`. Integration role is immediate validation and possible alias/compressed interaction; study note: expectations likely distinguish accepted source syntax from backend diagnostics in companion outputs.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/shamt-64.s`
Purpose: RV64 shift-immediate boundary test, extending RV32 coverage with `*iw` forms. Dependencies are XLEN-specific shamt width checks plus compressed-mode interaction. Risk is confusion between 6-bit RV64 shifts and 5-bit `w`-form shifts.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/sifive-insns.s`
Purpose: vendor-extension acceptance test for SiFive `xsf*` instruction families under scoped arch enables. It covers vector-crypto/control instructions with mixed immediate, scalar, FP, and vector operands. Integration role is vendor opcode-table isolation; risk is operand-shape regressions because these mnemonics are nonstandard and structurally diverse.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/smctr-ssctr.s`
Purpose: single-instruction acceptance test for `sctrclr`. Integration role is parser support for Smctr/Ssctr-related control instructions. Risk is low but extension spelling must remain stable.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/smrnmi.s`
Purpose: single-instruction positive test for `mnret`. Integration role is Smrnmi support in the assembler. Risk is mnemonic gating by extension set.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/svinval.s`
Purpose: positive coverage for Svinval/Sfence invalidation instructions, including supervisor and hypervisor forms. Important symbols are `sinval.vma`, `sfence.w.inval`, `sfence.inval.ir`, `hinval.vvma`, and `hinval.gvma`. Risk is extension gating or operand-count confusion on these fence-like instructions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/t_insns.s`
Purpose: minimal text/instruction smoke test with `norvc` and `nop`. It likely exists as a baseline input for toolchain stages beyond pure assembly. Study note: source content alone has no special semantics beyond “one plain instruction in text.”

## `sources/binutils-gdb/gas/testsuite/gas/riscv/tail.s`
Purpose: tests `tail` pseudo expansion under two arch settings: plain `rv32i` and `rv32i_zicfilp`. Integration role is control-transfer macro lowering and extension interaction. Risk is tail-call expansion changing when extra control-flow-related extensions are enabled.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/tlsdesc.s`
Purpose: positive TLS descriptor relocation test. Important symbols/config are `.tbss` objects `sg1`/`sl1`, labels `.desc1/.desc2`, and the `%tlsdesc_hi/load_lo/add_lo/call` relocation sequence. Integration role is ABI/binary-tooling correctness for TLS descriptors; risk is relocation pairing or local/global TLS treatment.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/tprel-add.s`
Purpose: negative/positive parser test for `%tprel_add`: it should be rejected in `amoadd.w` but required/accepted in four-operand `add`. Important symbols are TLS object `i` in `.tbss`. Integration role is relocation-operator placement rules; risk is allowing TLS relocations in illegal instruction templates.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/variant_cc-set.s`
Purpose: tests `.variant_cc` interaction with symbols and `.set` aliases. It marks `foo` and `alias_foo`, then creates aliasing between `alias_bar`, `foo`, and `bar`, followed by calls through each name. Integration role is symbol-attribute propagation in ELF metadata; risk is alias chains losing variant calling-convention flags.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/variant_cc.s`
Purpose: minimal `.variant_cc` smoke test. It marks `foo` and `func`, then has `func` call `foo`, exercising attribute emission on both undefined and defined symbols. Risk is symbol-table annotation omissions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns-fail-vsew.s`
Purpose: negative parser test for `vsetvli` with invalid `e6` SEW. Integration role is vector configuration operand validation. Risk is permissive acceptance of nonsensical SEW spellings.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns-vmsgtvx.s`
Purpose: targeted macro/alias coverage for `vmsge{u}.vx`, including masked forms and `vd == v0` special cases with an extra temporary operand. Integration role is assembler rewrite logic for compare aliases. Risk is incorrect handling of the masked-destination corner cases.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns-zero-imm.s`
Purpose: edge-case vector compare-immediate test where the immediate is zero. It covers `vmslt/vmsltu/vmsge/vmsgeu` with and without masks. Risk is zero being mishandled in alias rewrites or encoded as a special case incorrectly.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns.s`
Purpose: exhaustive positive sweep for standard RISC-V vector instructions: configuration ops, unit/strided/indexed loads-stores, segmented and fault-only-first variants, integer and FP arithmetic, reductions, mask ops, moves, slides, gathers, compress, widening/narrowing conversions, and many aliases. Important config includes `vsetvli/vsetivli` with raw and symbolic encodings, masked/unmasked forms, immediate edge values, and numerous alias comments; dependencies are the full vector parser, alias expander, operand validators, and mask semantics. Integration role is one of the main acceptance lockfiles for vector ISA support; risk is high because almost every vector operand shape appears here. Study note: treat it as a grammar corpus rather than a behavioral program.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-alu-fail.s`
Purpose: negative tests for CORE-V ALU-extension instructions. It first proves the mnemonics must be gated by the right arch, then systematically checks register-vs-immediate type errors and 5-bit immediate range/expression restrictions. Integration role is operand validator robustness; risk is especially around custom instruction families with unusual signed/unsigned immediate rules.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-alu.s`
Purpose: positive coverage for CORE-V ALU extension instructions, including saturating adds/subs, clip/extract variants, min/max, sign/zero extensions, and pseudos like `cv.sle/sleu`. Dependencies are x-cv opcode tables and immediate range checks. Study note: the file intentionally samples low/mid/high immediate values (0, small, 31) to hit all valid edges.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bi-fail.s`
Purpose: negative tests for CORE-V immediate-branch instructions `cv.beqimm`/`cv.bneimm`. It covers wrong operand types and out-of-range comparison immediates beyond `[-16, 15]`. Risk is accepting register operands where immediates are required or mis-checking signed bounds.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bi.s`
Purpose: positive boundary test for CORE-V branch-immediate instructions. It uses both extreme valid values and a shared label target. Integration role is parser/encoding coverage for this compact branch family.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bitmanip-fail.s`
Purpose: negative validator test for CORE-V bit-manip instructions. It checks illegal register numbers, bad bit-range endpoints, invalid widths, and malformed register-form variants. Integration role is strict operand/range enforcement; risk is custom bitfield instructions silently accepting nonsensical widths.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bitmanip.s`
Purpose: positive coverage for CORE-V bit-manip instructions across legal register numbers and bit-range extremes. Important patterns include start/end values at 0 and 31 plus full register-family sampling. Study note: paired with the fail file, it defines the accepted boundary surface precisely.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-elw-fail.s`
Purpose: negative test for CORE-V `cv.elw`, covering out-of-range signed offsets and invalid register numbers. Integration role is immediate/register validation for this custom load form. Risk is weak bounds checking on a nonstandard instruction.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-elw.s`
Purpose: positive boundary sweep for `cv.elw`. It covers offsets from `-2048` to `2047` and all architectural registers `x0..x31`. Integration role is acceptance coverage for both offset and register domains.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mac-fail.s`
Purpose: negative tests for CORE-V multiply/accumulate instructions, including wrong operand types, immediate range failures, and non-absolute immediate expressions. It also checks arch gating by including the positive file under plain `rv32i`. Integration role is critical custom-operand validation; risk is high because these mnemonics have many closely related forms with 5-bit immediates.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mac.s`
Purpose: positive sweep for CORE-V MAC/multiply instructions and related pseudos. Important coverage includes signed/unsigned/high-half variants plus immediate-shifted forms at values 0, representative midpoints, and 31. Study note: the repeated zero-immediate cases at the end are explicitly marked as pseudo-instruction checks.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mem-fail.s`
Purpose: negative validator corpus for CORE-V memory instructions. It tests invalid destination/source/base operand types and signed offset bounds for load/store, post-increment, and register-register addressing forms. Integration role is custom addressing-mode validation; risk is parser ambiguity because these mnemonics have many operand layouts.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mem.s`
Purpose: positive coverage for CORE-V memory instructions across post-increment immediates, register+register addressing, and register post-increment forms for byte/half/word loads and stores. Important values hit the legal extremes `-2048` and `2047`. Study note: this is mainly an addressing-mode grammar test.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-simd-fail.s`
Purpose: very broad negative test suite for CORE-V SIMD instructions. It checks illegal register numbers and immediate bounds across many byte/halfword arithmetic, compare, dot-product, shuffle, shift, complex multiply, extract/insert, and pack operations. Integration role is custom extension validator hardening; risk is broad because many mnemonics share similar but not identical immediate ranges.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-simd.s`
Purpose: exhaustive positive sweep for CORE-V SIMD instructions, sampling valid register numbers broadly and hitting immediate boundary values for each class. Dependencies are x-cv SIMD opcode tables and many specialized immediate-range rules (`-32..31`, `0..63`, lane selectors, etc.). Integration role is the main acceptance corpus for this vendor ISA subset; study note: it is a grammar matrix more than a semantic example program.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-ba-fail.s`
Purpose: negative test for T-Head `th.addsl` shift-immediate bounds. Only `-1` and `4` are used, implying the legal range is small and closed. Risk is off-by-one acceptance for vendor immediates.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-ba.s`
Purpose: positive T-Head `th.addsl` boundary coverage with shift amounts `0..3`. Integration role is operand-range validation for this custom arithmetic instruction. Study note: paired with the fail file, it fully defines the legal immediate range.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bb-fail.s`
Purpose: negative validator test for T-Head bit-manip instructions `th.srri`, `th.srriw`, `th.ext`, and `th.extu`. It covers out-of-range shift counts and malformed bit-range arguments. Risk is custom width rules being misapplied between full-width and word forms.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bb.s`
Purpose: positive T-Head bit-manip coverage. Important boundaries are full-width shifts `0/63`, word shifts `0/31`, and extract ranges spanning low bits to high-end edges. Integration role is parser/encoder coverage for several vendor unary/bitfield ops.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bs-fail.s`
Purpose: negative test for `th.tst` immediate bounds. It checks `-1` and `64`, indicating a valid bit index range likely within `0..63`. Risk is unsigned-index validation drift.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bs.s`
Purpose: positive bit-index boundary test for `th.tst`. It samples `0,1,31,32,63`, showing both halves of the 64-bit domain. Integration role is operand-range coverage for a small vendor instruction.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-cmo-fail.s`
Purpose: negative syntax/operand test for T-Head cache-management instructions. It passes disallowed explicit operands to zero-operand forms and memory syntax to register-operand forms. Risk is conflating register-style and address-style cache op spellings.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-cmo.s`
Purpose: positive coverage for T-Head cache-management mnemonics. It shows which forms take no operand and which take a single register naming the cache line/address context. Integration role is custom mnemonic grammar definition.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-condmov.s`
Purpose: positive acceptance test for T-Head conditional moves `th.mveqz` and `th.mvnez`. Integration role is parser/encoder coverage for simple vendor ALU forms. Risk is low but these custom mnemonics need explicit gating.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-fmemidx-fail.s`
Purpose: negative validator test for T-Head indexed FP memory instructions. It checks wrong destination type and index-scale immediates outside the valid `0..3` domain. Integration role is vendor FP addressing validation; risk is easy to miss because the instruction family is niche.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-fmemidx.s`
Purpose: positive boundary coverage for indexed FP load/store forms with scale immediates `0` and `3`. Dependencies are FP register parsing plus custom T-Head addressing modes. Study note: minimal but sufficient to define the legal scale field.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-fmv.s`
Purpose: positive test for T-Head halfword FP move instructions between integer and FP registers. Integration role is vendor FP/int transfer support. Risk is confusion with standard `fmv` families.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-int.s`
Purpose: positive smoke test for `th.ipush` and `th.ipop`. Integration role is parser support for T-Head interrupt/context stack mnemonics. Risk is mainly extension gating.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-mac.s`
Purpose: positive coverage for T-Head multiply-accumulate instructions (`th.mula`, `th.mulah`, `th.mulaw`, `th.muls`, `th.mulsh`, `th.mulsw`). Integration role is vendor arithmetic opcode acceptance. Study note: this file is deliberately tiny because the operand shapes are uniform.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-memidx-fail.s`
Purpose: negative test for T-Head indexed/post-increment memory instructions. It covers out-of-range increment fields, disallowed zero base for post-increment variants, and invalid scale immediates on indexed forms. Risk is complex operand-layout validation.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-memidx.s`
Purpose: positive coverage for T-Head indexed and post-increment integer memory instructions across size/sign variants. Important config is the legal increment range `-16..15` for post forms and scale field `0..3` for register-indexed forms. Integration role is custom addressing grammar coverage.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-mempair-fail.s`
Purpose: negative validator test for T-Head pair load/store instructions. It checks bad register classes/overlaps, out-of-range offset and alignment fields, and illegal base/destination aliasing. Risk is pair-instruction constraints being only partially enforced.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-mempair.s`
Purpose: positive acceptance test for T-Head pair memory instructions with valid offset/scale combinations. Integration role is parser/encoder coverage for a specialized vendor load/store family. Study note: the file shows the accepted final immediate domains: last field `4` for double-pair and `3` for word-pair forms.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-sync-fail.s`
Purpose: negative syntax test for T-Head sync/cache fence instructions. It gives missing operands to `th.sfence.vmas` and extra operands to zero-operand sync forms. Risk is operand-count leniency on fence-like vendor instructions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-sync.s`
Purpose: positive T-Head synchronization instruction coverage. Important distinction: `th.sfence.vmas` takes two registers, while `th.sync*` forms take none. Integration role is custom control-instruction grammar.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vdot.s`
Purpose: positive test for T-Head vector dot/multiply-accumulate instructions. It covers masked and unmasked `vv` and `vx` variants across signed/unsigned combinations. Integration role is vendor vector parser coverage; risk is mask-operand placement and dest/source ordering.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector-csr.s`
Purpose: tests T-Head-prefixed vector CSR names in `csrr/csrw`. Important detail: it intentionally writes to `th.vl`, `th.vtype`, and `th.vlenb`, commented as read-only, so assembler acceptance is about CSR naming/encoding rather than privilege policy. Integration role is CSR alias table coverage for vendor-prefixed names.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector-zvamo.s`
Purpose: positive coverage for T-Head vector AMO instructions, including both value-returning and `x0` discard destinations, word/doubleword widths, and masked/unmasked forms. Dependencies are vector operand parsing plus memory operand and mask handling. Risk is unusual operand ordering and masking syntax.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector.s`
Purpose: extremely broad acceptance corpus for the T-Head vector ISA, mirroring much of the standard vector grammar but with `th.`-prefixed mnemonics and T-Head-specific configuration like `th.vsetvli ... d4`. It covers vector loads/stores, segmented and fault-only-first forms, integer and FP arithmetic, masks, reductions, moves, slides, gathers, conversions, and aliases. Integration role is the main vendor-vector parser/encoder lockfile; risk is very high because nearly every operand shape and mask form appears. Study note: compare to `vector-insns.s` to see which behaviors are standard vs T-Head-specific naming and operand rules.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-ventana-condops.s`
Purpose: positive acceptance test for Ventana conditional-mask operations `vt.maskc` and `vt.maskcn`. Integration role is vendor-extension opcode support. Risk is low but these mnemonics must remain isolated from base opcode namespaces.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zabha.s`
Purpose: positive sweep for byte/halfword AMO instructions from Zabha, across plain, `.aq`, `.rl`, and `.aqrl` orderings. Important symbols are the full matrix of AMO arithmetic/logical ops plus `amocas.{b,h}`. Integration role is extension opcode availability and acquire/release suffix parsing; risk is suffix handling or width-specific opcode selection.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zacas-fail.s`
Purpose: negative validator test for Zacas doubleword/quadword CAS register-pair constraints. The comment says `rd and rs2 must be even`, and every case violates that. Integration role is pair-register constraint enforcement; risk is accepting misaligned register pairs that would break encoding semantics.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zacas.s`
Purpose: positive coverage for `amocas.{w,d,q}` with optional zero offset spelling and memory-order suffixes. RV64 gating controls quadword cases. Integration role is CAS extension support and syntax variants (`0(a0)` vs `(a0)`); study note: paired with the fail file for pair-register legality.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zawrs.s`
Purpose: positive acceptance test for wait-on-reservation-set hints `wrs.nto` and `wrs.sto`. Integration role is extension mnemonic support. Risk is small but these instructions are ABI/tooling relevant because they map to specific encodings.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zbkb-32.s`
Purpose: positive coverage for Zbkb bit-manip instructions on 32-bit targets. Important forms include rotates, boolean-negate ops, packing, byte-reverse, and `zip/unzip`. Integration role is subextension opcode availability; risk is mixing 32-bit and RV64-only variants.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zbkb-64.s`
Purpose: RV64 companion for Zbkb, adding `rorw/rolw/roriw` and `packw` while omitting `zip/unzip`. Integration role is XLEN-specific subextension validation. Study note: direct comparison to the 32-bit file reveals which instructions are width-dependent.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zbkc.s`
Purpose: minimal positive test for carry-less multiply instructions `clmul` and `clmulh`. Integration role is Zbkc opcode availability. Risk is low but important because these mnemonics are shared with crypto-oriented extension groupings.
