## `sources/llvm-project/llvm/test/MC/AArch64/neon-uxtl.s`
Purpose: positive MC test for AArch64 NEON aliases `uxtl`/`uxtl2`, verifying the assembler accepts documented syntax and lowers it to `ushll`/`ushll2` with `#0`.
Important symbols/configuration: `-triple=aarch64-none-linux-gnu`, `-mattr=+neon`, `-show-encoding`; key aliases are `uxtl v0.*` and `uxtl2 v0.*`.
Dependencies/integration: depends on LLVM AArch64 alias parsing, encoding tables, and FileCheck byte-exact encodings.
Risks/study notes: this only covers the zero-shift alias form and selected lane widths; regressions in alias printing/parsing could pass other tests but fail here.

## `sources/llvm-project/llvm/test/MC/AArch64/no-fp-errors.s`
Purpose: negative diagnostic matrix for AArch64 when `fp-armv8` is disabled, plus some NEON-only cases.
Important symbols/configuration: `not llvm-mc -triple aarch64-none-eabi -mattr=-fp-armv8`; uses `--implicit-check-not error` so only expected diagnostics should appear.
Dependencies/integration: exercises feature gating across scalar FP loads/stores, vector register accesses, `fmov`, FP sysregs (`FPCR`/`FPSR`), NEON ops, fullfp16+NEON ops, and alias forms like `uxtl.8h`.
Risks/study notes: broad surface-area regression net; it intentionally checks column positions and requirement strings (`fp-armv8`, `neon`, `fullfp16 neon`), so wording changes in diagnostics will break it.

## `sources/llvm-project/llvm/test/MC/AArch64/nofp-crypto-diagnostic.s`
Purpose: verifies crypto-related instructions still reject correctly when FP is disabled, even if `+neon,+crypto` are enabled.
Important symbols/configuration: `-mattr=+neon,+crypto,-fp-armv8`; tested instruction is `sha1h s0, s1`.
Dependencies/integration: checks the feature dependency model for SHA instructions, specifically that `sha1h` reports `instruction requires: sha2`.
Risks/study notes: tiny but targeted; useful for catching accidental coupling/decoupling between crypto and FP/NEON feature predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/noneon-diagnostics.s`
Purpose: negative test ensuring NEON floating multiply-add/subtract instructions are rejected when `-neon`.
Important symbols/configuration: `not llvm-mc -mattr=-neon`; tests both standard and dotted alias syntax (`fmls.4s`).
Dependencies/integration: covers parser acceptance up to feature validation, and verifies consistent diagnostic formatting for repeated failures.
Risks/study notes: only samples `fmla`/`fmls`; if alias coverage expands elsewhere, this file will not catch it.

## `sources/llvm-project/llvm/test/MC/AArch64/optional-hash.s`
Purpose: regression test for optional `#` parsing in immediates (`PR18929`) across scalar, FP, and vector compare syntax.
Important symbols/configuration: assembles to object then disassembles with `llvm-objdump --no-print-imm-hex`; examples omit `#` in `cmp`, `fmov`, `fcmp`, `cmgt`, `fcmeq`.
Dependencies/integration: exercises printer/parser round-trip normalization, where disassembly reintroduces canonical `#`/immediate formatting.
Risks/study notes: focused on accepted syntactic sugar, not encoding edge cases.

## `sources/llvm-project/llvm/test/MC/AArch64/patchinst.s`
Purpose: validates relocation ordering around `.reloc` with `R_AARCH64_PATCHINST`.
Important symbols/configuration: emits two branches plus two manual `.reloc` directives; checks that `R_AARCH64_PATCHINST` follows `R_AARCH64_JUMP26`.
Dependencies/integration: targets ELF relocation emission/order in MC object writer, not instruction encoding.
Risks/study notes: ordering-sensitive; useful because relocation consumers may depend on stable sequencing.

## `sources/llvm-project/llvm/test/MC/AArch64/prfum.s`
Purpose: verifies `prfm` falls back to unscaled `prfum` for negative or unaligned offsets, while aligned scaled offsets remain `prfm`.
Important symbols/configuration: multiple RUN lines cover direct assembly, objdump round-trip, and re-encode-after-disassemble flow.
Dependencies/integration: hits parser alias selection, instruction printer canonicalization, and encoding differences between unscaled/scaled prefetch forms.
Risks/study notes: the boundary cases are the real value here: `-256`, `-1`, `#1`, `#255`, `#256`.

## `sources/llvm-project/llvm/test/MC/AArch64/ras-extension.s`
Purpose: positive test for the RAS extension instruction/sysreg set.
Important symbols/configuration: accepted under `-mattr=+ras`, several CPUs, and `+v8r`; covers `esb`, `msr`/`mrs` for `ERRSELR_EL1`, `ERX*`, `DISR_EL1`, `VDISR_EL2`, `VSESR_EL2`, `ERRIDR_EL1`, `ERXFR_EL1`.
Dependencies/integration: exercises feature-enabled system register tables and instruction encodings across multiple CPU feature bundles.
Risks/study notes: good reference for which RAS registers are read/write vs read-only in LLVM’s AArch64 tables.

## `sources/llvm-project/llvm/test/MC/AArch64/reloc-directive-err.s`
Purpose: negative test for unknown relocation names in `.reloc`.
Important symbols/configuration: text-mode assembly should print `.reloc` verbatim, object emission should fail on `R_INVALID`.
Dependencies/integration: checks both parser preservation and object-writer validation paths.
Risks/study notes: diagnostic column accuracy matters; this distinguishes syntax acceptance from semantic relocation-name lookup.

## `sources/llvm-project/llvm/test/MC/AArch64/reloc-directive.s`
Purpose: coverage test for valid `.reloc` forms on AArch64, including symbol, section, addend, named relocation, and BFD aliases.
Important symbols/configuration: uses `.text` and `.data`, symbol `foo`, relocation names `R_AARCH64_NONE/ABS64/TLSDESC/IRELATIVE` and `BFD_RELOC_*`.
Dependencies/integration: verifies assembly printing and actual ELF relocation records via `llvm-readobj -r`.
Risks/study notes: useful map between GNU/BFD spellings and final AArch64 relocation kinds.

## `sources/llvm-project/llvm/test/MC/AArch64/rprfm.s`
Purpose: exhaustive encoding/disassembly test for `rprfm`, including alias overlap with `prfm`.
Important symbols/configuration: enumerates immediate values `#0`..`#63` and all addressing-form aliases via `prfm #24..#31, [...]`.
Dependencies/integration: stresses decode preference rules: assembly may accept `prfm` aliases, but disassembly must prefer `rprfm`.
Risks/study notes: large table-driven test; best study value is the mapping between addressing mode bits and printed `rprfm` immediate class names (`pldkeep`, `pstkeep`, `pldstrm`, `pststrm`).

## `sources/llvm-project/llvm/test/MC/AArch64/seh-large-func-multi-epilog.s`
Purpose: Windows AArch64 SEH test for a very large function split into fragments, with multiple epilog scopes in both the first and later fragments.
Important symbols/configuration: `-triple aarch64-pc-win32`; function `multi_epilog`; uses `.seh_*` directives, huge `.rept 300000`, and checks `.xdata`, `.pdata`, relocations, and decoded unwind bytecode.
Dependencies/integration: exercises fragmenting of unwind info beyond 1 MB, epilog sharing vs non-sharing, `end_c` handling, and runtime-function record emission.
Risks/study notes: this is about unwinder metadata generation, not code execution. The main subtlety is epilogue opcode index reuse across fragments.

## `sources/llvm-project/llvm/test/MC/AArch64/seh-large-func.s`
Purpose: SEH coverage for large (>1 MB) Win64 ARM64 functions, including fragmented runtime function records and packed epilog cases.
Important symbols/configuration: two functions, `a` and `b`, with large `.rept` bodies; checks `.pdata` fragmentation labels like `$L.text_1`.
Dependencies/integration: validates unwind fragmentation, packed epilog encoding, and relocation emission for `.pdata`/`.xdata`.
Risks/study notes: key behavior is that one source function can produce multiple runtime-function entries when size limits are exceeded.

## `sources/llvm-project/llvm/test/MC/AArch64/seh-multi-epilog.s`
Purpose: regression test that multiple consecutive epilogues are accepted and encoded without assertions.
Important symbols/configuration: function `multi_epilog` with two adjacent `.seh_startepilogue` blocks.
Dependencies/integration: checks unwind-info builder can represent separate epilogue scopes sharing the same opcode stream.
Risks/study notes: narrow assertion-prevention test; useful for edge cases in state-machine handling.

## `sources/llvm-project/llvm/test/MC/AArch64/seh-optimize.s`
Purpose: validates optimization/remapping of generic SEH directives into more compact Windows unwind opcodes.
Important symbols/configuration: function `func` uses many save forms, `save_next`, FP setup variants, and a non-optimized FP save case called out in comments.
Dependencies/integration: tests MC’s normalization layer from source directives to encoded unwind bytecode, not just one-to-one directive emission.
Risks/study notes: comments document intentional non-optimization for `d10/d11` to avoid unwinder bugs; that is a compatibility constraint, not just an implementation detail.

## `sources/llvm-project/llvm/test/MC/AArch64/seh-packed-epilog.s`
Purpose: checks when epilogues can be packed/shared against prologue opcodes and when they cannot.
Important symbols/configuration: functions `func`, `packed2`, `nonpacked1`, `nonshared2`, `nonshared3`; verifies `EpiloguePacked` and `EpilogueOffset`.
Dependencies/integration: targets the heuristics that detect canonical reverse-epilogue structure and opcode sharing in `.xdata`.
Risks/study notes: the distinction between “packed” and “shared with prologue opcodes” is the point; mismatches at a single opcode disable sharing.

## `sources/llvm-project/llvm/test/MC/AArch64/seh-packed-unwind.s`
Purpose: comprehensive test for Windows ARM64 packed unwind-info generation and non-generation cases.
Important symbols/configuration: many small functions (`func1`..`func19`, `notpacked_func20`, `nonpacked1`..`nonpacked17`) spanning CR modes, FP/int save mixes, PAC (`pacibsp`/`autibsp`), large frames, handlers, and unsupported shapes.
Dependencies/integration: exercises the packed unwind encoder, fallback to normal `.xdata`, and compatibility restrictions for older Windows unwinders.
Risks/study notes: one of the most ABI-relevant files here. Comments document exact exclusion rules, which are effectively assembler policy.

## `sources/llvm-project/llvm/test/MC/AArch64/seh.s`
Purpose: baseline SEH directive integration test for AArch64 Windows, including classic saves plus SVE-specific unwind directives and handler records.
Important symbols/configuration: `.arch_extension sve`; functions `func`, `customfunc`, `smallFunc`, `handlerFunc`; uses `.seh_save_any_reg*`, `.seh_allocz`, `.seh_save_zreg`, `.seh_save_preg`, handler directives, and custom frame opcodes.
Dependencies/integration: validates text-to-asm round-trip, section creation (`.xdata`, `.pdata`), relocations to `__C_specific_handler`, and unwind bytecode decoding.
Risks/study notes: `smallFunc` and `handlerFunc` show that `.seh_proc` alone does not force pdata/xdata generation.

## `sources/llvm-project/llvm/test/MC/AArch64/shift_extend_op_w_symbol.s`
Purpose: parser test that symbolic constants can be used in optional shift/extend operands where allowed.
Important symbols/configuration: `.set IMM2, 2`, `.equ IMM4, 4`; valid in `uxtb/uxth/uxtw/uxtx/sxt*`; invalid undefined `IMM3` in `lsl #IMM3`.
Dependencies/integration: checks expression evaluation in operand parser and exact diagnostic on undefined/non-constant shift immediates.
Risks/study notes: useful for distinguishing expression support in shift specifiers from plain immediates elsewhere.

## `sources/llvm-project/llvm/test/MC/AArch64/single-slash.s`
Purpose: regression test that `/` inside an expression is division, not comment start.
Important symbols/configuration: `movz x0, #(32 / 2)` should print as `mov x0, #16`.
Dependencies/integration: parser tokenization and expression evaluation.
Risks/study notes: tiny lexical test; protects assembler comment grammar.

## `sources/llvm-project/llvm/test/MC/AArch64/size-directive.s`
Purpose: checks emission/printing of size-related directives and relocation-bearing data directives in an AArch64 section.
Important symbols/configuration: function symbol `aarch64_size` in custom section `.size.aarch64_size`; uses `.hword`, `.word`, `.dword`, `.xword`.
Dependencies/integration: verifies asm pretty-print normalization (`.dword` reprinted as `.xword`), object bytes, and symbol table entries.
Risks/study notes: despite filename, this is mostly about data width directives and symbol typing, not a `.size` directive expression.

## `sources/llvm-project/llvm/test/MC/AArch64/spe.s`
Purpose: positive/negative coverage for the SPE EEF system register `PMSNEVFR_EL1`.
Important symbols/configuration: enabled under `-mattr +spe-eef`; disabled under plain target or `+v8.7a`.
Dependencies/integration: validates system register table gating for `mrs`/`msr`.
Risks/study notes: checks both read and write accessibility diagnostics when the extension is absent.

## `sources/llvm-project/llvm/test/MC/AArch64/speculation-barriers.s`
Purpose: positive encoding test for speculation barrier instructions `csdb`, `ssbb`, and `pssbb`.
Important symbols/configuration: plain `llvm-mc -show-encoding`.
Dependencies/integration: straightforward instruction table/encoding coverage.
Risks/study notes: minimal file, but these are architecturally sensitive opcodes whose encodings must not drift.

## `sources/llvm-project/llvm/test/MC/AArch64/tls-add-shift.s`
Purpose: verifies TLS `add` relocations print with the implicit `lsl #12` form.
Important symbols/configuration: `#:tprel_hi12:var` and `#:dtprel_hi12:var`.
Dependencies/integration: tests relocation kind selection plus disassembly rendering of shifted add-immediates.
Risks/study notes: only covers high-12 add forms, not the full TLS relocation family.

## `sources/llvm-project/llvm/test/MC/AArch64/tls-dtprel64.s`
Purpose: verifies `%dtprel(...)` expressions in data emit `R_AARCH64_TLS_DTPREL64` relocations.
Important symbols/configuration: `.tdata` TLS section, symbol `var`, `.debug_info` section with four `.xword %dtprel(...)` references.
Dependencies/integration: covers non-text TLS relocations in debug/progbits data, including addends against symbol and section.
Risks/study notes: useful ABI example that TLS relocs are not limited to instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/tls-relocs.s`
Purpose: exhaustive AArch64 TLS relocation coverage across local-dynamic, initial-exec, local-exec, and TLS descriptor forms.
Important symbols/configuration: many relocation syntaxes: `:dtprel_*:`, `:gottprel*:`, `:tprel_*:`, `:tlsdesc*:`; local TLS symbols `local0/local1`; explicit `.tlsdesccall`.
Dependencies/integration: stresses fixup classification, final ELF relocation kinds, symbol typing (`STT_TLS`), and pretty-printed encodings.
Risks/study notes: effectively a reference catalog for AArch64 TLS relocation spellings in LLVM MC.

## `sources/llvm-project/llvm/test/MC/AArch64/trace-regs-diagnostics.s`
Purpose: negative diagnostics for read/write permissions on CoreSight trace system registers.
Important symbols/configuration: invalid `mrs` from write-only regs (`trcoslar`, `trclar`) and invalid `msr` to many read-only regs (`trcidr*`, `trcdev*`, `trcpidr*`, `trccidr*`).
Dependencies/integration: checks system register metadata for access mode and exact diagnostic placement.
Risks/study notes: large permission matrix; valuable for catching mistakes in autogenerated sysreg tables.

## `sources/llvm-project/llvm/test/MC/AArch64/trace-regs.s`
Purpose: large positive encoding test for readable and writable CoreSight trace registers.
Important symbols/configuration: hundreds of `mrs`/`msr` cases, with checks tolerant to lower/upper-case register names.
Dependencies/integration: validates sysreg name aliases, access tables, and encodings across the ETM/trace register space.
Risks/study notes: this is table-coverage more than algorithmic logic; study it as a registry inventory.

## `sources/llvm-project/llvm/test/MC/AArch64/trbe-sysreg-diag.s`
Purpose: negative test that the TRBE ID register is read-only.
Important symbols/configuration: invalid `msr TRBIDR_EL1, x0`.
Dependencies/integration: system register access permission gating for TRBE.
Risks/study notes: complements the positive TRBE file by pinning RO behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/trbe-sysreg.s`
Purpose: positive TRBE system register encoding coverage.
Important symbols/configuration: readable regs `TRBLIMITR_EL1`..`TRBIDR_EL1`; writable subset excludes `TRBIDR_EL1`.
Dependencies/integration: checks both `mrs` and `msr` encodings for the TRBE sysreg block.
Risks/study notes: good compact map of RO vs RW TRBE registers.

## `sources/llvm-project/llvm/test/MC/AArch64/udf.s`
Purpose: positive encoding test for AArch64 `udf` with boundary immediates.
Important symbols/configuration: `udf 0`, `513`, `65535`.
Dependencies/integration: instruction parser and immediate field encoding.
Risks/study notes: this defines the accepted range ceiling used by the paired negative test.

## `sources/llvm-project/llvm/test/MC/AArch64/udf_not.s`
Purpose: negative immediate-range test for `udf`.
Important symbols/configuration: invalid values `65536`, `-1`, `-768`; expected range `[0, 65535]`.
Dependencies/integration: immediate validation and stable diagnostic wording.
Risks/study notes: simple boundary guardrail.

## `sources/llvm-project/llvm/test/MC/AArch64/win-import-call-optimization.s`
Purpose: verifies emission of Windows `.impcall` metadata for import-call optimization records.
Important symbols/configuration: sections `nc_sect`, `tc_sect`, `.impcall`; callsites `.Limpcall0/.Limpcall1`; imported symbols `__imp_a`, `__imp_b`.
Dependencies/integration: ties together code-section relocations (`PAGEBASE_REL21`, `PAGEOFFSET_12L`) with the special `.impcall` info section payload format.
Risks/study notes: ABI/tooling-specific; consumers of `.impcall` depend on exact layout, not just symbol presence.

## `sources/llvm-project/llvm/test/MC/AMDGPU/accvgpr-altnames.s`
Purpose: checks alternate ACCVGPR register naming (`acc*` accepted, `a*` printed) on gfx908.
Important symbols/configuration: `v_accvgpr_read_b32`, `v_accvgpr_write_b32`, `v_mfma_f32_32x32x1f32`.
Dependencies/integration: assembler register alias parsing and canonical printer naming for MFMA/ACCVGPR instructions.
Risks/study notes: useful reminder that printed canonical names may differ from accepted source aliases.

## `sources/llvm-project/llvm/test/MC/AMDGPU/add-sub-no-carry.s`
Purpose: verifies GFX9-only no-carry integer vector add/sub/subrev instructions and expected failures on older GPUs.
Important symbols/configuration: `gfx900` positive path; `fiji`/`bonaire` negative paths; covers e32/e64 forms and literal/SGPR/VGPR operand combinations.
Dependencies/integration: instruction availability by subtarget plus operand-form legality.
Risks/study notes: comments note pre-gfx9 diagnostics are still imperfect; the test locks current behavior rather than ideal behavior.

## `sources/llvm-project/llvm/test/MC/AMDGPU/alignto_mcexpr.s`
Purpose: expression-folding test for the `alignto()` MC expression helper.
Important symbols/configuration: `.set` results for multiple `(value, 8)` cases.
Dependencies/integration: assembler constant-expression evaluator, not ISA-specific encoding.
Risks/study notes: tiny but useful for macro/meta-assembly users.

## `sources/llvm-project/llvm/test/MC/AMDGPU/amd_kernel_code_t.s`
Purpose: tests `.amd_kernel_code_t` field evaluation with symbols defined before vs after use.
Important symbols/configuration: `known` and `unknown` symbols; fields like `is_dynamic_callstack`, `wavefront_sgpr_count`, `granulated_workitem_vgpr_count`, `enable_sgpr_workgroup_id_x`.
Dependencies/integration: parser/evaluator for AMD kernel descriptor pseudo-structure in both asm printing and object bytes.
Risks/study notes: demonstrates that unresolved-at-parse-time expressions are preserved symbolically in asm output and later resolve in object emission.

## `sources/llvm-project/llvm/test/MC/AMDGPU/amdgpu-info-err.s`
Purpose: negative parser coverage for the `.amdgpu_info` block syntax.
Important symbols/configuration: missing function symbol, unknown directive, missing operands for `.amdgpu_use/.amdgpu_call/.amdgpu_indirect_call/.amdgpu_typeid`, and bad token inside a block.
Dependencies/integration: tests top-level parser control flow for the new `.amdgpu_info` mini-language.
Risks/study notes: comment explains an important parser behavior: a failing directive implicitly terminates the block because no explicit block-open state persists at top level.

## `sources/llvm-project/llvm/test/MC/AMDGPU/amdgpu-info-roundtrip.s`
Purpose: round-trip and object-emission test for `.amdgpu_info` metadata blocks and their TLV/string-table encoding.
Important symbols/configuration: functions `my_kernel`, `helper`, `addr_taken_func`, external `extern_func`; directives for flags, SGPR/VGPR/AGPR counts, private segment size, resource-use edge, call edge, indirect call, and type ID `"vi"`.
Dependencies/integration: validates `.amdgpu.info` and `.amdgpu.strtab` sections, string deduplication, and relocations to function/resource symbols.
Risks/study notes: important ABI-facing test for metadata serialization format, not just text round-trip.

## `sources/llvm-project/llvm/test/MC/AMDGPU/amdhsa-kd-kernarg-preload.s`
Purpose: verifies kernarg preload SGPRs affect the emitted HSA kernel descriptor’s granulated SGPR count.
Important symbols/configuration: target `gfx942`; `.amdhsa_user_sgpr_kernarg_preload_length 9`, `next_free_sgpr 0`, `accum_offset 4`.
Dependencies/integration: tests kernel-descriptor field derivation in `.rodata`, not instruction encoding.
Risks/study notes: the byte check is comparing against a previous incorrect encoding pattern; good regression for descriptor accounting logic.

## `sources/llvm-project/llvm/test/MC/AMDGPU/atomic-fadd-insts.s`
Purpose: encoding and validation coverage for floating-point buffer/global atomic add instructions on gfx908.
Important symbols/configuration: `buffer_atomic_add_f32`, `buffer_atomic_pk_add_f16`, `global_atomic_add_f32`, `global_atomic_pk_add_f16`; varied SGPR bases, offsets, `idxen/offen`, literals, and cache modifiers.
Dependencies/integration: tests instruction encoding plus operand-policy rules like rejecting `glc` on these forms while allowing `slc`.
Risks/study notes: mixes positive and negative cases in one file; modifier legality is as important as opcode bits here.

## `sources/llvm-project/llvm/test/MC/AMDGPU/bf16_imm-fake16.s`
Purpose: checks BF16 literal/immediate handling when `-real-true16`, including canonicalization of non-exact literals.
Important symbols/configuration: gfx1100/gfx1200, `v_dot2_bf16_bf16`, `v_dot2_f32_bf16`; tests inline literals, encoded hex literal `0x3e22`, and 32-bit literal spill forms.
Dependencies/integration: assembler literal classification for fake-16 mode and printer canonicalization to BF16-meaningful values.
Risks/study notes: the `0.15915494` cases show semantic rounding to representable BF16 inline constants.

## `sources/llvm-project/llvm/test/MC/AMDGPU/bf16_imm.s`
Purpose: same BF16 immediate coverage as above, but under `+real-true16` with low-half register notation (`v2.l`).
Important symbols/configuration: uses `.l` subregister syntax on BF16 destination/accumulator operands.
Dependencies/integration: tests interaction between true16 register parsing and BF16 literal encoding/printing.
Risks/study notes: compare against the fake16 file to see what changes are syntax-level (`.l`) versus constant-handling behavior (mostly unchanged).

## `sources/llvm-project/llvm/test/MC/AMDGPU/branch-comment.s`
Purpose: checks how `llvm-objdump` annotates AMDGPU branch targets when symbols are stripped or preserved.
Important symbols/configuration: symbol `keep_symbol`, anonymous loops with/without surviving labels, direct numeric branch immediates.
Dependencies/integration: disassembler symbolization and branch comment formatting after `llvm-objcopy -S -K keep_symbol`.
Risks/study notes: comments note current branch-immediate limitations; this test captures current display behavior, not ideal assembler semantics.

## `sources/llvm-project/llvm/test/MC/AMDGPU/buf-fmt-d16-packed.s`
Purpose: verifies packed-D16 buffer/tbuffer format operand expectations on gfx810/gfx900 and rejection on fiji.
Important symbols/configuration: packed forms use shorter VGPR destination/source groups for `xy/xyz/xyzw`.
Dependencies/integration: subtarget-dependent operand-width interpretation for D16 packed data formats.
Risks/study notes: paired with the unpacked file; together they define the architecture split in register-count expectations.

## `sources/llvm-project/llvm/test/MC/AMDGPU/buf-fmt-d16-unpacked.s`
Purpose: verifies unpacked-D16 buffer/tbuffer format operand expectations on fiji and rejection on packed-D16 targets.
Important symbols/configuration: `xy/xyz/xyzw` forms require `v[1:2]`, `v[1:3]`, `v[1:4]` rather than compressed packed groupings.
Dependencies/integration: same instruction mnemonics as the packed file, but different operand arity rules by GPU generation.
Risks/study notes: best read side-by-side with the packed variant.

## `sources/llvm-project/llvm/test/MC/AMDGPU/buffer-op-swz-operand.s`
Purpose: `--show-inst` structural test for gfx11 buffer/tbuffer ops, including the swizzled/format operand layout in MCInst operands.
Important symbols/configuration: `buffer_load_dwordx4`, `buffer_store_dword`, `tbuffer_load_format_xyzw`, `tbuffer_store_d16_format_x`; checks raw MCOperand sequence.
Dependencies/integration: tests autogenerated asm parser output shape, not just textual encoding.
Risks/study notes: especially useful if changing operand ordering in TableGen or parser generators.

## `sources/llvm-project/llvm/test/MC/AMDGPU/buffer_wbinv1l_vol_vi.s`
Purpose: positive encoding test for `buffer_wbinvl1_vol` on VI (`tonga`).
Important symbols/configuration: single instruction, single encoding.
Dependencies/integration: instruction availability/encoding on VI-class GPUs.
Risks/study notes: minimal regression sentinel.

## `sources/llvm-project/llvm/test/MC/AMDGPU/cfi_reloc.s`
Purpose: verifies CFI-generated relocations in `.eh_frame` and `.debug_frame` for AMDGPU.
Important symbols/configuration: `.cfi_sections .debug_frame, .eh_frame` around `kernel`.
Dependencies/integration: object-writer relocation kind selection differs by section: `R_AMDGPU_REL32` for `.eh_frame`, `R_AMDGPU_ABS64` for `.debug_frame`.
Risks/study notes: ABI/tooling relevant for debugger/unwinder consumers rather than codegen proper.

## `sources/llvm-project/llvm/test/MC/AMDGPU/cpol-err.s`
Purpose: negative coverage for cache policy (`cpol`) and related modifier validation on gfx900.
Important symbols/configuration: invalid `cpol:2`, unsupported `dlc`, forbidden `glc` on some atomics, duplicate `glc/noglc`, and invalid SMEM cache-policy combos.
Dependencies/integration: parser and semantic validation of cache modifiers across scratch/global/SMEM instruction classes.
Risks/study notes: this is policy-heavy; modifier legality varies by instruction family and GPU.

## `sources/llvm-project/llvm/test/MC/AMDGPU/data.s`
Purpose: disassembler fallback test that unknown opcodes print as `.long`, and trailing non-word-aligned bytes as `.byte`.
Important symbols/configuration: intentionally injects `0xabadc0de`/`d1`..`d4` plus `0x0a 0x0b 0x0c`.
Dependencies/integration: object disassembly heuristics in `llvm-objdump`, not assembler parsing.
Risks/study notes: important for robust disassembly of corrupted or future ISA blobs without mis-decoding garbage.
