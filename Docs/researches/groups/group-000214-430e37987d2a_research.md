## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-sve2.s`
Large negative SVE2/SME parser test: it enumerates invalid register classes, predicates, lane indices, immediates, `movprfx` combinations, memory forms, and malformed register lists. It depends on GAS’s AArch64 SVE2 operand validators and is a broad regression net, but maintenance is brittle because intent is encoded mostly by examples rather than per-case comments.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-sysp-tlbip-optional.s`
Focused negative test for system instruction parsing under `.arch armv9.4-a+d128`; it checks `tlbip vale3nxs` is rejected when no explicit GPR is present. The inline comment is the key study note: this exercises the `F_HASXT` rule that forbids silently using `xzr`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal.s`
Core AArch64 “reject these” suite covering bad qualifiers, illegal aliases, malformed addressing, wrong system-register usage, invalid immediate ranges, deprecated list forms, and pseudo-instruction edge cases. Macros like `ldst2_reg_list_post_imm_reg_64` and `ldnstn_reg_list` generate many structurally similar failures, making this file central to assembler diagnostics but somewhat hard to localize when a single rule changes.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ilp32-basic.s`
Small positive ILP32 relocation/ABI test for `adrp`, `:lo12:`, GOT forms, and 32-bit value movement via `mov w0, w4`. It depends on ILP32 AArch64 relocation handling and is a good study note for how GAS should mix 64-bit address materialization with 32-bit data operations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/inst-directive.s`
Minimal `.inst` directive test emitting raw instruction words, including a comma-separated multiword form. Its integration role is to validate direct opcode injection and disassembler round-tripping; risk is low because coverage is intentionally tiny.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/int-insns.s`
Positive integer-instruction smoke test covering shifts, `extr`, condition-code aliases, literal loads, branches, `movz`, logical immediates, and label syntax. The `.if 0` block preserves known-invalid variants for reference, so the visible active code mainly guards basic parser/encoder behavior.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ite1.s`
Feature test for the `+ite` option: it exercises `trcit` plus related `mrs/msr` accesses to trace control registers. Dependency is the architecture-extension gating for those mnemonics; study note: the file is intentionally narrow and extension-specific.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldr_1.s`
One-line literal/addressing edge-case test: `ldr x1, bar + 0x100000`. It isolates expression folding and relocation selection for large symbol-relative offsets, useful as a minimal reproducer.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldraa-ldrab-no-offset.s`
Positive syntax test for pointer-authenticated loads with implicit and explicit zero pre-index offsets. It verifies GAS accepts `[x0]!` and `[x0, #0]!` equivalently for `ldraa/ldrab`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-exclusive.s`
Table-driven positive suite for exclusive load/store instructions, using macros like `LR32`, `SR64`, `LP32`, and `SP64` to cover 32/64-bit scalar and pair forms. It depends on AArch64 exclusive-memory operand rules and serves as a compact encoding matrix.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-extend-general.s`
Positive coverage for general load/store register-offset forms using `uxtw`, `sxtw`, `lsl`, and `sxtx` with byte/halfword/sign-extending variants. The file’s value is operand-shape coverage, especially SP/ZR handling and shift-amount legality.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-rcpc.s`
Small positive test for ARMv8.3 RCpc load-acquire instructions (`ldaprb`, `ldaprh`, `ldapr`) generated through `LR32/LR64` macros. It primarily guards extension-specific parser/encoder support.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-reg-imm-post-ind.s`
Positive matrix for post-indexed scalar and FP/SIMD load/store forms, generated over a range of signed immediates. The macros keep coverage dense; study note: the chosen immediates exercise field bounds and common scaling cases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-reg-imm-pre-ind.s`
Companion to the post-index file, but for pre-indexed addressing via `[sp, #imm]!`. It validates the same opcode families against writeback syntax and signed-immediate boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-reg-pair.s`
Comprehensive positive test for pair load/store encodings across offset, post-index, pre-index, and non-allocating pair variants. Macros scale imm7 by element size, so this file is especially useful for studying pair-address immediate semantics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-reg-reg-offset.s`
Positive FP/SIMD register-offset test for `uxtw`, `lsl`, `sxtw`, and `sxtx`, including the default no-shift `lsl` spelling and `xzr/wzr` index cases. Integration-wise it stresses address-mode normalization more than opcode diversity.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-reg-uns-imm.s`
Positive load/store unsigned-immediate suite, including negative/unscaled-looking offsets that GAS may normalize to `LDUR/STUR` forms. The comments are the main study value: they document GAS’s programmer-friendly behavior versus strict architectural syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-reg-unscaled-imm.s`
Positive unscaled-immediate companion using explicit `LDUR/STUR` mnemonics over core and FP/SIMD registers. It isolates unscaled-offset parsing without depending on GAS’s friendly `LDR/STR` rewriting.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldst-unpriv.s`
Positive coverage for unprivileged load/store forms like `sttr*` and `ldtr*`, including SP base, ZR destinations where allowed, and negative offsets. It primarily exercises less-common addressing/extension combinations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/legacy_reg_names.s`
Compatibility test for legacy register spellings such as `r0.w` alongside vector element syntax. It protects parser support for old aliases; risk is that such compatibility code is easy to break during cleanup.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/litpool.s`
Literal-pool regression for large 128-bit constants loaded into `q` registers with `ldr =imm`. The file is a direct study note for PR 16688: bignum pool emission must preserve full constant width.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lor.s`
Positive LOR-extension test for `stllr*` and `ldlar*`, optionally guarded by `.arch_extension lor`. It checks extension gating plus core/SP base acceptance across byte/halfword/word/dword forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ls64-invalid.s`
Negative test for the LS64 extension’s register-number restrictions: `ld64b/st64b` require even `Xt <= 22`, and `st64bv/st64bv0` constrain operand pairing. It is a pure validator test and good for studying architectural register-class limits.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ls64.s`
Positive LS64 coverage for all legal even registers plus the associated `accdata_el1` system register. `.arch armv8-a+ls64` is the critical configuration knob; this file complements the invalid suite cleanly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lscp.s`
Positive syntax test for load-acquire/store-release pair instructions `ldap`, `ldapp`, and `stlp`. It focuses on allowed `xzr`/`sp` combinations rather than large encoding coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lse-atomic.s`
Macro-heavy positive matrix for LSE atomics: `cas`, `swp`, `casp`, `ld*`, and `st*` families with acquire/release suffixes and byte/halfword/word/dword widths. Its integration role is broad opcode-table coverage; study note: `format_0/1/2/3` reveal the operand-shape taxonomy.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lse128-atomic.s`
Compact positive suite for LSE128 atomics `ldclrp`, `ldsetp`, and `swpp` over acquire/release suffixes. It is a focused extension test with little parser ambiguity.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lsfe-bad.s`
Negative test for LSFE floating-point atomic mnemonics using mismatched register classes and illegal operand counts. It isolates diagnostic rules for the newer FP atomic instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lsfe.s`
Positive LSFE matrix for `ldf*`, `ldbf*`, `stf*`, and `stbf*` operations across half/single/double precision and optional acquire/release suffixes. The nested `.irp` structure makes the file a concise opcode catalog.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lsui-bad.s`
Negative suite for LSUI instructions such as `sttxr`, `stltxr`, `caspt`, `ldtnp`, `ldtp`, and `sttp`. It tests register overlap, wrong widths, invalid offsets, and illegal writeback forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/lsui.s`
Positive counterpart for LSUI, covering transactional/temporal loads, stores, compare-and-swap pairs, pair transfers, and swap/add/clear/set variants with many legal `zr/sp` combinations. This is a broad extension acceptance test with dense operand-shape coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapmisc.s`
Mapping-symbol stress test that alternates instructions with strings, floats, fills, padding, and `incbin` inside `.text`. It depends on GAS’s code-vs-data classification logic; study note: the content variety is the whole point.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping.s`
Simple mapping-symbol test across `.text`, `.data`, and an executable custom section. It checks that code/data region transitions and multiple globals don’t confuse automatic mapping emission.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping2.s`
Another mapping-symbol edge case: function size ends before more text bytes (`nop`) appear later in the same section. It probes how symbol boundaries interact with mapping markers.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping3.s`
Tiny mixed-content `.text` test with raw data (`.word 0`) preceding `nop`. It is useful as a minimal reproducer for “data inside text” mapping behavior.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping4.s`
Section-switching mapping test: code in `.text`, data in `.data`, then back to `.text`. The important behavior is correct restart of code mapping after returning from data.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping_5.s`
Mixed `.text` payload with `nop`, `.long`, alignment, and `.word`; it likely targets mapping-symbol generation around alignment boundaries. Study note: the aligned trailing word is the interesting bit.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping_6.s`
Variant of `mapping_5.s` that inserts a single `.byte` before alignment. It helps catch off-by-one or alignment-sensitive mapping bugs.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mec-invalid.s`
Negative MEC test under `.arch armv9.2-a`, checking that `mecidr_el2` is read-only and rejects `msr`. This is a very targeted system-register access validation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mec.s`
Positive MEC coverage for readable/writable system registers and cache maintenance ops `dc cipae`/`dc cigdpae`. It integrates extension gating, register-name tables, and system-op encodings.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mlbi-1.s`
Positive `mlbi` test using `.irp` to cover no-operand and register-operand forms. It is mainly about operand-arity validation for different `mlbi` op names.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mlbi-invalid-1.s`
Negative companion to `mlbi-1.s`: it swaps which ops require a register and which must not have one. The file’s value is precise arity checking.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops.s`
Large positive MOPS test, with `.req` aliases (`dest`, `src`, `len`, `data`) and macros generating `cpy*`/`set*` PME sequences across suffix families and architecture combinations. It is a strong study file for MOPS syntax and extension interaction with `memtag`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_go.s`
Positive test for the newer `+mops-go` extension, generating `setgo*` PME triplets with two writeback operands. It is narrow but important because operand syntax differs from classic MOPS.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_go_invalid.s`
Negative feature-gating and sequencing test for `setgo*`: first under plain `armv9.6-a`, then under `+mops-go` with intentionally broken sequence structure. It checks both unsupported-instruction errors and sequence-analysis warnings.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_go_invalid_2.s`
Negative operand validator for `setgo*`, covering identical operands, non-64-bit registers, `xsp`, and missing writeback on either operand. It documents the strict writeback/register-class contract of the ISA.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_go_invalid_3.s`
Negative warning-oriented test where `setgop/setgom/setgoe` sequences use mismatched operands across steps. The integration role is not encoding but sequence-consistency diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_invalid.s`
Extensive negative MOPS suite for malformed operand syntax, wrong register classes, illegal aliasing of operands, and feature misuse across `.arch` changes. It is dense but highly valuable because MOPS parsing has many nonstandard writeback operands.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_invalid_2.s`
Negative/diagnostic MOPS sequence test mixed with SVE instructions and section switches. It checks operand consistency across PME triplets, that unrelated instructions/section breaks terminate sequences, and that `movprfx` interaction is diagnosed correctly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mov-wide.s`
Positive scalar immediate test for `movn`, `movz`, `movk`, and `mov` aliases over edge immediates and both 32/64-bit destinations including `wzr/xzr`. It mainly guards constant-splitting and alias selection rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mov.s`
Positive alias test for `mov` forms involving `sp/wsp`, immediates, vector-element extraction, local symbols (`$$5`), and a raw `.inst` ORR encoding. Study note: the comments explain when GAS should choose `ADD` vs `ORR` behind the alias.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/movi.s`
Heavy positive coverage for AdvSIMD `movi`, generated recursively across huge immediate spaces and shift variants (`LSL`, `MSL`). It is important for immediate-encoding logic, but the macro recursion makes failures hard to triage without narrowing the generated case.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/movw_label.s`
Negative-ish label/register confusion test for `movk` relocation syntax, feeding registers and register-looking expressions where a label/expression is expected. It isolates parser robustness around `#:abs_g0_nc:` operands.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mpam-bad.s`
Minimal negative MPAM test ensuring read-only `mpamidr_el1` rejects `msr`. It is a single-rule system-register access check.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mpam.s`
Positive MPAM system-register suite covering `mpam*`, `mpamhcr_el2`, `mpamidr_el1`, and `mpamvpm*` registers. It mainly validates name-table coverage and read/write permissions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/msr.s`
Core system-register smoke test for `msr/mrs`, including immediate forms (`daifset`, `daifclr`, `spsel`) and named EL registers. It exercises both immediate-range parsing and symbolic sysreg lookup.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mte_tagged_stack.s`
CFI-focused test for `.cfi_mte_tagged_frame` in a normal prologue/epilogue context. It integrates DWARF CFI emission with AArch64 MTE-specific frame metadata; risk is mostly assembler/debug-info coupling.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mtetc.s`
Small positive test for MemTag-related data-cache operations `dc gbva` and `dc zgbva` with `x0/xzr`. It is a name/encoding acceptance check.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-fp-cvt-int.s`
Large macro-generated AdvSIMD/AdvSISD conversion suite spanning FP<->int and FP<->fixed-point forms over `fbits=0..64`. The key symbols are `do_cvt` and `fcvts_with_fbits_wrapper`; the file is excellent for study, but deep macro expansion can obscure the exact failing variant.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-frint.s`
Compact positive generator for all AdvSIMD `frint{N,A,P,M,X,Z,I}` vector forms over `2S`, `4S`, and `2D`. It is straightforward opcode-table coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-ins.s`
Positive test for `ins`/`mov` element insertion and lane-to-lane moves across byte/halfword/word/dword shapes. Macros iterate many register/lane combinations, making this an operand-shape regression suite more than a semantics test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-not.s`
Simple alias test proving `not` and `mvn` map correctly for `8b` and `16b` vectors across all registers. It is tiny but valuable for alias/disassembly consistency.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-vfp-reglist-post.s`
Broad positive suite for NEON/VFP register-list syntax with post-index immediate and register offsets, including replicate and indexed-element forms. The many macros mirror the structure of architectural list forms and make this a good syntax reference.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-vfp-reglist.s`
Base positive test for NEON register-list syntax without post-indexing, covering single/multiple, element, and replicate forms. It complements the post-index file by isolating raw list parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/nop-asm.s`
Minimal smoke test that `nop` assembles. Its integration role is mainly sanity checking and baseline disassembly behavior.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/occmo-memtag.s`
Positive test for MemTag OCCMO cache ops `cgdvaoc` and `cigdvaoc`. It is another system-op name-table check with both `x0` and `xzr`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/occmo.s`
Positive non-MemTag OCCMO test for `dc cvaoc` and `dc civaoc`. Functionally similar to the prior file but for the base operation names.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/opt-invalid.s`
One-line negative parser test: `.arch armv8-a+s` should reject an invalid extension spelling. It isolates architecture-option parsing rather than instruction encoding.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/optional.s`
Positive test for instructions with optional operands (`dcps*`, `ret`, `clrex`, `sys`) and the optional leading `#` in symbolic load/store offsets. This file is useful for understanding GAS’s accepted surface syntax beyond the strict preferred form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/org-neg.s`
Minimal negative location-counter test: `.= -1` before `ret`. It guards error handling for invalid absolute section positions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/original-missing-misc.s`
Miscellaneous positive coverage added to catch prior gaps: `addp`, `smulh/umulh`, `prfum`, logical-immediate `eor`, and some raw `.inst` encodings. It is a “fill the holes” file, so organization is loose by design.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pac-feat.s`
Positive pointer-authentication test under `.arch armv8-a+pauth`, covering basic auth/sign instructions, combined branch/return forms, and `ldraa/ldrab`. It validates extension gating explicitly rather than relying on target defaults.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pac.s`
Same PAC instruction coverage as `pac-feat.s` but without explicit `.arch` setup in the visible code. Its role is likely default-target acceptance and encoder coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pac_ab_key.s`
CFI/PAC frame-annotation test distinguishing A-key (`paciasp`) and B-key (`pacibsp`) usage via `.cfi_b_key_frame` and `.cfi_negate_ra_state`. It ties instruction emission to unwind metadata, which is the main integration risk.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pac_compat_cfi_window_save.s`
Compatibility test that `.cfi_window_save` on AArch64 behaves like `.cfi_negate_ra_state` in a PAC prologue. This guards backward-compatible assembler semantics for older source.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pac_negate_ra_state.s`
Direct CFI test for `.cfi_negate_ra_state` with `paciasp`. It is a minimal unwind-metadata regression file.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pan.s`
Positive PAN extension test with optional `.arch_extension pan/nopan`, supporting both immediate and register `msr pan` plus `mrs`. The `.ifdef ERROR` block shows how the same source can be used to test invalid immediates too.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pcdphint-bad.s`
Negative hint/prefetch parser test for malformed `stshh`/`prfm`/`prfum` operands and unsupported `ir` forms. It isolates diagnostic behavior for hint mnemonic aliases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/plbi-1.s`
Positive `plbi` operand-arity test, split between ops that take no register and ops that accept `x0/xzr`, plus `nxs` suffix variants. It is analogous to the `mlbi` tests but broader.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/plbi-invalid-1.s`
Negative arity companion to `plbi-1.s`, intentionally using missing or extra registers for the wrong op groups. This is precise validator coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/plbi-invalid-2.s`
Bulk negative enumeration of plain `plbi` op names without required register operands. It is intentionally repetitive to lock in operand-count rules per mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/plbi-invalid-3.s`
Negative test for invalid `nxs`-suffixed `plbi` forms on opcodes where the suffix should not be accepted. It isolates suffix legality independently from register arity.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/poe2-invalid-1.s`
Negative test for `tchangef/tchangeb` syntax, register/immediate ranges, comma placement, and the optional `nb` modifier. It is useful for studying the new instruction grammar because the illegal cases expose the parser contract clearly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/poe2.s`
Positive `tchangef/tchangeb` coverage for register and immediate forms with case-insensitive `nb` modifier spellings. It primarily validates accepted grammar rather than many encodings.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pr19721.s`
Regression for instruction printing/aliasing around `mov` versus shifted `orr`, including cases with zero shifts and special registers. The study note is the comments naming exact encoding fields that previously decoded awkwardly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pr20364.s`
Macro-based regression enforcing exception-vector size constraints with `.if (. - since) > ... .error`. It is less about AArch64 opcodes and more about assembler expression handling in realistic firmware-style layout code.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pr22529.s`
Small regression for `udot` operand-shape validation across mismatched lane sizes. It isolates a specific assembler acceptance bug with three examples.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pr27217.s`
Regression around `.set` symbols and `adrp/add :lo12:` expressions, including references to `.` and relative arithmetic. It tests expression classification between symbol constants and location-counter-relative relocations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pr27904.s`
Single-instruction regression: `ldr q24, [x23, :dtprel_lo12_nc:sym]`. It isolates TLS relocation parsing on a SIMD load form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pr29519.s`
Parser regression mixing `.req/.unreq`, `.cpu`, `.arch`, `.arch_extension`, and `.word` on single lines with semicolons. It mainly tests directive tokenization and statement separation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/predres.s`
Feature test for `+predres` instructions `cfp`, `dvp`, and `cpp` using `rctx`. It is extension-gating coverage with minimal syntax complexity.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/predres2.s`
Feature test for `+predres2`, adding `cosp` while keeping `cfp`. Its role is to distinguish the second extension level from the first.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/programmer-friendly.s`
Positive test of GAS-only friendly syntax such as `ldrsw =imm`, `ccmp ... NzCv`, widened `uxt*` destinations, nonpreferred register-extension spellings, and literal-pool conveniences. The comments are the main study value because they distinguish architectural syntax from assembler affordances.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rcpc2.s`
Macro-generated positive RCpc2 suite for `stlur*`, `ldapur*`, and related unscaled acquire/release forms across widths and offsets. It is broad address-mode coverage with a deliberately generic instruction printer.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rcpc3-fail.s`
Negative RCpc3 suite checking bad addressing modes, wrong operand classes, invalid writeback amounts, register overlap, and illegal base registers for `ldiapp`, `stilp`, `ldapr`, and `stlr`. It is a dense validator file and a strong study reference for the extension’s strict operand rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rcpc3-fp-fail.s`
Negative FP-oriented RCpc3 test for `stl1`, `ldap1`, `ldapur`, and `stlur`, focusing on lane bounds and signed unscaled offset ranges. It isolates the FP/vector-specific variants of the same rule set.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rcpc3-fp.s`
Positive FP/vector RCpc3 coverage for `ldap1`, `stl1`, `ldapur`, and `stlur`. It is a concise acceptance matrix for legal lanes and unscaled offsets.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rcpc3.s`
Positive RCpc3 scalar suite covering no-writeback and writeback forms, SP/ZR use, and intentional register overlap cases that are architecturally allowed without writeback. The embedded comments are important because they explain why some overlaps are valid.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rdma.s`
Positive RDMA extension test for `sqrdmlah`/`sqrdmlsh` in vector, scalar, and indexed-lane forms, optionally gated by `.arch_extension rdma`. The macros expose the instruction family’s shape variants cleanly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/register_aliases.s`
Simple `.req` alias test for ABI-style names (`lr`, `fp`, `ip0`, `ip1`, `zero`) including uppercase reuse. It validates alias resolution in normal instructions and memory operands.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/register_aliases_invalid.s`
Negative alias-definition test for malformed `.req` syntax (`lr.req`) and suspicious alias names (`lr.a`). It targets directive parsing rather than instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reglike-label-unicode-segv.s`
Regression for a crash-class bug: a Unicode label resembling a register name (`x0é`) followed by `udf x0é`. The key role is parser robustness around identifier classification and non-ASCII handling.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reglist-1.s`
Positive register-list wraparound test for AdvSIMD and SVE list syntax, including ranges like `{ v31.2d - v0.2d }` and `{ z31.b - z0.b }`. It validates modular list semantics at architectural boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reglist-2.s`
Negative/edge-case register-list file covering illegal or degenerate range endpoints. It complements `reglist-1.s` by fixing the exact accepted wrap patterns.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-data.s`
Data-relocation test emitting `.hword/.word/.xword` expressions against local and global symbols, plus addends and sentinel constants. It exercises relocations in data sections rather than instruction operands.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g0-ilp32.s`
Single positive ILP32 TLS relocation test forcing `BFD_RELOC_AARCH64_TLSLD_MOVW_DTPREL_G0` via `movz w9, #:dtprel_g0:x`. Minimal by design; useful as an isolated relocation probe.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g0.s`
LP64 counterpart to the prior file, using `x9` to force the non-ILP32 `dtprel_g0` relocation path. It checks width-sensitive relocation parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g0_nc-ilp32.s`
Single ILP32 test for nonchecking TLS DTPREL low chunk via `movk w16, #:dtprel_g0_nc:x`. Its role is to pin exact relocation selection.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g0_nc.s`
LP64 `dtprel_g0_nc` companion using `movk x16`. Same integration role, different register width.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g1-ilp32.s`
ILP32 single-instruction test for `#:dtprel_g1:` with `movz w9`. It exists to isolate one relocation kind cleanly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g1.s`
LP64 `dtprel_g1` variant using `movz x9`. It checks relocation-width handling, not control flow.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g1_nc.s`
Single LP64 test for `#:dtprel_g1_nc:` via `movk x9`. It is intentionally minimal.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_g2.s`
Single LP64 test for `#:dtprel_g2:` using `movz x10`. This guards high-chunk TLS relocation parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_hi12-ilp32.s`
ILP32 test for `#:dtprel_hi12:` in an `add w1, w26, ...` form. It validates the arithmetic-immediate relocation path with 32-bit GPRs.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_hi12.s`
LP64 version of the prior `dtprel_hi12` test using `x` registers. Its value is width separation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12-1.s`
Single LP64 low-12 DTPREL add relocation test. It is a minimal regression case for `#:dtprel_lo12:` parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12-ilp32-1.s`
ILP32 counterpart for `#:dtprel_lo12:` using `w` registers. It isolates the 32-bit relocation variant.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12-ldst16.s`
Single TLS DTPREL low-12 load/store relocation test on a 16-bit access form (`ldrsh`). It checks that access size steers relocation kind.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12-ldst32.s`
Same idea as above, but for the 32-bit load/store relocation class using `ldrsw`. Size-specific relocation selection is the main point.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12-ldst64.s`
64-bit DTPREL load/store low-12 relocation case via `ldr x27`. It is a minimal size-specific acceptance test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12-ldst8.s`
8-bit DTPREL load/store relocation case via `ldrsb x21`. It complements the 16/32/64-bit variants.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12_nc-ilp32.s`
ILP32 low-12-nc DTPREL add relocation test using `add w8, w21, ...`. Its only job is exact relocation selection.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12_nc-ldst16.s`
16-bit nonchecking DTPREL load/store relocation case using `ldrh`. It isolates size-specific TLS relocation parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12_nc-ldst32.s`
32-bit nonchecking DTPREL load/store relocation case via `ldrsw`. Like the related files, it is intentionally narrow.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12_nc-ldst64.s`
64-bit nonchecking DTPREL load/store relocation test using `ldr x27`. It exists for completeness across access sizes.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12_nc-ldst8.s`
8-bit nonchecking DTPREL load/store relocation test using `ldrb`. Good as a minimal probe for TLS relocation-size dispatch.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-dtprel_lo12_nc.s`
Single LP64 add relocation test for `#:dtprel_lo12_nc:`. It is part of the standard TLS relocation matrix.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-gotoff_g0_nc.s`
Single relocation test for `#:gotoff_g0_nc:` via `movk x28`. It targets GOT-offset relocation parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-gotoff_g1.s`
Single relocation test for `#:gotoff_g1:` using `movz x28`. Same matrix role as above.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-gottprel_g0_nc.s`
Single relocation test for `#:gottprel_g0_nc:`. It isolates one GOT-TPREL relocation operator.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-gottprel_g1.s`
Single relocation test for `#:gottprel_g1:` via `movz x28`. Minimal and width-specific.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-insn.s`
Major relocation-instruction survey covering MOVW chunks, `adr/adrp`, `:lo12:` arithmetic, load/store relocations by width, branches, bit-immediates, literal loads, GOT/GOTOFF forms, and internal `LDST_I9/U12` cases. This file is the best visible study reference for AArch64 GAS relocation syntax, though its breadth makes failures noisy.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-invalid-qualifiers.s`
Negative relocation-qualifier test: `ldrb x0, [x0, #:lo12:label]` uses the wrong destination width. It isolates size checking when relocation operators appear inside memory operands.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-prel_g0.s`
Small PC-relative MOVW relocation test for `:prel_g0:`. The surrounding `and` instructions likely stabilize section contents but the key symbol is the `movz`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-prel_g0_nc.s`
Companion test for `:prel_g0_nc:` using `movk`, with multiple symbols to vary reference positions. It checks nonchecking low-chunk PC-relative relocation parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-prel_g1.s`
Single-operator PC-relative relocation test for `:prel_g1:` via `movz`. Like the other PREL files, it is matrix coverage rather than logic-heavy code.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-prel_g1_nc.s`
Nonchecking PC-relative chunk test for `:prel_g1_nc:` using `movk`. It broadens the PREL relocation matrix.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-prel_g2.s`
Higher-chunk PREL relocation test for `:prel_g2:` with several symbols. The file exists to lock down BFD relocation selection.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-prel_g2_nc.s`
Nonchecking PREL high-chunk test using `movk`. Same matrix role as the others.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-prel_g3.s`
Top-chunk PREL relocation test for `:prel_g3:`. It completes the PC-relative MOVW family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsdesc_off_g0_nc.s`
Single relocation test for `#:tlsdesc_off_g0_nc:` via `movk x28`. It is a minimal TLSDESC-offset parser check.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsdesc_off_g1.s`
Single relocation test for `#:tlsdesc_off_g1:` using `movz x28`. Same matrix purpose.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsgd_g0_nc.s`
Single TLS General Dynamic relocation test for `#:tlsgd_g0_nc:`. It isolates one operator spelling and instruction form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsgd_g1.s`
Single TLSGD relocation test for `#:tlsgd_g1:` via `movz x28`. Minimal acceptance coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-1.s`
Single test for the TLS local-dynamic `adr :tlsldm:` relocation. It verifies that GAS recognizes the prefix syntax on `adr`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-ilp32-1.s`
Despite the filename, the visible code still uses `x0` for the `adr :tlsldm:` reference; the point is likely the target ABI context rather than register width. It remains a minimal TLSLDM relocation acceptance test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-page-1.s`
Single `adrp :tlsldm:` test for the page-form TLS local-dynamic relocation. This isolates the page-relocation selector.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-page-ilp32-1.s`
ILP32-flavored page-form TLSLDM test, notable because the surrounding arithmetic uses `w` registers while `adrp` still materializes into `x0`. It checks ABI-sensitive mixed-width handling.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm_lo12_nc-1.s`
Single TLSLDM low-12 nonchecking add relocation test. It is a narrow parser/relocation selection check.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm_lo12_nc-ilp32-1.s`
ILP32-named companion to the previous file, again using `x0` in the visible code. The study note is that ABI variants are sometimes differentiated by test harness context rather than operand spelling alone.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12-ldst16.s`
Single TLS local-exec TPREL low-12 relocation test on a 16-bit load/store form. It checks size-specific relocation dispatch.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12-ldst32.s`
32-bit TPREL load/store low-12 relocation case via `ldrsw`. Minimal and targeted.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12-ldst64.s`
64-bit TPREL load/store low-12 relocation case via `ldr`. This is one cell of the TLSLE relocation matrix.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12-ldst8.s`
8-bit TPREL load/store low-12 relocation case via `ldrsb`. It completes the access-size spread.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12_nc-ldst16.s`
16-bit nonchecking TPREL load/store relocation case. Its role is exact relocation kind selection.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12_nc-ldst32.s`
32-bit nonchecking TPREL load/store relocation test. Same narrow purpose.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12_nc-ldst64.s`
64-bit nonchecking TPREL load/store relocation test. It is minimal matrix coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tprel_lo12_nc-ldst8.s`
8-bit nonchecking TPREL load/store relocation test via `ldrb`. This is the last size-specific TLSLE case in the visible set.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rm-simd-ext.s`
Test for removing a SIMD extension via `-mcpu`-style configuration, mixing ordinary integer ops with a vector `orr`. It checks that baseline SIMD availability remains consistent when extensions are toggled.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rme.s`
Positive RME coverage for system registers (`mfar_el3`, `gpccr_el3`, `gptbr_el3`), cache ops, and TLB maintenance instructions. It integrates both sysreg naming and new `tlbi` op aliases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rng-1.s`
Small feature test for the RNG extension using `mrs x5, rndr` and `mrs x6, rndrrs` under `.arch armv8.4-a+rng`. It is pure extension-gating and sysreg-name coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rprfm-1-invalid.s`
Negative test for `rprfm` operand shape: bad prefetch mnemonic class, wrong operand ordering, out-of-range immediates, and illegal base registers. It isolates the new instruction’s syntax contract.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/rprfm-1.s`
Positive `rprfm` acceptance matrix across symbolic prefetch op names and all numeric immediates `0..63`, with varied source/base registers. It is exhaustive for immediate-range parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sb.s`
Minimal test that `sb` assembles in lowercase and uppercase. Its role is tiny but useful for mnemonic/alias case handling.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/shifted.s`
Large positive suite for logical and add/sub instructions with shifted and extended register operands, driven by macros like `logical`, `arith3`, and `arith2`. This is a strong study file for shift/extend syntax, especially the split between 32-bit and 64-bit operand rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-2-illegal.s`
Negative SME MOVA(tile->vector) test covering out-of-range tile indices, malformed syntax, invalid immediate spelling, and forbidden `vgx*`/slice forms. It targets parser robustness more than encoding.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-2.s`
Positive SME MOVA(tile->vector) coverage for `za?v` and `za?h` views across element sizes, with parser-spacing variants, `.req` aliases, and named immediates. It is a good syntax reference for this instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-2a.s`
Alias-form companion to `sme-2.s`, using `mov` instead of `mova` for tile->vector transfers. It guards alias recognition and disassembly behavior.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-3-illegal.s`
Negative SME MOVA(vector->tile) test for illegal tile indices, invalid `vgx*` usage, and wrong predicate mode (`p0/z` instead of `p0/m`). It complements `sme-2-illegal.s` on the reverse data-flow direction.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-3.s`
Positive SME MOVA(vector->tile) suite for `za?v`/`za?h` with `.req` aliases. It validates the reverse form of tile-vector transfer syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-3a.s`
Alias-form version of `sme-3.s`, using `mov` instead of `mova` for vector->tile transfers. Its role is alias acceptance only.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-4-illegal.s`
Negative SME `zero` test with bad list shapes, wrong tile suffixes, malformed punctuation, and impossible register names. It exposes the exact grammar accepted for ZA tile masks.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-4.s`
Positive SME `zero` test covering empty/all/full/random masks, mixed `za*.d/s/h` spellings, and alias use. The comments are especially helpful because they explain preferred disassembly normalization to shortest equivalent lists.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-5-illegal.s`
Negative SME `ld1{b,h,w,d,q}` ZA-array load test with invalid tile banks, indices, addressing modes, predicates, and `vgx*` forms. It is broad syntax/validator coverage for this new memory family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-5.s`
Positive SME ZA-array load coverage for horizontal and vertical tiles, SP and register-offset addressing, optional `lsl #0`, and alias usage. This file is a good study guide for the instruction family’s legal addressing patterns.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-6-illegal.s`
Negative SME `st1{b,h,w,d,q}` ZA-array store counterpart to `sme-5-illegal.s`, covering the same illegal shapes plus predicate misuse. It protects store-side grammar and validator rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-6.s`
Positive SME ZA-array store suite matching the legal load forms from `sme-5.s`. It is largely symmetric and serves as encoding/acceptance coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-7-illegal.s`
Negative SME `ldr/str za[...]` array-vector transfer test with illegal indices, malformed `mul vl`, wrong typed operands (`za.b`, `za0v`), and unsupported `vgx*`/slice syntax. This is mostly parser-contract documentation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-7.s`
Positive SME `ldr/str za[...]` test for legal direct and `mul vl` addressing with alias use. It defines the accepted baseline syntax for ZA vector array loads/stores.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-8-illegal.s`
Tiny negative test ensuring `smstart/smstop` reject bad operands like GPRs and unrecognized mode keywords. It isolates mode-selection syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-8.s`
Positive SME state-management test for `mrs/msr svcr`, `msr svcrsm/svcrza/svcrsmza`, and `smstart/smstop` keyword forms. It combines sysreg access with mnemonic aliases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-9-illegal.s`
Negative SVE2-for-SME suite covering bad `psel` element/index forms, wrong `revd` types, and invalid `sclamp/uclamp` operand widths. It is a concentrated validator file for SME-adjacent SVE2 additions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-9.s`
Positive SVE2-for-SME coverage for `psel`, `revd`, `sclamp`, `uclamp`, plus legal `movprfx` pairings and a few raw `.inst` encodings to protect disassembly. It is a useful bridge between SVE2 and SME feature surfaces.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-b16b16-1.s`
Positive SME BF16/BF16 arithmetic suite covering `bfadd`, `bfsub`, `bfmla`, `bfmls`, `bfmopa`, and `bfmops` in indexed, single-vector, and multi-vector forms with `vgx2/vgx4`. It is broad operand-shape coverage for BF16 tile math.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-b16b16-bad-1.s`
Negative counterpart to the BF16/BF16 suite, stressing wrong ZA sizes, bad `vgx` selectors, malformed vector lists, illegal lane indices, and wrong predicate/vector widths in `bfmopa/bfmops`. The file’s study value is high because it exposes exact structural constraints.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-1-bad.s`
Negative FP16 add/sub tile-vector test covering wrong ZA types, reversed or misaligned vector ranges, and unsupported `vgx` combinations. It is a small focused validator file.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-1.s`
Positive FP16 tile-vector add/sub suite for `fadd` and `fsub` with `vgx2` and `vgx4` groupings. This is the legal baseline that the `-bad` file contrasts against.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-2-bad.s`
Negative test for FP16 `fmopa/fmops`, mostly around predicate mode omission and wrong vector element types. It isolates the widening matrix accumulator rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-2.s`
Positive `fmopa/fmops` FP16 suite across multiple predicate combinations and source registers. It validates legal non-widening matrix accumulation syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-3-bad.s`
Large negative validator for `fmla/fmls` FP16 tile ops in indexed, single-vector, and multi-vector forms. It stresses wrong ZA widths, illegal vector groupings, malformed lists, and incorrect source types.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-3.s`
Positive `fmla/fmls` FP16 coverage across indexed, single-vector, and vector-list forms for `vgx2/vgx4`. It is a rich syntax matrix and good study material for how tile destinations combine with grouped Z operands.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-4-bad.s`
Negative widening-conversion test for `fcvt/fcvtl` with bad source/destination element sizes and malformed lists. It narrows in on vector-pair widening rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f16f16-4.s`
Positive widening-conversion coverage for `fcvt` and `fcvtl` from half to single precision over paired Z destinations. It is small but cleanly documents the accepted form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-f64.s`
Positive SME F64 suite covering double-precision `fmopa/fmops` and alias use, plus a couple of mixed-width alias examples that show other accumulator sizes. It validates the 64-bit floating-point matrix forms and some alias resolution.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-fp16-addsub-illegal.s`
Negative tile add/sub test for plain FP16 `fadd/fsub` without explicit `vgx` spelling, using bad row selectors and wrong vector ranges. It is a focused validator around the simplest FP16 tile ops.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-fp16-addsub.s`
Positive baseline for the same FP16 tile `fadd/fsub` operations, using legal row selectors and grouped source vectors. It pairs directly with the prior illegal file.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-i64.s`
Positive SME integer-64 suite for `addha/addva`, signed/unsigned matrix ops (`smopa`, `smops`, `sumopa`, `sumops`, `umopa`, `umops`, `usmopa`, `usmops`), and alias use. It is broad extension coverage across accumulator sizes and source element widths.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-illegal.s`
Master negative SME matrix-ops file checking bad ZA indices/sizes, mismatched source element widths, and illegal operand classes across many accumulator instructions. It is broad but intentionally pattern-based rather than commented case-by-case.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-b16b16.s`
Positive SME MOP4 BF16/BF16 suite for `bfmop4a` and `bfmop4s` in scalar, grouped, and mixed grouped/scalar source forms. It validates the compact four-way matrix-op syntax space.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-f16f16.s`
Positive SME MOP4 FP16/FP16 suite for `fmop4a` and `fmop4s` with the same operand-shape coverage as the BF16 file. Useful as a syntax reference for MOP4 floating-point forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-f64f64.s`
Positive SME MOP4 double-precision suite for `fmop4a/fmop4s`. The main distinction is ZA `.d` accumulators and Z `.d` sources.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-f8f16.s`
Positive MOP4 widening floating-point test from 8-bit sources to FP16 accumulators via `fmop4a`. It covers scalar and grouped source variants only, reflecting the narrower opcode family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-f8f32.s`
Positive MOP4 widening floating-point test from 8-bit sources to FP32 accumulators via `fmop4a`. Its structure mirrors the FP8->FP16 file and rounds out the visible MOP4 widening coverage.
