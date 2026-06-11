## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf4.s`
Purpose: regression test for `llvm-objdump --debug-vars` on ARM ELF with DWARF4, two functions in one `.text`, and multiple output modes (`--debug-indent`, `--no-show-raw-insn`, `--line-numbers`, `--source`, unicode/ascii). Key symbols/data are `foo`, `bar`, `.debug_loc*`, `.debug_abbrev`, `.debug_info`, `.loc` line records, and FileCheck prefixes that pin exact live-range rendering. Integration is assembler object generation via `llvm-mc` plus disassembly/debug overlay in `llvm-objdump`; risk is extreme brittleness to spacing, tab stops, column widths, or DWARF emission changes. Study note: this is the fullest ARM baseline for how `--debug-vars` aligns variable lifetimes against disassembly/source text.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf5-sections.s`
Purpose: same feature family as above, but DWARF5 and `-ffunction-sections`, so `foo` and `bar` live in `.text.foo` and `.text.bar`. Important config is `--dwarf-version=5`; important sections are `.debug_str_offsets`, `.debug_loclists`, `.debug_rnglists`, `.debug_addr`, and section-local address/range tables. Integration role is verifying that per-function/per-section DWARF5 ranges still map correctly into `--debug-vars`; risk is sensitivity to DWARF5 encodings and section header naming.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf5.s`
Purpose: DWARF5 version of the ARM `--debug-vars` test with both functions remaining in one `.text` section. Key pieces are DWARF5 `.debug_loclists`, `.debug_str_offsets`, `.debug_addr`, `foo`/`bar`, and FileCheck expectations for variable overlays without raw instruction bytes. Integration role is covering the single-section DWARF5 path distinct from the multi-section case; risk is that low/high PC and loclist interpretation changes can silently alter rendered ranges.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-wide-chars.s`
Purpose: checks `--debug-vars --source` alignment when source lines and variable names contain East Asian wide characters. Symbols are `foo`, source file substitution via `sed`, DWARF4 location data for variable `喵`, and the `UNSUPPORTED: system-windows` guard because console rendering differs. Integration role is output-width handling rather than DWARF semantics; risk is platform/terminal width behavior and UTF-8 display assumptions. Study note: useful for tracing objdump’s printable-width logic, not just disassembly.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/disassemble-all-mapping-symbols.s`
Purpose: regression test that `--disassemble-all` does not disable ARM mapping-symbol mode switches between Arm and Thumb code. Key symbols are `armfunc`, `thmfunc`, `.arm`/`.thumb` directives, and padding `.space 2` that must stay data. Integration role is validating mapping-symbol-driven decoder selection in code sections; risk is mixed-mode decoding regressions and misrendering data as `.word` instead of `.short`.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/disassemble-code-data-mix.s`
Purpose: ensures ARM objdump distinguishes code from embedded data/objects and prints relocations when requested. Important symbols are data object `myInt`, function `main`, label `.L3` holding `.word myInt`, and object `myStr` placed after code. Integration role is disassembly/data-dump boundary handling plus relocation display; risk is symbol-type or section-boundary heuristics misclassifying trailing string/data.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/invalid-instruction.s`
Purpose: verifies unknown ARM encodings print as `<unknown>` without corrupting surrounding decoding. Key content is a valid branch `b l0` followed by `.inst 0xffffffff`. Integration role is error-path behavior in the ARM disassembler; risk is fallback decoding changes or address/comment formatting drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/lit.local.cfg`
Purpose: target gate for this ARM test directory. It depends on Lit’s `config.root.targets` and marks the suite unsupported when `"ARM"` is absent. Integration role is avoiding false failures on non-ARM builds; risk is minimal and purely harness-level.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-arm.s`
Purpose: checks annotation of PC-relative ARM literal loads/prefetches/co-processor loads with computed target comments. Important instructions span AddrMode_i12, AddrMode3, AddrMode5, plus non-PC-relative counterexamples that must not be annotated; symbols `foo`, `_start`, `bar` anchor target addresses. Integration role is operand post-processing in objdump rather than raw decoding; risk is off-by-PC-bias math and alignment-sensitive comment generation.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-thumb.s`
Purpose: Thumb v6-M counterpart for literal load annotation. The key configuration is `-triple=thumbv6m`; the test varies instruction address alignment so the same `ldr` form resolves to different immediate comments against `bar`. Integration role is Thumb PC semantics and alignment rounding; risk is subtle +4/+alignment rules.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-thumb2.s`
Purpose: broad Thumb2 literal-address annotation coverage for `ldr*`, `ldrd`, `pli/pld`, and `ldc*` forms, with aligned and misaligned addresses. Symbols `foo`, `_start`, `bar` and repeated `.balign 4`/`nop` sequences are deliberate to exercise PC computation differences. Integration role is Thumb2 operand comment synthesis across multiple addressing modes; risk is decoder-specific PC base rules and instruction-width interactions.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-vldr-arm.s`
Purpose: tests ARM `vldr` and `vldr.16` literal-address comments, including FP16 encodings gated by `--mattr=+fullfp16`. Key anchors are `foo/foo2/bar/bar2` halfword data labels and counterexamples using register-based addressing. Integration role is floating-point load operand annotation; risk is FP16 mode gating and halfword-address comment correctness.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-vldr-thumb2.s`
Purpose: Thumb2 version of the `vldr` literal-comment tests, again covering aligned/misaligned addresses and FP16 forms. Important config is `-triple=thumbv8a --mattr=+fullfp16`; symbols and `nop` placement create PC-base variation. Integration role is Thumb floating-point literal annotation; risk is mixed 16/32-bit instruction alignment math.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/reg-names.s`
Purpose: checks ARM register-name style switching via `-M`/`--disassembler-options`, including precedence and flexible syntax spellings. The only instruction is `add r13, r14, r15`, which should print as `sp, lr, pc` in std mode and raw register numbers in raw mode; an invalid option must error. Integration role is CLI option parsing plus disassembler formatting; risk is mostly command-line parsing regressions rather than decoding.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/tblxi-target.s`
Purpose: verifies target address comments for Thumb `blx` immediate instructions when the instruction is not 32-bit aligned. Key symbols are ARM `foo`, Thumb `test`, and ARM `bar`, with alignment forced by `.p2align 2` only before `bar`. Integration role is branch-target reconstruction across ISA state changes; risk is miscomputed offsets when instruction address parity/alignment matters.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/undefined-in-it.s`
Purpose: ensures `<unknown>` instructions inside Thumb IT blocks still consume IT state correctly so later instructions get proper predicates or no predicate. Key setup is assembling with Cortex-M33/FPU but disassembling with `--mcpu=cortex-m3`, making `vldmiaeq` unknown. Integration role is IT-state tracking in the disassembler; risk is state leakage across unknown opcodes, which can poison many subsequent lines.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v5t-subarch.s`
Purpose: sanity test that ARMv5T objects disassemble `clz`. Key config is `.arch armv5t` plus `-triple armv5t-elf`; the check intentionally only pins the encoding. Integration role is sub-arch feature enablement; risk is feature-table drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v5te-subarch.s`
Purpose: confirms ARMv5TE enables `strd`. Important pieces are `.arch armv5te`, symbol `strd`, and the exact printed mnemonic/operand form. Integration role is instruction availability by sub-arch; risk is alias or operand-format changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v5tej-subarch.s`
Purpose: checks ARMv5TEJ support for `bxj`. It is a minimal feature-gating test keyed by symbol `bxj` and the expected encoding. Integration role is decoder enablement for Jazelle-era instructions; risk is low and isolated.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6-neg-subfeatures.s`
Purpose: negative test showing that EABI attributes can suppress disassembly even when assembly used `-mattr=+vfp2`. The key contradiction is `.eabi_attribute Tag_FP_arch, 1` with `vadd.f32`; expected output is `unknown`. Integration role is attribute-driven feature filtering at disassembly time; risk is confusing assembler-capability vs object-advertised-capability paths.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6-subarch.s`
Purpose: checks ARMv6-specific `umaal`. Key setup is `.arch armv6` and a single instruction body. Integration role is baseline sub-arch enablement; risk is minimal.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6-subfeatures.s`
Purpose: positive counterpart to the negative VFP2 test, proving `.eabi_attribute Tag_FP_arch, 2` allows `vadd.f32` to decode. Integration role is object-attribute-based feature acceptance; risk is attribute numbering/interpretation drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6k-subarch.s`
Purpose: verifies ARMv6K adds `clrex`. Important symbols are just `clrex:` and the exact encoding. Integration role is sub-arch gating for synchronization primitives; risk is low.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6m-subarch.s`
Purpose: checks Thumb ARMv6-M decoding of `dmb` as `dmb sy`. Key config is `.arch armv6m`. Integration role is M-profile instruction decoding; risk is mnemonic alias formatting more than semantics.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6t2-subarch.s`
Purpose: verifies Thumb2 `umaal` on ARMv6T2. Important config is `.thumb` plus `.arch armv6t2`. Integration role is Thumb-side sub-arch gating; risk is low.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7a-neg-subfeature.s`
Purpose: large negative matrix ensuring EABI attributes can disable VFP3, NEON, FP16, and hardware divide even when command-line `-mattr` enabled them at assembly. Symbols `vfp2`, `vfp3`, `neon`, `fp16`, `div_arm`, `div_thumb` isolate each feature. Integration role is feature-policy precedence at disassembly; risk is that one attribute decoder bug can surface as many false positives.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7a-subfeature.s`
Purpose: positive version of the above, with attributes explicitly permitting VFP3, Advanced SIMD with fp16, and ARM divide. Important config is the three `.eabi_attribute` lines and exact expected mnemonics. Integration role is verifying object attributes unlock advanced ARMv7-A instructions; risk is encoding/pretty-print churn.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7m-neg-subfeatures.s`
Purpose: negative Thumb M-profile test where advertised `Tag_FP_arch, 0` blocks VFP decoding. Important symbols are `vfp2` and `vfp4`, both in `.thumb`, with only `CHECK-NOT` expectations. Integration role is another attribute-suppression path; risk is weaker than positive tests because it only asserts absence.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7m-subarch.s`
Purpose: checks ARMv7-M `umlal` decoding. It is a one-instruction arch-availability test with exact encoding pinning. Integration role is basic sub-arch coverage.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7m-subfeatures.s`
Purpose: positive Thumb M-profile feature test for VFP4 and Thumb `udiv`, driven by CPU arch/profile and FP attributes. Key config is `Tag_CPU_arch`, `Tag_CPU_arch_profile`, and `Tag_FP_arch`. Integration role is combined attribute decoding across core/profile/FP; risk is multi-attribute interaction bugs.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7r-subfeatures.s`
Purpose: checks ARMv7-R behavior where Thumb divide is implied but ARM divide remains optional; the file even notes the ambiguity in a FIXME. Symbols `div_arm` and `div_thumb` show ARM side should remain `<unknown>` while Thumb decodes. Integration role is documenting current policy; risk is that future policy changes will intentionally break this test.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v8a-subarch.s`
Purpose: verifies ARMv8-A disassembly of `lda`. Minimal configuration is `.arch armv8a`. Integration role is baseline v8 acquire-load support; risk is low.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v8r-subarch.s`
Purpose: similar `lda` test for v8-R, expressed via EABI CPU arch/profile plus `.arch armv8`. Integration role is ensuring R-profile objects decode v8 acquire-loads; risk is attribute/profile interpretation.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AVR/lit.local.cfg`
Purpose: Lit gate for AVR objdump tests. It depends only on `config.root.targets` containing `"AVR"`. Integration role is harness filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/Inputs/source-interleave-hexagon.c`
Purpose: source file used by Hexagon source/line interleave tests. It defines global `a`, helper `foo`, and `main` with a pointer dereference so the compiler emits nontrivial source-to-code mapping. Integration role is as an input artifact, not a direct test; risk is that changing this source alters many golden line mappings.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/hexagon-bundles.s`
Purpose: exercises Hexagon packet/bundle printing, branch targets, endloop markers, inline relocations, and multi-instruction packet formatting. Important symbols are `target1`, `target2`, `sym`, packet braces, and relocations `R_HEX_B32_PCREL_X`/`R_HEX_B22_PCREL_X`. Integration role is verifying Hexagon-specific disassembly presentation, not just decoding; risk is packet-layout formatting brittleness.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/lit.local.cfg`
Purpose: Lit gate for Hexagon tests, additionally disabling Windows. Dependencies are `platform.system()` and target registration. Integration role is harness control for unsupported host/target combinations.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/packet-reset-on-label.s`
Purpose: regression test that a label boundary resets Hexagon packet state even if preceding bytes look like a non-terminated packet. Key setup is a real `{ nop }`, then raw `.long 0x7f004000`, then label `bar:` with a two-instruction packet. Integration role is robust state recovery while disassembling arbitrary bytes; risk is sticky packet state across labels.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/truncated-inst.yaml`
Purpose: synthetic ELF with a one-byte `.data` section used to confirm `--disassemble-all` prints a truncated Hexagon instruction as `<unknown>`. Important config is YAML ELF generation via `yaml2obj`, machine `EM_HEXAGON`, and content `55`. Integration role is decoder failure handling on insufficient bytes; risk is low but format-sensitive.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Lanai/lit.local.cfg`
Purpose: Lit gate for Lanai. It only checks for `"Lanai"` in configured targets. Integration role is harness filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/LoongArch/branches.s`
Purpose: validates printed branch/jump targets for many LoongArch branch forms on both 32-bit and 64-bit triples. Key symbols are `foo`, `.Llocal`, `bar`, and instructions `beq*`, `bc*`, `b`, `bl`, `jirl`, `ret`; FileCheck anchors both relative and symbolized targets. Integration role is target-address formatting in the disassembler; risk is offset-display convention changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/LoongArch/lit.local.cfg`
Purpose: Lit target gate for LoongArch. Integration role is standard harness filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Mips/lit.local.cfg`
Purpose: Lit target gate for Mips. It only suppresses the directory when Mips support is absent.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/branch-offset.s`
Purpose: checks PowerPC branch target formatting across 32/64-bit and big-/little-endian object encodings. Important symbols are `bl`, `b`, `bt`; the checks distinguish sign-extended 32-bit vs 64-bit printed addresses. Integration role is branch offset pretty-printing independent of object endianness; risk is address-width formatting changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/debug-vars.s`
Purpose: PowerPC64 analogue of the ARM `--debug-vars` test, using DWARF4 with function descriptors in `.opd`. Important pieces are `foo`, `bar`, `.debug_loc*`, location expressions using `DW_OP_regx` for PowerPC registers, and expected variable overlays showing `S3/S4/S5`. Integration role is cross-target coverage for debug-var rendering and PPC-specific register naming; risk is high brittleness from `.opd`, register-number mapping, and column layout.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/lit.local.cfg`
Purpose: Lit gate for PowerPC ELF objdump tests. Integration role is standard target filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/mcpu.s`
Purpose: verifies objdump defaults to `--mcpu=future` on PowerPC so newer instructions like `pld` decode by default, while older `--mcpu=pwr9` leaves them unknown. Key symbol is `_start`; the same source is assembled for both `powerpc64le` and `powerpc`. Integration role is default CPU policy in disassembly; risk is intentional policy shifts.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/branches.s`
Purpose: checks symbolized branch/jump/call targets for many RISC-V forms, including compressed branches and far calls, with `-M no-aliases`. Key symbols are `foo`, `.Llocal`, `bar`, `far`; important instructions include `beq*`, `c.beqz`, `jal`, `c.jal`, `c.j`, `call`, `jalr`. Integration role is target computation and alias suppression; risk is compressed-instruction formatting drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/lit.local.cfg`
Purpose: Lit gate for RISCV. Integration role is directory-level target filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-absolute.s`
Purpose: verifies absolute `.option arch, rv64gc_v` emits a parseable ISA mapping symbol and objdump uses it for region-local decoding. Key pattern is `nop`, then V-enabled `vadd.vv`, then `nop` after `.option pop`. Integration role is per-region ISA switching driven by mapping symbols; risk is normalization/parsing of emitted arch strings.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-data.s`
Purpose: exercises interaction between ISA mapping symbols and `$d` data mapping symbols inside a V-enabled region. Important steps are entering `+v`, emitting `vadd.vv`, embedding `.word 0xdeadbeef`, then ensuring a later `vadd.vv` still decodes. Integration role is region decoder state management across code/data transitions; risk is losing ISA context after data.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-disassemble-symbols.s`
Purpose: checks that `--disassemble-symbols` still respects region-local ISA mapping symbols. Two globals, `in_v` and `outside_v`, point to identical/related encodings but only the V-region one should decode as `vadd.vv`. Integration role is disassembly-range filtering plus ISA-region lookup; risk is symbol-selected disassembly bypassing mapping-symbol state.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-disassembly.s`
Purpose: main regression for per-region ISA decoding using `$x<ISAString>` mapping symbols, including cache reuse across multiple V-enabled regions. It alternates base-ISA `nop`/raw V encodings with `.option arch, +v` regions. Integration role is core region decoder behavior; risk is any change in ISA cache, region segmentation, or normalized arch parsing.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-mattr-add.s`
Purpose: proves command-line `--mattr` is layered on top of a region’s ISA mapping symbol when non-conflicting, allowing an otherwise unknown Xqcilia instruction to decode. Important content is a 6-byte `.insn` and two runs with/without `--mattr=+xqcilia`. Integration role is merging dynamic disassembler features with object-local ISA state; risk is feature-set merge policy.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-mattr-conflict.s`
Purpose: opposite case to the previous file: conflicting `--mattr=+zfinx` should be dropped for a region advertising `+f`, so `fadd.s` still prints with FPR names. Important config is `.option arch, +f` and a single `fadd.s`. Integration role is conflict resolution between CLI features and mapping-symbol ISA; risk is silent policy changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-multi-section.s`
Purpose: verifies ISA mapping state is section-local. `.text.a` contains a V-enabled region followed by base `nop`; `.text.b` starts with raw V bytes that must stay `<unknown>` until it explicitly enables `+v`. Integration role is per-section storage of mapping-symbol regions; risk is cross-section leakage.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-rvc.s`
Purpose: checks that `.option rvc`/`.option norvc` mapping symbols switch compressed decoding on and off per region. The same logical `nop` should alternate between 4-byte base encoding and `c.nop`. Integration role is per-region C-extension enablement; risk is decoder-width state not resetting correctly.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/multi-instr-target.s`
Purpose: tests multi-instruction target reconstruction for `auipc`/`jalr` pairs, including invalidation when the target register is clobbered or a terminator intervenes. Key labels are numbered locals `1:`/`2:` and symbol `bar`. Integration role is stateful operand symbolization across instruction streams; risk is stale register-tracking.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/riscv-attributes.s`
Purpose: validates how objdump handles `.riscv.attributes` arch strings: malformed/noncanonical base ISA should error, unknown version numbers should be tolerated, and unknown extension names should not break ordinary decoding. The file is split into several mini-sources via `split-file`. Integration role is attribute parsing and diagnostics; risk is parser strictness changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/riscv-vendor-reloc.s`
Purpose: checks vendor-specific relocation name resolution when `R_RISCV_VENDOR` prefixes a custom relocation, and fallback behavior when pairing is invalid or vendor unknown. Important symbols/vendors are `QUALCOMM`, `ANDES`, `UNKNOWN_VENDOR`, and custom relocations like `R_RISCV_CUSTOM192`. Integration role is relocation post-processing in both `-r` and `-dr` modes; risk is pairing logic tied to psABI rules and relocation ordering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/tag-riscv-arch.s`
Purpose: verifies that `Tag_RISCV_arch` alone can enable decoding of vector, float, and double instructions. Key configuration is `.attribute 5, "rv64gcv"` and instructions `vsetvli`, `fadd.s`, `fld`, `fmul.d`, `vfsub.vv`. Integration role is attribute-driven feature enabling in linked or attribute-rich objects; risk is arch-string parser behavior.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/SystemZ/lit.local.cfg`
Purpose: Lit gate for SystemZ ELF objdump tests. Integration role is standard target filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/data-vs-code-priority.s`
Purpose: ensures code symbols win over object symbols when both share an address, and that both `STT_FUNC` and `STT_NOTYPE` count as code for disassembly headings. Key symbol pairs are `A1function/B1object`, `A2object/B2function`, `A3notype/B3object`, `A4object/B4notype`. Integration role is symbol-priority heuristics during disassembly; risk is sorting/type-precedence regressions.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/Inputs/out-of-section-sym.s`
Purpose: tiny assembler input used with an external linker script to create symbols like `_ftext`/`_fdata` outside section bounds. Only `_start: ret` is present in-source; most behavior comes from the commented linker script. Integration role is as a fixture for symbol-range edge cases; risk is external-tool dependence rather than source complexity.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/AArch64/Inputs/arm64e.macho.yaml`
Purpose: minimal Mach-O YAML fixture with AArch64 CPU type/subtype values, apparently to represent an `arm64e`-style file header. It has no load commands or sections, so the file mainly tests header parsing paths. Risk is low but the usefulness is entirely in the CPU metadata.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/AArch64/aliases.s`
Purpose: checks AArch64 alias printing on Mach-O, specifically `mov w1, w2` versus `orr w1, wzr, w2`, and invalid option diagnostics. Important config is `--macho`, `-M no-aliases`, `--disassembler-options=no-aliases`, and the bad `-M unknown` case. Integration role is Mach-O disassembler-option handling; risk is CLI error-text drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/AArch64/arm64_32.s`
Purpose: verifies Mach-O arm64_32 object support in both disassembly and private-header printing. The only instruction is `ldr x0, [x2]`, and the header check expects `MH_MAGIC ARM64_32 V8`. Integration role is file-format/header decoding for Apple’s arm64_32 ABI; risk is header-string formatting changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/AArch64/lit.local.cfg`
Purpose: Lit gate for Mach-O AArch64 tests. Integration role is target filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/AArch64/macho-zerofill.s`
Purpose: checks disassembly output for Mach-O zerofill sections, ensuring objdump prints an ellipsis instead of garbage bytes. Key directive is `.zerofill __DATA,__common,_data64unsigned,472,3`. Integration role is section-dump handling for non-backed storage; risk is section-printing policy changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/ARM/lit.local.cfg`
Purpose: Lit gate for Mach-O ARM tests. Integration role is harness filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/arm64-disassembly-color.s`
Purpose: tests ANSI colorized AArch64 disassembly in both generic and `--macho` code paths. The instruction stream is simple arithmetic/load/store; the real assertions pin escape sequences for registers and immediates under `--disassembler-color=on/off/terminal`. Integration role is terminal-color rendering, not decoding; risk is high brittleness to palette or spacing changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/atom-info.yaml`
Purpose: YAML Mach-O dylib fixture that contains an `LC_ATOM_INFO` load command and enough surrounding structure to let both `llvm-objdump -p` and `llvm-otool -l` report it. Important data are real-looking segment/load-command layouts and link-edit payloads. Integration role is private-header/load-command parsing for newer Mach-O metadata; risk is mostly in YAML fidelity and command naming.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/build-version.yaml`
Purpose: checks pretty-printing of `LC_BUILD_VERSION` in both symbolic (`platform ios`, `tool clang`) and short numeric modes. Important fields are `platform: 2`, `minos`, `sdk`, and one tool entry. Integration role is load-command decoding/formatting; risk is string mapping changes for platforms/tools.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/disassemble-arm64-tlv-modifers.s`
Purpose: verifies Mach-O AArch64 disassembly preserves TLV relocation modifiers (`@TLVPPAGE`, `@TLVPPAGEOFF`) and relocation dumps show matching relocation types. Key instructions are `adrp`, `ldr`, and `add` against `_var`. Integration role is relocation-aware operand pretty-printing; risk is that generic disassembly and Mach-O-specialized disassembly diverge.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/lit.local.cfg`
Purpose: Lit gate for the generic Mach-O directory, notably keyed on `"X86"` even though the directory contains mixed Mach-O tests. Integration role is broad harness gating; study note: this file is easy to misread because subdirectories add their own stricter gates.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/maccatalyst-build-version.yaml`
Purpose: variant of the build-version test for `platform: 6`, expected to print `macCatalyst`. It uses the same minimal Mach-O structure as the iOS case. Integration role is platform-name mapping coverage; risk is only string-table/presentation drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/Offloading/Inputs/binary.yaml`
Purpose: Offload container fixture with multiple members for OpenMP bitcode and cubin images plus one `IMG_None`/`OFK_None` case. Important metadata keys are `triple` and `arch` values like `gfx908`, `gfx90a`, `sm_52`, `sm_70`. Integration role is testing offloading container introspection in tools; risk is mainly schema compatibility.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/Offloading/Inputs/inner.yaml`
Purpose: smaller nested offload fixture with two OpenMP bitcode members for synthetic `x-y-z` triples and `arch1/arch2`. Integration role is likely recursive or nested offload parsing support. Risk is low and schema-bound.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/Offloading/Inputs/malformed.yaml`
Purpose: intentionally malformed offload YAML with absurd `EntryOffset` and embedded cubin payload `deadbeef`. Important fields are still structurally valid enough to reach parser/validator code. Integration role is error-path coverage for offload container parsing; risk is parser hardening changing exact failure behavior.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/debug-inlined-functions.cc`
Purpose: source used to generate inline-debug-info assembly: `bar` computes `sum` and `mul`, `foo` calls `bar`. Important symbols are local variables `sum`, `mul`, `result` and the callsite `bar(a, b)` that becomes inlined under optimization. Integration role is as semantic source for `--debug-inlined-funcs` and combined debug-var overlays.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/simple-executable-x86_64.yaml`
Purpose: synthetic ELF executable with `.text`, `.anothertext`, `.eh_frame`, `.data`, and symbol table entries used by several section-name and disassembly tests. Important symbols are `foo`, `main`, `a`, and object `somedata` placed inside executable bytes. Integration role is a reusable executable fixture; risk is that many tests depend on its exact section layout and addresses.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/source-interleave-header1.h`
Purpose: tiny header returning `a + 1`; used to create same-line/multi-file debug-line scenarios. Integration role is source interleave fixture content. Risk is any edit changes header inlining and line mapping.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/source-interleave-header2.h`
Purpose: companion header returning constant `4`. It exists only to provide a distinct second file for line/source interleave tests.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/source-interleave-same-line-different-file.c`
Purpose: includes the two headers on separate lines and otherwise contains no code. Integration role is generating debug info where same logical output may refer to different source files. Risk is dependent on compiler include-line behavior.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/source-interleave-x86_64.c`
Purpose: x86_64 analogue of the Hexagon source-interleave input, with global `a`, `foo`, and `main` using pointer dereference. Integration role is source/line disassembly fixtures. Risk is tied to compiler-generated line tables.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/debug-inlined-functions.s`
Purpose: comprehensive test for `--debug-inlined-funcs` on x86_64, including unicode/ascii modes, demangling, `limits-only`, custom indent, and combined `--debug-vars`. Important symbols are mangled `_Z3barii`, `_Z3fooii`, the inlined-subroutine DWARF5 tree, and loclists using entry-value expressions. Integration role is the main golden test for inline-stack rendering in objdump; risk is very high because both DWARF structure and output columns are pinned.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/demangle.s`
Purpose: checks `--demangle` affects symbol-table, relocation, and inline-disassembly relocation printing for x86_64 ELF. Important symbol is `_Z3foov`; the relocation to `_Z3foov@PLT` should print `foo()`. Integration role is demangler plumbing across multiple output modes; risk is exact relocation formatting.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-align.s`
Purpose: validates column alignment in x86 disassembly with and without raw bytes, including long instructions and `<unknown>`. Key instructions are `retq`, RIP-relative `movq`, `movabs`, `lwpval`, `lwpins`, and trailing `.word 0xffff`; tabs are normalized through `tr '\t' '|'`. Integration role is presentation/layout stability; risk is purely formatting brittleness.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-code-data-mix.s`
Purpose: ensures x86 objdump stops disassembling when it reaches an object symbol `bar` and dumps the trailing string bytes as data. Important symbols are function `foo` and object `bar`. Integration role is code-vs-data classification based on symbol type; risk is heuristic regressions.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-color.s`
Purpose: tests ANSI colorized x86 disassembly in both AT&T and Intel syntax. The instruction sequence is chosen to exercise register, memory, and immediate coloring. Integration role is syntax-aware color rendering; risk is escape-sequence/palette formatting drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-gdtls.s`
Purpose: checks display of a TLS General Dynamic sequence with ignored/undisplayed prefix nuances. Important symbols are `PR48901` and TLS variable `bar` in `.tdata`; comments note that `data16` prefixes should ideally be shown. Integration role is regression coverage for a previously problematic x86 TLS pattern; study note: the TODO marks a known output limitation.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-print-comments.s`
Purpose: verifies ordinary disassembler comments (immediate hex explanations) coexist with `--debug-vars` overlays. Important pieces are `foo`, variable `bar` described only via hand-written DWARF4 `.debug_abbrev/.debug_info`, and the `cmpl $0x12345678` comment. Integration role is overlay column arbitration between comments and debug-vars; risk is compact but format-sensitive hand-authored DWARF.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-section-name.s`
Purpose: ensures `llvm-objdump -d` prints the section name header before disassembly, using a reusable YAML executable. Integration role is tiny coverage for section-header text in output; risk is minimal.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-bbaddrmap-disassemble-symbolize-operands.yaml`
Purpose: large executable ELF fixture for `--symbolize-operands` with `SHT_LLVM_BB_ADDR_MAP`, including separate-text-section and shared-map variants. Important structures are `.llvm_bb_addr_map.*` sections with BB IDs/metadata/ranges, symbols `foo`, `foo.cold`, `bar`, `symbol`, and both ATT/Intel expected `<BB*>` labels. Integration role is basic-block label synthesis from addr maps; risk is YAML complexity and sensitivity to map semantics.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-bbaddrmap-symbolize-relocatable.yaml`
Purpose: relocatable-object counterpart to BB addr map symbolization, plus a second malformed doc that lacks a relocation section and should warn. Important parts are `.llvm_bb_addr_map`, `.rela.llvm_bb_addr_map`, symbol/value pairs `a`, `c`, `h`, `h1`, and the warning text. Integration role is relocation-assisted address resolution for addr maps in ET_REL files; risk is relocation/index bookkeeping.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-disassemble-symbol-references.yaml`
Purpose: tests how disassembly annotates branch/memory references with symbol names in ET_EXEC and ET_REL cases. Important cases are a call to an address with a symbol, a call to an address without a symbol, and a RIP-relative memory operand to `data1`; the relocatable doc shows when section-local symbol matches are chosen and relocation targets are not. Integration role is symbol lookup policy in operand comments; risk is subtle precedence rules.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-disassemble-symbololize-operands.yaml`
Purpose: executable ELF fixture for `--symbolize-operands` without BB addr maps, expecting synthetic local labels `<L0>/<L1>` and global variable `<symbol>`. Important sections are `.text` and `.data`, and the test also reruns with `--adjust-vma=0x2000`. Integration role is operand symbolization from raw control flow and symbol tables; risk is typo-prone naming and VMA-adjust interactions.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-pgoanalysismap.yaml`
Purpose: tests `--symbolize-operands` with `SHT_LLVM_BB_ADDR_MAP` sections that also carry PGO analyses: entry counts, block frequencies, successor probabilities, and pretty-print mode. Important structures are `Feature` bits `0x1/0x3/0x7`, `PGOAnalyses`, `PGOBBEntries`, and warning behavior when `--pretty-pgo-analysis-map` is used without `--symbolize-operands`. Integration role is advanced annotation rendering on top of BB maps; risk is schema-heavy and formatting-heavy.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/function-sections-line-numbers.s`
Purpose: reduced DWARF5 test ensuring `--line-numbers` associates each function-section with its own source line when `-ffunction-sections` is used. Important pieces are `.text._Z2f1v`, `.text._Z2f2v`, DWARF5 compile-unit ranges via `.debug_rnglists`, and line-table entries. Integration role is line-table/range resolution across split text sections; risk is DWARF5 range/address table interpretation.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/invalid-macho-build-version.yaml`
Purpose: negative Mach-O test where `LC_BUILD_VERSION` has invalid sizing (`cmdsize: 80`, `ntools: 0`) relative to expected structure. Integration role is parser robustness/error handling for private-header dumping. Risk is only diagnostic-path drift.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/lit.local.cfg`
Purpose: Lit gate for x86 objdump tests. Integration role is target filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/print-imm-hex.s`
Purpose: checks precedence and effect of `--print-imm-hex` vs `--no-print-imm-hex` on x86 disassembly. The instruction mix mirrors the alignment test so both immediates and comments vary. Integration role is CLI formatting control for immediates; risk is mostly output-string changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/print-symbol-addr.s`
Purpose: verifies symbol headings include addresses under `-D`, and omit them under `--no-leading-addr/--no-addresses`, for both i386 and x86_64. Important symbols are `foo`, `bar`, and the `.data` section. Integration role is heading/address formatting policy; risk is minimal but whitespace-sensitive.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/section-index.s`
Purpose: checks section-header output includes section indices and that `--section=.bar` reports the correct index only for the selected section. Important sections are `.foo`, `.bar`, `.zed`. Integration role is section-table presentation and filtering; risk is low.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/syntax-mode.s`
Purpose: validates AT&T vs Intel syntax selection and precedence rules for `-M`, `--disassembler-options`, and internal `--x86-asm-syntax`. Important instructions are `movw`, `imull`, `leaq`, chosen for visible syntax differences. Integration role is option parsing and syntax formatter selection; risk is command-line precedence behavior.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/XCOFF/lit.local.cfg`
Purpose: Lit gate for XCOFF tests, keyed on PowerPC support. Integration role is harness filtering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/dwarf_invalid.yaml`
Purpose: negative option-parsing test for `--dwarf=bad_value`. The ELF content is minimal because only CLI validation matters. Integration role is option enum validation; risk is only diagnostic wording.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/macho-stabs-in-syms.yaml`
Purpose: checks `--syms` survives Mach-O stabs entries whose `n_sect` is out of normal range, since stabs repurpose fields. Important structure is the first `NameList` entry with `n_type: 0x64` and `n_sect: 42`. Integration role is robust symbol-table printing for Mach-O debug symbols; risk is crash/validation regressions.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/mllvm.s`
Purpose: verifies `llvm-objdump` forwards `-mllvm` arguments to the disassembler option parser, using x86 Intel syntax as proof. The only instruction is `leaq 5(%rsi,%rdi,4), %rax`. Integration role is CLI plumbing between front-end tool flags and LLVM backend options; risk is option forwarding behavior.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/multiple-symbols-mangling.s`
Purpose: shows tie-breaking between multiple same-address symbols is based on raw names, not demangled names. Important symbols are `aaaa` and `_Z4bbbbv`; with `--show-all-symbols` and `--demangle`, order should still reflect raw sorting. Integration role is symbol-order policy under demangling; risk is sorting changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/multiple-symbols.s`
Purpose: comprehensive test for `--disassemble-symbols` and `--show-all-symbols` with multiple same-address symbols and ARM/Thumb mapping symbols. Important symbols are `aaaa/bbbb` on Arm, `cccc/dddd` on Thumb, plus implicit `$a/$t` mapping symbols. Integration role is disassembly-range selection, symbol heading selection, and mixed-mode decoding together; risk is interplay between filtering and mapping-symbol handling.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/Inputs/line-numbers.yaml`
Purpose: linked WASM fixture carrying `.debug_info`, `.debug_abbrev`, `.debug_ranges`, `.debug_line`, and `name` sections so objdump can print source lines for exported functions `foo` and `bar`. Important content is fixed binary offsets in code/custom sections. Integration role is as golden linked input for wasm line-number tests; risk is that linker/custom-section layout changes require wholesale updates.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/dylink-symbol-table.yaml`
Purpose: checks symbol-table printing for a `dylink.0` WebAssembly binary with imported/exported functions/globals and a weak export. Important names are `my_func_export`, `my_global_export`, and `weak_var`; `dylink.0` carries `ExportInfo` with `BINDING_WEAK`. Integration role is wasm symbol classification across CODE/DATA/GLOBAL; risk is name/source precedence.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/line-numbers.s`
Purpose: source-side wasm line-number test for both object and linked output. It defines `foo` and `bar` with explicit `.functype` bodies; run lines assemble with `-g`, then link via the YAML fixture from the previous file. Integration role is end-to-end DWARF line rendering for wasm; risk is absolute code offsets in the linked case.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/linked-symbol-table-namesec.yaml`
Purpose: tests that linked wasm symbol-table names come from the `name` custom section for imported/exported/local functions, globals, and data segments. Important names are `my_func_import_name`, `my_func_export_name`, `my_func_local_name`, `my_global_*`, and `my_datasegment_name`. Integration role is symbol naming across wasm namespaces; risk is precedence between export names and name-section names.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/lit.local.cfg`
Purpose: Lit gate for WebAssembly objdump tests. Integration role is target filtering.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/dm.c`
Purpose: small C source for optimization-report fixtures: `foo` conditionally calls external `bar` or loops forever; `quack` and `quack2` call `foo` with constants. Important control-flow shape is the infinite loop in the `else` branch. Integration role is as input semantics for inline/vectorize remark YAML; risk is edits invalidating remark coordinates.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/dm.yaml`
Purpose: optimization remark fixture matching `dm.c`, covering inline `NoDefinition`, `CanBeInlined`, `Inlined`, and loop-vectorize missed remarks. Important metadata are `Pass`, `Name`, `DebugLoc`, `Function`, and structured `Args`. Integration role is report-generator input; risk is dependence on exact filenames/line numbers.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/or.c`
Purpose: source for richer opt-report cases: external `bar`, wrapper `foo`, included header `or.h`, vectorizable loops, and repeated `foo()/bar()` calls. Important constructs are one large and one small conditional-update loop. Integration role is generating remarks from both source file and included header; risk is line-number coupling with `or.yaml`.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/or.h`
Purpose: header-defined function `TestH` mirroring `Test` from `or.c` so reports can exercise included-file locations. It repeats the vectorizable loops and multiple call sites. Integration role is header-location coverage for report rendering.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/or.yaml`
Purpose: rich optimization-remark fixture for `or.c/or.h`, mixing inline misses/passes, full unroll remarks, and vectorization passes in both translation-unit and header locations. Important coverage is repeated `foo` callsites with different columns plus separate `Test` and `TestH`. Integration role is a broad golden input for report summarization/grouping; risk is high coupling to exact file/line metadata.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q.c`
Purpose: simple loop-over-call source where `foo` repeatedly calls external `bar`, and `quack`/`quack2` call `foo(4)`. Integration role is baseline for inline + full-unroll + vectorize-missed reporting. Risk is only line-number coupling.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q.cpp`
Purpose: C++ version of `q.c`, enabling mangled-name remark testing. Source structure is otherwise identical. Integration role is generating C++-mangled functions referenced in `qx.yaml`.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q.yaml`
Purpose: remark fixture for `q.c`, showing inline of `foo` into both callers, full unroll of the fixed trip count, and vectorization misses due to call instructions. Important metadata are costs/thresholds and duplicate patterns for `quack`/`quack2`. Integration role is standard report input; risk is exact-metric drift if optimization heuristics change.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q2.c`
Purpose: nested-loop variant where `foo` has two loops over `bar`. Important shape is `for i` containing `for j`, both bounded by `n`. Integration role is driving remark cases for nested-loop unrolling/vectorization.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q2.yaml`
Purpose: remark fixture for `q2.c`, including two `FullyUnrolled` remarks per caller, one for each loop level, plus vectorization miss on the inner call-containing loop. Integration role is exercising multiple remarks within one function and differing `DebugLoc` columns. Risk is report grouping complexity.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q3.c`
Purpose: variant of `q.c` where `quack` calls `foo(4)` and `quack2` calls `foo(8)`, so unroll counts differ. Integration role is testing report rendering when one callsite specializes to a different trip count.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/q3.yaml`
Purpose: remark fixture for `q3.c`, identical structure to `q.yaml` except `quack2` gets `UnrollCount: 8`. Integration role is ensuring per-callsite specialization is preserved in reports; risk is optimization-heuristic drift.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/qx.yaml`
Purpose: C++/mangled-name counterpart of `q.yaml`. Important functions are `_Z3fooi`, `_Z5quackv`, `_Z6quack2v`, and `_Z3barv`. Integration role is report formatting with mangled symbols; risk is demangling/report-name policy changes elsewhere.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/scalable.c`
Purpose: source for scalable-vectorization remarks, using `#pragma clang loop vectorize_width(4, scalable)` over a `size_t` loop multiplying `B[i]` by `42.f`. Integration role is producing remarks with scalable vector factors (`vscale x 4`). Risk is pragma/loop-location coupling.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/scalable.yaml`
Purpose: single `loop-vectorize` passed-remark fixture for `scalable.c`, notable for `VectorizationFactor: vscale x 4`. Integration role is ensuring report printers handle non-scalar VF text correctly. Risk is schema/pretty-print handling of non-integer values.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/sr2.c`
Purpose: excerpt of SQLite-style variable-length integer encoding logic with loops over `i/j` and buffer reversal. The visible function is `sqlite3PutVarint`; its loops are the likely source of optimization remarks. Integration role is semantic source for the next YAML; risk is that only part of the larger original context is shown.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/sr2.yaml`
Purpose: optimization-remark fixture with vectorized and partially unrolled loop remarks, but notably names function `sqlite3VdbeExec`, not the visible function in `sr2.c`. Integration role is likely report-input coverage rather than direct source/YAML consistency. Study note: visible mismatch between source and YAML function name is a risk worth checking if debugging test intent.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/unrl.c`
Purpose: source with two fixed-trip loops calling external `bar`, trip counts 5 and 11. Integration role is a compact full-unroll reporting input. Risk is only line-number stability.

## `sources/llvm-project/llvm/test/tools/llvm-opt-report/Inputs/unrl.yaml`
Purpose: remark fixture for `unrl.c`, combining two inline `NoDefinition` misses and two `FullyUnrolled` passes. Integration role is simple multi-loop summary coverage. Risk is heuristic drift in full-unroll thresholds.

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/corrupted.json`
Purpose: intentionally corrupted line-delimited JSON input for original debug-info preservation tooling. Important content includes malformed/truncated JSON, missing required fields (`bad-field`, `bad-bug`), mixed action records (`drop`, `not-generate`), and inconsistent metadata. Integration role is parser/validator negative testing; risk is that error handling may be nondeterministic if the parser stops at the first hard failure.

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-compressed.html`
Purpose: golden HTML output for a compressed/origin-free debugify bug report. Important structure is three tables each for location/SP/variable-location bugs plus summary tables, with “No bugs found” rows where appropriate. Integration role is exact output oracle for the HTML report generator; risk is whitespace/HTML-structure brittleness.

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-origin-reduced.html`
Purpose: golden HTML output for an origin-enabled debugify report, including a `<details>` block with a long origin stack trace. Important differences from the compressed version are the extra `Origin` column and stack trace payload. Integration role is verifying report generation when debug-location origins are preserved; risk is very high brittleness because absolute paths, stack-frame text, and HTML structure are embedded verbatim.
