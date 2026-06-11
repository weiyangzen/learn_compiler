## `sources/llvm-project/llvm/test/MC/RISCV/insn-invalid.s`
Negative coverage for generic `.insn` parsing on `riscv32`. It exercises operand-count failures, invalid format tags, immediate/range checks, raw-length encoding rules, and parser-expression errors; it depends on `llvm-mc` diagnostics and `FileCheck` column matching, so the main risk is brittle line/column text when `.insn` grammar or validation rules change.

## `sources/llvm-project/llvm/test/MC/RISCV/insn.s`
Positive round-trip coverage for `.insn` on `riscv32`/`riscv64` with `+f`, checking both assembly printing and object disassembly. Important cases are named opcodes (`OP`, `LOAD`, `JALR`, `MADD`), all major formats (`r/i/sb/b/s/u/uj/j/r4`), relocation-bearing operands like `%lo(2048)(x7)`, and raw encodings of length 4/6/8 bytes; study this as the baseline for how LLVM canonicalizes custom encodings back into standard mnemonics.

## `sources/llvm-project/llvm/test/MC/RISCV/insn_c-invalid.s`
Negative tests for compressed `.insn` forms under `+c`. It checks `ci/cr/ciw` operand count, opcode and funct field ranges, immediate limits, unknown compressed format tags, and rejection of oversized raw encodings; the integration point is the compressed-instruction parser, and the biggest risk is exact diagnostic wording drifting.

## `sources/llvm-project/llvm/test/MC/RISCV/insn_c.s`
Positive compressed `.insn` coverage on rv32/rv64 with `+f,+c`. It validates format families like `cr/ci/ciw/css/cl/cs/ca/cb/cj` plus raw 16-bit encodings, and confirms object disassembly maps them to canonical `c.*` mnemonics; study this file alongside `insn.s` to see the compressed register and immediate packing rules LLVM exposes.

## `sources/llvm-project/llvm/test/MC/RISCV/insn_xqci-invalid.s`
Negative parser and range tests for custom `qc.*` `.insn` formats from the Xqci family. It covers opcode/funct range checks, register parsing, immediate widths, memory-operand syntax, and extra-operand rejection for `qc.eai/qc.ei/qc.eb/qc.ej/qc.es`; the integration role is custom-extension assembly support, with risk concentrated in exact grammar and immediate-bound enforcement.

## `sources/llvm-project/llvm/test/MC/RISCV/insn_xqci.s`
Positive assembly/disassembly tests for Xqci `.insn qc.*` encodings on `riscv32`. It exercises 48-bit custom instructions for immediate arithmetic, register/immediate arithmetic, loads, branches, jumps, and stores, and requires objdump extension mattrs `+xqcilia,+xqcilo,+xqcibi,+xqcilb`; this is the reference for how LLVM surfaces those custom opcodes in both textual and binary tooling.

## `sources/llvm-project/llvm/test/MC/RISCV/invalid-attribute.s`
Negative tests for RISC-V `.attribute` parsing in ELF assembly. The file checks unknown attribute names, string-vs-numeric type mismatches, and several invalid `arch` strings, so its main purpose is validating the frontend contract around `Tag_RISCV_arch` and related attributes rather than instruction encoding.

## `sources/llvm-project/llvm/test/MC/RISCV/invalid-instruction-spellcheck.s`
Regression coverage for mnemonic spellcheck suggestions under different triples and feature sets. The key dependency is LLVM’s feature-filtered suggestion engine: the same typo should produce different candidate sets on rv32 vs rv64 and with or without `+f`; the risk is mostly ordering/content drift as the mnemonic table evolves.

## `sources/llvm-project/llvm/test/MC/RISCV/linker-relaxation.s`
Relocation-emission matrix for `+relax` vs `-relax` on rv32/rv64. It covers `call`, `jal`, `%hi/%lo`, `%pcrel_hi/%pcrel_lo`, `%got_pcrel_hi`, `%tprel_hi`, `%tlsdesc_hi`, local vs external symbols, and a folded symbol-difference case that must not turn into a relocation; this is a core study file for how assembler relaxation changes emitted relocation sets.

## `sources/llvm-project/llvm/test/MC/RISCV/lit.local.cfg`
Directory-level lit gate: if `RISCV` is not in `config.root.targets`, the whole test directory is marked unsupported. It has no encoding logic, but it is the configuration dependency that prevents false failures when LLVM is built without the RISC-V backend.

## `sources/llvm-project/llvm/test/MC/RISCV/long-conditional-jump.s`
Tests expansion of out-of-range conditional branches into inverted-branch-plus-`jal` sequences, with variants for `+c` and `+relax`. The `.fill` padding makes label distances deterministic, and the checks verify both concrete addresses and relocation behavior under relaxation; the risk is high sensitivity to instruction sizing and compression.

## `sources/llvm-project/llvm/test/MC/RISCV/machine-csr-names.s`
Large CSR-name coverage file for machine, debug, trace, state-enable, interrupt, control-transfer, and counter CSRs on rv32/rv64. The repeated pattern checks symbolic CSR names and numeric `uimm12` forms map to the same encoding and disassemble to expected aliases like `csrr`; this is effectively a checksum over LLVM’s CSR name table and alias table.

## `sources/llvm-project/llvm/test/MC/RISCV/macho-local-symbol.s`
Mach-O-specific symbol naming regression. It verifies a local assembler label `Ltmp0` becomes the lowercase/local-form symbol `ltmp0` in disassembly, so its integration role is symbol-table/display behavior in the Apple Mach-O backend rather than instruction semantics.

## `sources/llvm-project/llvm/test/MC/RISCV/macho-offset-relocations.s`
Mach-O relocation test for `%pcrel_hi/%pcrel_lo` pairs where the LO12 use is far enough away to need an explicit addend relocation. Important symbols are `Lpcrel_hi0` and `_glob`, and the file checks both `llvm-objdump` and `llvm-otool` views; study this for Apple-format handling of PC-relative addends.

## `sources/llvm-project/llvm/test/MC/RISCV/macho.s`
Basic RISC-V Mach-O smoke test covering text, raw data directives, disassembly, and symbol visibility. Its main point is that uppercase local labels like `Lfoo` are suppressed from `llvm-nm` while normal/global symbols remain visible, so the risk area is Mach-O symbol classification.

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-across-sections.s`
Tests ELF mapping-symbol emission across section switches. The intended behavior is one `$x<ISA>` at offset 0 for each code section, one `$d` at offset 0 for the pure-data section, and no redundant `$x` when returning to `.text`; this is a focused regression for streamer state being tracked per section, not globally.

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-attribute.s`
Checks that `.attribute 5` (`Tag_RISCV_arch`) updates the pending initial ISA mapping symbol before the first instruction is emitted. The long `rv64...v...zve...zvl...` arch string is the important configuration input, and the integration point is the coupling between ELF arch attributes and `$x<ISA>` symbol generation.

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rv32.s`
rv32 mapping-symbol state-machine test for `.option rvc/norvc/arch/push/pop`. It validates lazy emission, deduplication, nested push/pop restoration, and canonical ISA-string spelling in `$xrv32...` symbols; the risk is incorrect stack restore or extra/missing mapping symbols when feature state changes.

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rv64.s`
rv64 companion to the previous file. The mechanics are the same, but the emitted ISA strings are `rv64...`; this is useful for confirming the option-stack and dedup logic is XLEN-agnostic while the symbol contents still reflect the correct base ISA.

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rvc-dedup.s`
Special-case dedup test where C is already enabled by `-mattr=+c`. Neither `.option rvc` nor `.option arch, +c` should emit a second `$x...` mapping symbol, so this file isolates the no-op feature transition path and guards against redundant symbol emission.

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-within-section.s`
Checks mapping-symbol transitions inside one `.text` section as code and data directives interleave. The key offsets are `$x` at `0x0`, `$d` at `0x4`, and `$x` again at `0x64`; study this if you need to understand how non-instruction data directives affect mapping-symbol classification.

## `sources/llvm-project/llvm/test/MC/RISCV/nop-slide.s`
Alignment/padding regression around `.balign 4` with and without C/relax. It expects a literal byte, padding that objdump renders as `.word 0x00010000`, then a normal `auipc`; the study value is LLVM’s choice of filler bytes and how they remain stable across feature combinations.

## `sources/llvm-project/llvm/test/MC/RISCV/numeric-reg-names-d.s`
Floating-point register pretty-printer test under `-M numeric` with `+f,+d`. It walks every ABI alias family and confirms assembly/disassembly normalize to `f0`-`f31` via repeated `fsqrt.d`, so its integration role is register-name rendering, not execution semantics.

## `sources/llvm-project/llvm/test/MC/RISCV/numeric-reg-names-f.s`
Single-precision counterpart to the previous file under `+f`. It serves the same purpose for `fsqrt.s`, and together the two files document the full ABI-to-numeric floating-register mapping LLVM exposes.

## `sources/llvm-project/llvm/test/MC/RISCV/numeric-reg-names.s`
Integer register numeric-printing coverage. It systematically proves all ABI aliases (`zero`, `ra`, `sp`, `fp`, `a*`, `s*`, `t*`) print as `x0`-`x31` under `-M numeric`; use it as the baseline for GPR name canonicalization.

## `sources/llvm-project/llvm/test/MC/RISCV/option-arch.s`
Broad positive coverage for `.option arch` parsing and feature toggling. It exercises incremental `+/-` changes, full arch strings like `rv32imac`, multi-letter extensions like `zba`, experimental extensions like `zicfiss`, dependency-sensitive compression behavior, and extension names with digits; the main risk is arch-string canonicalization or dependency handling changing under new spec support.

## `sources/llvm-project/llvm/test/MC/RISCV/option-exact-long-jump-disable.s`
Split-file regression for `.option exact` disabling long-branch relaxation. `pass.s` shows undefined or in-range targets keep ordinary branch/jump relocations, while `fail.s` forces out-of-range defined targets to error instead of being automatically expanded; this is the clearest focused test of exact-mode branch semantics.

## `sources/llvm-project/llvm/test/MC/RISCV/option-exact.s`
End-to-end exact-mode toggle test on rv32/rv64 with `+c,+relax`. It demonstrates that `.option exact` disables auto-compression, branch relaxation, and `R_RISCV_RELAX` emission while still allowing explicitly written compressed instructions, and `.option noexact` restores default behavior; the integration role is assembler mode-state management across multiple lowering paths.

## `sources/llvm-project/llvm/test/MC/RISCV/option-invalid.s`
Negative parser/semantic coverage for `.option`. It checks missing identifiers, malformed `.option arch` token streams, unknown extensions, unmet extension dependencies, incompatible extension combinations, unknown-option warnings, empty `.option pop`, and cross-XLEN arch switches; this file is the frontend contract for option-state validation.

## `sources/llvm-project/llvm/test/MC/RISCV/option-mix.s`
Regression for mixing option push/pop with `la` pseudos and explicit `%pcrel_hi/%lo` pairs. The key study point is that temporary anchors like `.Lpcrel_hi*` and `.Ltmp*` must still match their corresponding `%pcrel_lo` uses correctly even when relax mode changes between expansions, including for local symbols whose offsets may fold differently.

## `sources/llvm-project/llvm/test/MC/RISCV/option-nopic.s`
Validates that `.option nopic` forces `la` to lower to a plain PC-relative `auipc` + `addi` sequence, even when the driver is in position-independent mode. The important relocations are `R_RISCV_PCREL_HI20` and `R_RISCV_PCREL_LO12_I`; this is the non-GOT baseline for `la`.

## `sources/llvm-project/llvm/test/MC/RISCV/option-pic.s`
Opposite of `option-nopic.s`: `.option pic` makes `la` lower through the GOT via `%got_pcrel_hi` and a load. The integration role is pseudo-instruction lowering under PIC state, and the main risk is load-mnemonic selection or PIC override logic drifting.

## `sources/llvm-project/llvm/test/MC/RISCV/option-pushpop.s`
State-stack regression spanning relax, rvc, and pic/nopic. It proves nested `.option push/pop` restores all tracked feature state, affecting whether `call` emits `R_RISCV_RELAX`, whether `addi` compresses, and whether `la` uses GOT or plain PC-relative form; the risk is partial restoration when multiple state dimensions interact.

## `sources/llvm-project/llvm/test/MC/RISCV/option-relax.s`
Direct relocation-side test for `.option relax` and `.option norelax`. Besides checking `R_RISCV_RELAX` emission on `call`, it verifies JAL/BRANCH relocations remain when relaxation could matter and ensures section-local cases like `.text1` do not grow unexpected relocations; this is central to understanding assembler-vs-linker relaxation boundaries.

## `sources/llvm-project/llvm/test/MC/RISCV/option-rvc.s`
Core compression toggle test for `.option rvc`/`.option norvc` on rv32/rv64. It uses two `addi` forms that become `c.mv` and `c.addi4spn` when C is enabled, checking both alias and no-alias printers; the main dependency is the current active feature set in the assembler.

## `sources/llvm-project/llvm/test/MC/RISCV/pcrel-fixups.s`
Tests when `%pcrel_hi/%pcrel_lo` fixups can be fully resolved at assembly time. Important dimensions are same-fragment vs cross-fragment placement, local vs global/weak/ifunc symbol binding, and how enabling relax forces relocations to remain even when the value is locally knowable; this is a good study file for fixup folding policy.

## `sources/llvm-project/llvm/test/MC/RISCV/pcrel-lo12-invalid.s`
Negative pairing test for `%pcrel_lo` without a corresponding `%pcrel_hi`. All three forms fail with the same error, so the file exists to guard the anchor-matching logic from silently binding to unrelated fixups.

## `sources/llvm-project/llvm/test/MC/RISCV/prefalign.s`
Regression for `.prefalign` in code sections. It checks that the directive computes and emits NOP padding entirely at assembly time, aligns later function bodies as expected, and does not emit `R_RISCV_ALIGN` relocations; the main study point is the distinction between resolved assembler padding and linker-managed alignment.

## `sources/llvm-project/llvm/test/MC/RISCV/print-imm-hex.s`
Formatting-only test for `--print-imm-hex` across asm and objdump. It covers branch offsets, load offsets, CSR immediates, and vector immediates, showing that numeric immediates switch to hex while symbolic branch targets remain symbolic in assembly; useful for understanding printer policy rather than encoding.

## `sources/llvm-project/llvm/test/MC/RISCV/priv-invalid.s`
Negative privileged/hypervisor instruction parsing tests on rv32. It rejects stray operands on fence/return instructions and enforces strict zero-offset memory syntax for `hlv*`, `hlvx*`, and `hsv*`; the main risk is exact parser diagnostic text, but the integration value is proving operand-class enforcement.

## `sources/llvm-project/llvm/test/MC/RISCV/priv-rv64-invalid.s`
rv64-only extension of the invalid privileged memory-operand checks. It covers `hlv.wu`, `hlv.d`, and `hsv.d`, verifying the same “parenthesized base with optional zero offset only” contract applies to RV64 variants.

## `sources/llvm-project/llvm/test/MC/RISCV/priv-valid.s`
Positive privileged-instruction encoding and disassembly coverage under `+svinval`. It includes `sret`, `mret`, `wfi`, `sfence.vma`, `sinval.vma`, `sfence.w.inval`, and `sfence.inval.ir`; this is the minimal reference set for common privileged system instructions in LLVM MC.

## `sources/llvm-project/llvm/test/MC/RISCV/pseudo-jump-invalid.s`
Negative coverage for the `jump` pseudo-instruction target parser. It proves raw numbers, `%pcrel_lo(...)`, and unsupported target modifiers are rejected before lowering, so the important integration point is pseudo syntax validation.

## `sources/llvm-project/llvm/test/MC/RISCV/pseudo-jump.s`
Positive lowering tests for `jump foo, reg`. The pseudo expands to a call-style AUIPC/JR sequence with `R_RISCV_CALL_PLT`, handles a symbol named `zero` correctly, and supports local backward labels; study this alongside `pseudo-jump-invalid.s` to see the accepted target forms and lowering contract.

## `sources/llvm-project/llvm/test/MC/RISCV/reloc-addend.s`
Small ELF relocation-addend test for `.quad (function+128)-.Ltmp0`. The important result is paired `R_RISCV_ADD64` and `R_RISCV_SUB64` relocations with the `0x80` addend preserved, which documents how LLVM decomposes address-difference expressions in 64-bit data.

## `sources/llvm-project/llvm/test/MC/RISCV/reloc-directive-err.s`
Error-path test for the `.reloc` directive with an unknown relocation name. It also checks that textual assembly printing still echoes `.reloc ..., R_INVALID, 0`, so the file covers both parser output and object-emission rejection.

## `sources/llvm-project/llvm/test/MC/RISCV/reloc-directive.s`
Comprehensive `.reloc` directive coverage. It tests symbol, symbol-plus-addend, and absolute operands; standard and BFD relocation names; relocations in `.text`, `.data`, `.debug_line`, and `.pseudoprobe`; and relocation attachment at both absolute offsets and symbol locations, making it the main reference for manual relocation injection in RISC-V MC tests.

## `sources/llvm-project/llvm/test/MC/RISCV/riscv-relocs-macho-data.s`
Mach-O data relocation suite for absolute symbol pointers, symbol+offset, symbol subtraction, and subtraction+addend. The important globals are `_a`, `_b`, `_ref`, `_ref_offset`, `_sub`, and `_sub_add`, and the file checks both encoded placeholders and `UNSIGNED`/`SUBTRACTOR` relocation pairs as shown by objdump and otool.

## `sources/llvm-project/llvm/test/MC/RISCV/riscv-relocs-macho.s`
Broad Mach-O relocation coverage for text and embedded data. It spans `%pcrel_hi/%lo`, `%got_pcrel_hi`, long-distance `%pcrel_lo` addend handling, call/tail branch relocations, absolute `%hi/%lo`, and in-text data/subtractor relocations; this is the densest Mach-O backend reference in the set and is highly sensitive to relocation ordering and PC-relative offset math.

## `sources/llvm-project/llvm/test/MC/RISCV/riscv64-64b-pcrel.s`
ELF64 relocation decomposition tests for section-relative arithmetic on alloc and nonalloc sections. It validates when LLVM emits `ADD64/SUB64` or `ADD32/SUB32`, and explicitly guards cases like `.debug_aranges` and `.apple_types` where linkers/tools expect fully resolved values instead of RISC-V add/sub relocations; this is a tooling-compatibility regression more than an instruction test.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-hypervisor-csr-names.s`
rv32-only hypervisor CSR name coverage. It checks encodings and aliases for high-half CSRs like `henvcfgh`, `htimedeltah`, `vstimecmph`, `hstateen*h`, `hidelegh`, `hvienh`, `hviph`, `hviprio*h`, `vsieh`, `vsiph`, and `hedelegh`, acting as a targeted completeness test for the rv32 hypervisor CSR table.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-machine-csr-names.s`
rv32-specific machine CSR table coverage for high-half state, high-half counters/events, interrupt CSRs, PMP odd slots, and state-enable registers. The file is mostly repetitive by design: it ensures symbolic names and numeric encodings agree across a large slice of the rv32-only CSR namespace.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-only-csr-names.s`
Negative companion to the rv32 CSR files. It asserts that many `*h` and other rv32-only CSR names produce an “RV32 only” error on `riscv64`, so its integration role is the architecture-availability metadata attached to the CSR name table.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-relaxation-xqci.s`
Split-file relaxation test that combines standard compressed jumps with the custom Xqcilb extended jump forms. `pass.s` shows LLVM can shrink or widen among `c.j`, `c.jal`, `jal`, `qc.e.j`, and `qc.e.jal` depending on range and target kind, while `fail.s` proves `jal t1` has no legal far-extension path; this is the key study file for custom-extension-assisted relaxation.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-relaxation.s`
rv32+C relaxation regression for branches and jumps across near, far-branch, and far-jump distances in both directions. It compares fixed assembled instructions against relocatable relaxed output, with relocation classes `R_RISCV_RVC_BRANCH`, `R_RISCV_BRANCH`, `R_RISCV_RVC_JUMP`, and `R_RISCV_JAL`; this is the standard reference for range-based branch/jump rewriting.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-supervisor-csr-names.s`
Small rv32 supervisor CSR coverage file. It checks `stimecmph`, `sieh`, and `siph` by name and numeric encoding, filling out the high-half supervisor CSR namespace that does not appear in the generic CSR files.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-user-csr-names.s`
rv32 user-level high-half counter CSR coverage. It includes `cycleh`, `timeh`, `instreth`, and `hpmcounter3h` through `hpmcounter31h`, with alias checks like `rdcycleh`; the file’s role is validating both CSR-number mapping and alias disassembly for RV32-only user counters.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32c-aliases-valid.s`
Positive compressed-alias expansion study for `li` and `addi` on rv32 with `+c`/`+zca`. It shows which immediate ranges choose `c.li`, `c.lui`, `c.addi`, `c.slli`, or full `lui/addi`, and also that `addi x2, x2, 0` canonicalizes to `c.mv sp, sp`; this is the clearest file for LLVM’s compressed alias selection heuristics.

## `sources/llvm-project/llvm/test/MC/RISCV/rv32c-fuzzed-invalid.s`
Assert-enabled fuzz-regression corpus for compressed-instruction parsing under `+c,+f,+d`. The cases are intentionally malformed and mostly target immediate ranges, register classes, and operand counts; the integration value is parser hardening and crash prevention more than user-facing semantics.
