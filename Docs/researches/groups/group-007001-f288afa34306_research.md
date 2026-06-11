## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-names-local-tu-bad-tu-index.yaml`
Purpose: negative `llvm-dwarfdump -verify` test for `.debug_names` local type-unit validation. Important bits: hand-authored ELF YAML, one `.debug_names` entry with a bad `DW_IDX_type_unit` reference, and `CHECK` lines asserting the exact verifier diagnostics. Dependencies/integration: `yaml2obj`, `llvm-dwarfdump`, and `FileCheck`; it exercises the verifier path that maps name-index entries back to local TUs. Risks/study notes: mostly raw section bytes, so any layout or wording change in verifier output is brittle.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-str.yaml`
Purpose: coverage for `--debug-str` dumping of `.debug_str` and `.debug_str.dwo`, including normal strings, escaping, and missing terminator warnings. Important bits: macro-substituted `[[CONTENT]]`, three separate `RUN` blocks, and `CHECK` prefixes for plain, escaped, and warning output. Dependencies/integration: `yaml2obj` builds tiny ELF objects consumed by `llvm-dwarfdump`; this is a pure formatter/diagnostic test. Risks/study notes: exact offsets and escape formatting are the contract here.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/elf-broken-reloc-target.yaml`
Purpose: negative ELF parsing test for invalid relocation target section indices. Important bits: only a `.rela.debug_info` section with `Info: 0xFF`, plus an expected “failed to get relocated section” error. Dependencies/integration: `yaml2obj` produces the malformed reloc section, `llvm-dwarfdump` surfaces the low-level object-file error. Risks/study notes: tiny but very specific to ELF `sh_info` validation behavior.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/uuid.yaml`
Purpose: Mach-O UUID display test for 64-bit objects. Important bits: explicit `LC_UUID`, `cputype/cpusubtype` matching `x86_64h`, and checks for both `-u` and `--uuid`. Dependencies/integration: `yaml2obj` emits Mach-O, `llvm-dwarfdump` prints UUID metadata rather than DWARF payloads. Risks/study notes: architecture suffix formatting `(x86_64h)` is part of the observable behavior.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/uuid32.yaml`
Purpose: 32-bit Mach-O counterpart of the UUID display test. Important bits: `magic: 0xFEEDFACE`, `LC_UUID`, and expectation that the architecture label prints as `(i386)`. Dependencies/integration: same UUID printing path as the 64-bit test, but through 32-bit Mach-O headers. Risks/study notes: useful for confirming header-width differences do not affect UUID extraction.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/verify_debug_names_compile_unit_with_dwo_id.yaml`
Purpose: regression test that a regular `DW_TAG_compile_unit` carrying `DW_AT_GNU_dwo_id` is not misclassified as a skeleton unit. Important bits: YAML-authored DWARF v5 CU, a tiny `.debug_names` naming `"int"`, and `CHECK-NOT: error`. Dependencies/integration: `yaml2obj` plus `llvm-dwarfdump --verify`; it targets `.debug_names` verifier logic around skeleton-vs-normal unit handling. Risks/study notes: the main invariant is semantic, not structural.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/verify_stmt_seq.yaml`
Purpose: verifier stress test for `DW_AT_LLVM_stmt_sequence` offsets in a hand-tampered Mach-O DWARF corpus. Important bits: multiple subprogram DIEs using both valid and invalid encodings/offsets, verbose `.debug_line` expectations, and aggregated error counts. Dependencies/integration: `yaml2obj`, `llvm-dwarfdump -verify`, and `-debug-line -verbose`; this spans line-table decoding and debug-info attribute validation. Risks/study notes: very brittle due to hard-coded offsets, duplicate-PC edge cases, and exact diagnostic text.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfutil/ELF/X86/Inputs/common.yaml`
Purpose: reusable DWARF fixture for `llvm-dwarfutil` X86 ELF tests. Important bits: one CU with class/member/base-type/pointer/variable/subprogram DIEs, plus a minimal `.text` section. Dependencies/integration: consumed by higher-level tests as a stable hand-authored object model. Risks/study notes: good reference for abbreviation-to-DIE mapping and ref4 offsets.

## `sources/llvm-project/llvm/test/tools/llvm-dwarfutil/ELF/X86/lit.local.cfg`
Purpose: local lit gate for X86-only dwarfutil tests. Important bits: marks the directory unsupported unless `"X86"` is in `config.root.targets`. Dependencies/integration: test-suite configuration only. Risks/study notes: simple target filtering, no per-file suffix customization.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/debug_info_v4.s`
Purpose: split-DWARF v4 input engineered so `.debug_info.dwo` is nearly `2^32`, to test overflow handling in `llvm-dwp`. Important bits: skeleton `.debug_info`, huge `.debug_info.dwo` length `4294967266`, `.fill` padding, and matching `.debug_abbrev.dwo`/`.debug_addr`/pubnames metadata. Dependencies/integration: assembled by `clang`-like syntax or `llvm-mc`, then packed by `llvm-dwp`; it feeds overflow regression cases. Risks/study notes: length math is the whole point, so edits around header size or padding are dangerous.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/debug_info_v5.s`
Purpose: DWARF v5 version of the overflowed split-DWARF input. Important bits: `DW_TAG_skeleton_unit`, `DW_UT_split_compile`, v5 `str_offsets` and `addr_base` forms, and huge padded `.debug_info.dwo`. Dependencies/integration: exercises v5 dwp handling of skeleton/DWO unit pairs under extreme section sizes. Risks/study notes: useful for comparing v4 GNU extensions vs v5 standard forms.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/main_v4.s`
Purpose: normal-sized companion split-DWARF v4 object for overflow packing scenarios. Important bits: skeleton CU with `DW_AT_GNU_dwo_id`, DWO CU containing `main` and base type `int`, and pubnames/pubtypes sections. Dependencies/integration: meant to be packed together with oversized DWO inputs so combined offsets can overflow. Risks/study notes: simpler than the overflowed file; good baseline for v4 skeleton/DWO structure.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/main_v5.s`
Purpose: v5 companion object for overflow tests. Important bits: `DW_TAG_skeleton_unit`, `.debug_str_offsets` tables, split compile unit plus base type DIE in `.debug_info.dwo`. Dependencies/integration: same role as `main_v4.s`, but through v5 section/index conventions. Risks/study notes: watch the difference between skeleton `.debug_info` and payload `.debug_info.dwo`.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/type_dedup_v5/a.s`
Purpose: minimal v5 DWO input for type-unit de-duplication tests. Important bits: one `DW_UT_split_type` unit with fixed type signature `5657452045627120676`, one split compile unit with DWO id `0`, and tiny abbrev table. Dependencies/integration: paired with `b.s` to verify identical type signatures are merged. Risks/study notes: intentionally omits full type DIE detail; only unit headers matter.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/type_dedup_v5/b.s`
Purpose: second de-duplication input sharing the same type signature as `a.s` but a different split compile unit ID. Important bits: same type-unit header/signature, different compile-unit signature `-1709724327721109161`. Dependencies/integration: lets `llvm-dwp` prove TU de-dup happens independently from CU identity. Risks/study notes: minimal structure means failures likely point straight at indexing/dedup logic.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/WebAssembly/lit.local.cfg`
Purpose: lit gate/config for WebAssembly `llvm-dwp` tests. Important bits: requires `"WebAssembly"` target support and narrows suffixes to `[".s"]`. Dependencies/integration: directory-level test discovery and filtering. Risks/study notes: suffix override means only assembly tests here are considered.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/WebAssembly/simple_dwo.s`
Purpose: smoke test that `llvm-dwp` preserves the WebAssembly file format when packing a `.dwo`. Important bits: `llvm-mc` with `wasm32-unknown-unknown`, `-split-dwarf-file`, then `llvm-dwp`, then `llvm-dwarfdump -v` checked for `file format WASM`. Dependencies/integration: pure end-to-end toolchain check, no actual debug payload required. Risks/study notes: intentionally empty source; all value is in object-format propagation.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_and_tu_info_section_v5.s`
Purpose: verifies `llvm-dwp` can locate both type and compile units when v5 stores them in the same `.debug_info.dwo`. Important bits: sequential `DW_UT_split_type` and `DW_UT_split_compile` headers plus a shared `.debug_abbrev.dwo`. Dependencies/integration: assembled with `-split-dwarf-file`, packed with `llvm-dwp`, inspected via `llvm-dwarfdump -debug-info -debug-tu-index`. Risks/study notes: stresses unit iteration logic more than DIE semantics.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v4.s`
Purpose: manual DWARF4 test for generating and parsing CU/TU indexes. Important bits: separate `.debug_types.dwo` TUs, one `.debug_info.dwo` CU with `DW_AT_GNU_dwo_id`, and checks for both normal and `-manually-generate-unit-index` modes. Dependencies/integration: exercises `llvm-dwp` index creation plus `llvm-dwarfdump` index display. Risks/study notes: slot numbers and offset ranges are explicitly asserted.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v5.s`
Purpose: v5 analogue of the manual CU/TU index test. Important bits: two `DW_UT_split_type` units followed by one `DW_UT_split_compile`, with expected `.debug_cu_index` version `5` and `.debug_tu_index` entries. Dependencies/integration: validates v5 DWP index layout and manual regeneration path. Risks/study notes: useful contrast with the v4 file because v5 packs TUs into `.debug_info.dwo`.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v5_invalid.s`
Purpose: negative test for DWP unit-header parsing with unsupported DWARF version `7`. Important bits: malformed units still arranged like valid TUs/CU, and checks that only warnings appear while generated indexes are still printed. Dependencies/integration: `llvm-dwp` creates the DWP, `llvm-dwarfdump -manually-generate-unit-index` must warn instead of crashing. Risks/study notes: validates graceful degradation on bad headers.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/debug_macro_v5.s`
Purpose: v5 macro-section support test for `llvm-dwp` and CU index section tables. Important bits: compile unit with `DW_AT_macros`, `.debug_macro.dwo` stream using `DW_MACRO_start_file`, `DW_MACRO_define_strx`, and `.debug_str_offsets.dwo`. Dependencies/integration: ensures macro payload is copied and indexed in `.debug_cu_index`. Risks/study notes: checks both content dumping and section-column wiring.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/empty_warning.s`
Purpose: warning path when `llvm-dwp -e` is pointed at an executable with no DWO references. Important bits: regular DWARF4 executable-style assembly and `CHECK-WARNING` for “does not contain any references to dwo files”. Dependencies/integration: end-to-end `llvm-mc`/`llvm-dwp` executable scanning logic, not DWO packing. Risks/study notes: useful to distinguish “empty input” from malformed split-DWARF input.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/incompatible_cu_index_versions.s`
Purpose: negative test for mixed CU index version handling. Important bits: a v5 split compile unit alongside a prebuilt `.debug_cu_index` header declaring version `2`, expecting `llvm-dwp` to reject the mismatch. Dependencies/integration: directly exercises DWP reader compatibility checks, not index generation. Risks/study notes: minimal manual index layout is enough to reach the version gate.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/incompatible_tu_index_version.s`
Purpose: negative test for incompatible TU index versioning against a v2 CU index. Important bits: valid-enough v4 CU, dummy `.debug_types.dwo`, `.debug_cu_index` version `2`, and `.debug_tu_index` version `5`. Dependencies/integration: proves `llvm-dwp` cross-validates CU and TU index versions in a DWP input. Risks/study notes: type-unit payload is intentionally minimal because only header compatibility matters.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/info-v5.s`
Purpose: checks `llvm-dwp` handling of DWARF5 split compile unit headers and emitted CU index ranges. Important bits: one `DW_UT_split_compile` unit with producer/name/dwo-name/variable/base-type DIEs and expected `.debug_cu_index` version `5`. Dependencies/integration: assembled to DWO, packed, then dumped with `llvm-dwarfdump -v`. Risks/study notes: a compact positive example of v5 `.debug_info.dwo` parsing.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/invalid_cu_header_length.s`
Purpose: negative parse test for a CU whose declared length exceeds the available `.debug_info.dwo` bytes. Important bits: just `.long 16` and `.short 5`, expecting “compile unit exceeds .debug_info section range”. Dependencies/integration: targets early CU header bounds checking in `llvm-dwp`. Risks/study notes: tiny repro; great for locating header-length checks.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/invalid_cu_header_length_type.s`
Purpose: negative parse test for truncated CU length field. Important bits: `.debug_info.dwo` contains only a 2-byte `.short 0`, but a 4-byte length is required. Dependencies/integration: exercises `DataExtractor`-style short-read error reporting in `llvm-dwp`. Risks/study notes: check text includes precise byte ranges.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/invalid_cu_header_version.s`
Purpose: negative parse test for truncated CU version field after a zero length word. Important bits: only `.long 0` is present, so reading `[0x4, 0x6)` fails. Dependencies/integration: another early-header parser guard in `llvm-dwp`. Risks/study notes: distinguishes length parsing from version parsing failures.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/invalid_tu_header_length.s`
Purpose: negative test for a split type unit missing its type offset. Important bits: header contains version/unit-type/addr-size/abbrev/type-signature but stops before the type offset. Dependencies/integration: `llvm-dwp` should diagnose TU header incompleteness specifically, not generically. Risks/study notes: useful when changing v5 TU header readers.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/lit.local.cfg`
Purpose: local lit config for X86 `llvm-dwp` tests. Important bits: X86 target gate and suffix list `[".test", ".cpp", ".m", ".s"]`. Dependencies/integration: controls discovery across mixed source types in the directory. Risks/study notes: broader suffix list than most sibling dirs.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/loclists.s`
Purpose: verifies `llvm-dwp` preserves `.debug_loclists.dwo` and indexes it in both CU and TU indexes. Important bits: one type unit, one compile unit, and a v5 loclists contribution with `DW_LLE_base_addressx` and `DW_LLE_offset_pair` entries. Dependencies/integration: end-to-end pack plus `llvm-dwarfdump -debug-loclists -debug-cu-index -debug-tu-index`. Risks/study notes: offset-table base math is central here.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/multiple_debug_info_sections_in_dwp.s`
Purpose: negative DWP-reader test for multiple `.debug_info.dwo` sections via COMDAT groups. Important bits: one complete unit-bearing group, one empty extra group, and a stub `.debug_cu_index`; expected error is “exactly one occurrence”. Dependencies/integration: ensures input normalization rejects ambiguous DWP layouts. Risks/study notes: COMDAT use is purely to force duplicate section names.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/no_cu_found.s`
Purpose: negative test for a DWO file that contains no compile unit. Important bits: v5 unit header uses unit type byte `12` instead of split compile/type, despite compile-unit-looking contents. Dependencies/integration: `llvm-dwp` must scan units and reject the file before packing. Risks/study notes: validates top-level unit-type classification rather than DIE tag decoding.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/rnglists.s`
Purpose: verifies `.debug_rnglists.dwo` copying and indexing. Important bits: one type unit, one compile unit, and a v5 range-list contribution using two `DW_RLE_offset_pair` entries plus an offset table. Dependencies/integration: `llvm-dwp` must preserve the section and advertise it in CU/TU index tables. Risks/study notes: mirrors `loclists.s`; good paired study target.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/tu_units_v5.s`
Purpose: positive test that `llvm-dwp` generates a TU index for v5 split type units. Important bits: two `DW_UT_split_type` units and one split compile unit with zero DWO id, plus expected slot placements in `.debug_tu_index`. Dependencies/integration: focuses on TU index generation rather than CU handling. Risks/study notes: no need for full type DIEs; unit headers drive the behavior.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/unknown-section-id.s`
Purpose: regression test against out-of-bounds handling for unknown section IDs in DWP index tables. Important bits: handcrafted `.debug_cu_index`/`.debug_tu_index` rows include IDs `0` and `9`, while known sections still point at valid info/abbrev payloads. Dependencies/integration: `llvm-dwp` should ignore unknown IDs while preserving known-section data, and `llvm-dwarfdump` should display no “Unknown” columns. Risks/study notes: targets robustness against malformed but partially valid indexes.

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/wrong-unit-type-info-v4.s`
Purpose: negative DWARF4 test for a top-level DIE that is not a compile unit. Important bits: `.debug_info.dwo` starts with abbrev code `1`, and `.debug_abbrev.dwo` maps it to `DW_TAG_string_type`. Dependencies/integration: `llvm-dwp` validates DIE tag semantics after header parsing. Risks/study notes: very small repro for “top level DIE is not a compile unit”.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/add-return.s`
Purpose: checks that `llvm-exegesis` appends `ret` when assembling a measured AArch64 snippet. Important bits: one latency-mode run for opcode `ADDv16i8`, with `CHECK` matching terminal encoding `C0035FD6`. Dependencies/integration: assembler/codegen phase only; this validates snippet epilogue generation. Risks/study notes: exact bytes depend on snippet layout but the final `ret` is the intended invariant.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/debug-gen-asm.s`
Purpose: tests debug-only assembly preview/print modes for generated snippets. Important bits: `--debug-only=preview-gen-assembly` truncation with “more instructions”, `--debug-only=print-gen-assembly` full emission, and final `ret`. Dependencies/integration: exercises exegesis debug logging rather than benchmark output schema. Risks/study notes: tied to debug log format and instruction-count summarization.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/error-resolution.s`
Purpose: regression coverage for snippet generation of tricky AArch64 operand classes that used to remain uninitialized. Important bits: opcodes using omitted operand categories like `OPERAND_SHIFT_MSL`, `OPERAND_PCREL`, and implicit immediates, with checks that no initialization error appears and that throughput YAML shows concrete operands. Dependencies/integration: probes exegesis operand-resolution logic across latency and inverse-throughput modes. Risks/study notes: broad but brittle because it relies on exact synthesized operand values like `i_0x108` and `i_0x0`.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/immediates.s`
Purpose: sanity test that immediate operands are materialized in benchmark YAML. Important bits: `EXTRWrri` prepared-and-assembled snippet must render an `i_0x1` immediate. Dependencies/integration: a small check on operand serialization in exegesis output. Risks/study notes: helpful minimal repro for immediate formatting regressions.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/latency-by-opcode-name.s`
Purpose: standard latency-mode smoke test by opcode name on AArch64. Important bits: expects `ADDXrr` in YAML with register initial values present. Dependencies/integration: requires actual executable/latency-measurable AArch64 host feature flags. Risks/study notes: intentionally does not overconstrain operand aliasing.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/lit.local.cfg`
Purpose: lit gating for AArch64 exegesis tests. Important bits: requires both AArch64 target support and an AArch64 host triple. Dependencies/integration: prevents runtime-sensitive exegesis tests from running cross-host. Risks/study notes: host restriction is stricter than compile-only tests elsewhere.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/loop-register.s`
Purpose: checks loop repetition mode uses the expected loop register/save-restore sequence. Important bits: debug-only assembly output should show `str x19`, `mov x19, #10000`, `subs`, `b.ne`, `ldr x19`, `ret`. Dependencies/integration: validates the loop repetitor’s register-allocation convention. Risks/study notes: marked unsupported broadly because stage2 builds can perturb prologue generation.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/no-aliasing-ld-str.s`
Purpose: ensures printed disassembly does not alias generated instructions to misleading `ld*`/`st*` mnemonics. Important bits: dump object to disk for `FMOVWSr`, disassemble with `llvm-objdump`, then `CHECK-NOT` on `ld[1-4]`/`st[1-4]`. Dependencies/integration: tests assembly/disassembly naming stability rather than benchmark values. Risks/study notes: disabled for unstable snippet-generation failures.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/print-assembled-snippet.s`
Purpose: verifies `assembled_snippet` hex extraction across Linux and two Windows AArch64 triples. Important bits: fixed input snippet `add x0, x0, x1`, explicit `DEFREG`s, and identical expected hex on all three triples. Dependencies/integration: exercises snippet repetition plus object-to-hex extraction. Risks/study notes: exact bytes encode both register init and repeated body, so intentional repetitor changes require test updates.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/setReg_init_check.s`
Purpose: wide coverage for register-class initialization codegen on AArch64. Important bits: many opcodes chosen to force PPR/ZPR/FPR/FPCR/NZCV/FFR and multi-register classes, with disassembly checks for instructions like `ptrue`, `movi`, `msr`, `setffr`, and `casp/st1`. Dependencies/integration: stresses exegesis register setup emission before the measured instruction. Risks/study notes: one of the better files for learning AArch64-specific register initialization policies.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/latency-GPR64.s`
Purpose: latency-mode smoke test for a 64-bit MIPS GPR opcode. Important bits: expects YAML for `AND64` and at least one `_64` register initialized to zero. Dependencies/integration: requires measurable MIPS execution support. Risks/study notes: minimal schema/initialization check only.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/latency-by-opcode-name.s`
Purpose: basic MIPS latency-by-opcode-name coverage. Important bits: `ADD` appears in YAML with register initialization data. Dependencies/integration: same general exegesis latency path as other architectures. Risks/study notes: closest MIPS analogue to the AArch64/X86 smoke tests.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/lit.local.cfg`
Purpose: lit gate for MIPS exegesis tests. Important bits: unsupported unless `"Mips"` exists in configured targets. Dependencies/integration: target-only filter, no host restriction. Risks/study notes: indicates these tests do not require native MIPS host execution by default.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/print-assembled-snippet.s`
Purpose: assembled-snippet hex extraction test for 32-bit and 64-bit MIPS Linux triples. Important bits: hand-written `add $2, $5, $4` and expected identical hex across both triples. Dependencies/integration: validates exegesis snippet materialization and hex serialization on MIPS. Risks/study notes: good check that pointer width does not alter this snippet’s encoding path.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/latency-by-opcode-name.s`
Purpose: PowerPC latency-mode smoke test. Important bits: `ADD8` assembled/measured on `powerpc64le-unknown-linux-gnu` with `pwr8`, and YAML must include register initialization. Dependencies/integration: exercises the PPC backend’s standard latency path. Risks/study notes: uses `assemble-measured-code`, so it is stronger than a pure prepare-only test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/lit.local.cfg`
Purpose: lit gate for PowerPC exegesis. Important bits: requires PowerPC target support and a PowerPC host triple. Dependencies/integration: prevents native-execution tests from running cross-host. Risks/study notes: mirrors the AArch64 host gating pattern.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/print-assembled-snippet.s`
Purpose: verifies assembled-snippet hex extraction on `powerpc64le`. Important bits: input `add 3, 4, 3`, `DEFREG` annotations, and expected hex including trailing padding/return sequence. Dependencies/integration: checks repetitor output and object-byte recovery on PPC. Risks/study notes: exact bytes are especially sensitive to ABI/prologue conventions.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/unsupported-opcode.s`
Purpose: negative test for unsupported pseudo/custom-inserter opcodes in exegesis. Important bits: `SELECT_I8` should fail with `Unsupported opcode: isPseudo/usesCustomInserter`. Dependencies/integration: validates front-end opcode filtering before snippet generation. Risks/study notes: tiny but important guardrail for opcode enumeration.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-extension-A.s`
Purpose: checks latency-mode snippet generation for several RISC-V atomic-extension opcodes under `-mattr=+a`. Important bits: `AMOAND_D`, `AMOADD_W`, `AMOMAXU_D`, `AMOMIN_W`, `AMOXOR_D` each must show sensible operand tying and register init. Dependencies/integration: exercises extension-aware opcode availability and snippet synthesis. Risks/study notes: strong signal when `+a` gating or operand tying breaks.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-extension-C.s`
Purpose: coverage for compressed-extension opcodes under `-mattr=+c`. Important bits: checks several `C_*` opcodes render with explicit immediate placeholders and plausible register selections. Dependencies/integration: validates extension gating and compressed-instruction operand printing. Risks/study notes: good source for how exegesis serializes compressed opcodes into YAML.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-load.s`
Purpose: latency-mode coverage for loads and special cases on RISC-V. Important bits: normal load opcodes must serialize with `X10` base/dest patterns, `LUI` must report no serial strategy, and `LR_W_RL` requires `+a`. Dependencies/integration: touches both successful snippet synthesis and expected strategy failure behavior. Risks/study notes: heterogeneous checks make it a useful broad regression file.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-opcode-name-FADD_D.s`
Purpose: latency smoke test for floating-point extension opcode `FADD_D`. Important bits: requires `-mattr=+d`, expects rounding-mode immediate `i_0x7`, and floating register initialization. Dependencies/integration: validates F-extension/D-extension operand handling in exegesis. Risks/study notes: the rounding-mode operand is the notable nontrivial field.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/lit.local.cfg`
Purpose: lit gate for RISC-V exegesis tests. Important bits: unsupported unless `"RISCV"` target is built. Dependencies/integration: target-level filtering only. Risks/study notes: unlike AArch64/PPC/X86 dirs, no host-triple restriction here.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/set-reg-init-check.s`
Purpose: checks emitted initialization code for RISC-V floating-point registers in object disassembly. Important bits: `FADD_D` with `+d` should cause `li x30, 0x0` followed by `fcvt.d.w` into an F register. Dependencies/integration: validates register setup lowering rather than benchmark YAML. Risks/study notes: simple, architecture-specific equivalent of AArch64’s large init test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/dummy-perf-counters-subprocess.s`
Purpose: negative test for incompatible exegesis flags. Important bits: `-execution-mode=subprocess` combined with `-use-dummy-perf-counters` must error. Dependencies/integration: command-line validation layer only. Risks/study notes: helps document supported execution-mode/perf-counter combinations.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-PBLENDVBrr0.s`
Purpose: regression for inverse-throughput snippet generation of a tied-operand SSE opcode with upper-SSE registers disabled. Important bits: expects four explicit `PBLENDVBrr0` instructions, each tying dest and lhs and restricting registers to `XMM0-7`. Dependencies/integration: exercises loop repetitor plus x86-specific register filtering. Risks/study notes: operand tying and register-class restriction are the main contracts.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-by-opcode-name.s`
Purpose: basic inverse-throughput smoke test on X86. Important bits: `ADD32rr` should appear in YAML for both duplicate and loop repetition modes. Dependencies/integration: standard inverse-throughput reporting path. Risks/study notes: intentionally minimal.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-disable-upper-sse-registers.s`
Purpose: checks `-x86-disable-upper-sse-registers` constrains snippet registers to `XMM0-7`. Important bits: four `ADDPSrr` instructions in loop mode, all matching that reduced register set. Dependencies/integration: x86 register-selection policy in inverse-throughput mode. Risks/study notes: good canary for AVX/SSE register allocation changes.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-prepare-all-snippets-exhaustively.s`
Purpose: stress test that exhaustive inverse-throughput snippet preparation does not crash. Important bits: `-opcode-index=-1`, huge `--max-configs-per-opcode`, and no `FileCheck`. Dependencies/integration: broad coverage of snippet-generator search space. Risks/study notes: runtime-sensitive, Linux-only by comment, and intentionally non-deterministic in output volume.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-prepare-all-snippets.s`
Purpose: cheaper non-exhaustive variant of the previous smoke test. Important bits: same all-opcodes flow but `--max-configs-per-opcode=1`. Dependencies/integration: validates wide traversal quickly. Risks/study notes: useful for catching crashes without depending on exact benchmark counts.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/cpu-pinning-execution-mode.s`
Purpose: negative test that in-process execution mode rejects benchmark CPU pinning. Important bits: expects explicit error for `--benchmark-process-cpu=0` with `-execution-mode=inprocess`. Dependencies/integration: command-line policy check around execution backends. Risks/study notes: small but important subprocess-vs-inprocess distinction.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/cpu-pinning.s`
Purpose: positive test that subprocess CPU pinning still produces latency measurements. Important bits: `--benchmark-process-cpu=0` with `-execution-mode=subprocess`, checked only for a measurement record. Dependencies/integration: exercises subprocess launcher plus perf measurement. Risks/study notes: intentionally loose because exact numeric latency is unstable.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/dump-object-to-disk.s`
Purpose: verifies when exegesis advertises dumped objects and whether `assembled_snippet` generation depends on benchmark phase. Important bits: multiple runs across repetition modes and phases, `CHECK-ON/OFF` for helper text, custom dump filename, and disassembly containing `addps`/`retq`. Dependencies/integration: covers codegen, file emission, and user-facing diagnostics. Risks/study notes: broad but high-value regression file for phase behavior.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-CMOV32rr.s`
Purpose: latency-mode test for condition-code immediate handling in `CMOV32rr`. Important bits: duplicate, loop, and min repetition modes all must print a `CMOV32rr ... i_0x...` form. Dependencies/integration: validates snippet generation for flag-dependent instructions. Risks/study notes: exact chosen condition code is intentionally unconstrained.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-CVTSD2SI64rr.s`
Purpose: regression that exegesis does not crash on `CVTSD2SI64rr` with large config search. Important bits: no fine-grained checks beyond presence of a benchmark record. Dependencies/integration: targets a previously failing setup/liveness-tracking path. Risks/study notes: pure crash-prevention test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-IN16rr.s`
Purpose: latency-mode coverage for `IN16rr`, an instruction with historically flaky operand-type handling. Important bits: expects at least one `IN16rr` instruction entry and register initial values; retries are allowed. Dependencies/integration: exercises snippet generation for unusual/partially unsupported operands. Risks/study notes: acknowledged flaky test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-LEA64_32r.s`
Purpose: tests multi-config latency snippet generation for `LEA64_32r` and output-file truncation behavior. Important bits: two expected configs (`0(...)` and `42(...)`), repeated invocations into the same benchmarks file, and `CHECK-COUNTS-COUNT-2` for exactly two benchmark records. Dependencies/integration: validates config enumeration and benchmark-file overwrite semantics. Risks/study notes: strong regression coverage for file I/O plus config search.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-LEA64r.s`
Purpose: simpler LEA latency config test. Important bits: duplicate and loop modes should each yield two distinct addressing-mode configs. Dependencies/integration: validates config exploration for a memory-form opcode. Risks/study notes: useful baseline before reading the more involved `LEA64_32r` variant.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SBB8rr.s`
Purpose: latency smoke test for flag-dependent arithmetic. Important bits: `SBB8rr` must produce a benchmark plus register initialization. Dependencies/integration: standard latency mode through an instruction that depends on flags setup. Risks/study notes: a compact check for flag-register initialization paths.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SETCCr-cond-codes-sweep.s`
Purpose: tests condition-code configuration enumeration for `SETCCr`. Important bits: first run checks some valid immediate, second run with `--max-configs-per-opcode=256` expects all condition codes `0x0` through `0xf`. Dependencies/integration: config-generator sweep behavior for enum-like immediates. Risks/study notes: very direct mapping from operand domain to produced configs.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SQRTSSr.s`
Purpose: regression that MXCSR setup for `SQRTSSr` does not crash loop-mode latency runs. Important bits: benchmark record plus `CHECK-NOT: crashed`. Dependencies/integration: exercises floating-point environment initialization. Risks/study notes: loose output checks because the bug was a crash, not wrong YAML.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SYSENTER.s`
Purpose: confirms `SYSENTER` is rejected as unsupported in latency mode. Important bits: both duplicate and loop runs check the same unsupported-opcode message. Dependencies/integration: opcode filter/blacklist path. Risks/study notes: good example of exegesis refusing privileged/unsafe instructions.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-WRFSBASE.s`
Purpose: similar unsupported-opcode coverage for `WRFSBASE` and `WRFSBASE64`. Important bits: both mnemonics should match a common unsupported message. Dependencies/integration: protects against accidentally trying to benchmark privileged state-manipulation instructions. Risks/study notes: regex permits either 32/64 spelling.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-by-opcode-name.s`
Purpose: standard X86 latency smoke test. Important bits: `ADD32rr`, empty config, and some register initialization in YAML. Dependencies/integration: canonical happy-path latency run for X86. Risks/study notes: one of the simplest exegesis acceptance tests.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-prepare-all-snippets-exhaustively.s`
Purpose: exhaustive all-opcodes latency snippet-preparation smoke test. Important bits: huge `--max-configs-per-opcode`, `-opcode-index=-1`, and no output assertions beyond not crashing. Dependencies/integration: mass traversal of latency snippet-generation logic. Risks/study notes: unstable benchmark counts are explicitly acknowledged.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-prepare-all-snippets.s`
Purpose: cheaper all-opcodes latency snippet-preparation smoke test. Important bits: same flow as the exhaustive version but capped to one config per opcode. Dependencies/integration: broad health check for latency snippet generation. Risks/study notes: fast failure detector, not a semantic correctness test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/loop-register.s`
Purpose: verifies snippet-file annotation can select the loop register. Important bits: `LLVM-EXEGESIS-LOOP-REGISTER R12` plus a simple `addq`, and the test only checks that measurements are produced. Dependencies/integration: exercises snippet parser and loop repetitor customization. Risks/study notes: behavior is mostly indirect because the chosen register is not asserted in disassembly here.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-alignment-page-boundary.s`
Purpose: negative parser test for memory mapping annotations with a non-page-aligned address. Important bits: `LLVM-EXEGESIS-MEM-DEF` plus `LLVM-EXEGESIS-MEM-MAP test1 65540`, expecting a parse error about page-size multiples. Dependencies/integration: snippet comment parser and subprocess-memory setup validation. Risks/study notes: the exact error message includes the normalized comment text.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-livein.s`
Purpose: positive subprocess test combining memory annotations with live-in register handling. Important bits: `MEM-DEF`, `MEM-MAP`, `LIVEIN R14`, then a store through `%rax`; only successful measurements are required. Dependencies/integration: validates coexistence of annotated memory mapping and live-in preservation. Risks/study notes: good regression target for snippet setup ordering.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-snippet-alignment-page-boundary.s`
Purpose: negative parser test for non-page-aligned snippet address annotation. Important bits: `LLVM-EXEGESIS-SNIPPET-ADDRESS 65540` and expected page-size error. Dependencies/integration: same address-validation path as memory mappings, but for code placement. Risks/study notes: message text appears slightly malformed in source; that literal output is part of the test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-unsupported.s`
Purpose: negative test that memory/snippet annotations are only accepted in subprocess mode. Important bits: annotation in a default execution-mode run must trigger a front-end error. Dependencies/integration: validates execution-mode gating before snippet execution. Risks/study notes: parser accepts the annotation syntax, then mode validation rejects it.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations.s`
Purpose: basic positive test for memory definition and mapping annotations. Important bits: a mapped page at `1048576`, then a load from that address, under subprocess mode in both default and loop repetition modes. Dependencies/integration: checks the subprocess executor’s memory-mapping facility. Risks/study notes: minimal end-to-end proof that annotated data can be read safely.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/middle-half.s`
Purpose: smoke test for middle-half repetition modes in latency benchmarks. Important bits: `middle-half-duplicate` and `middle-half-loop` both just need to produce latency measurements; retries are allowed due to occasional negative values. Dependencies/integration: repetitor mode coverage. Risks/study notes: numerical instability is known and documented.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/segment-registers-subprocess.asm`
Purpose: verifies subprocess mode correctly sets FS and GS bases from `DEFREG` annotations. Important bits: memory mappings matching those segment-base values, loads through `%fs:0` and `%gs:0`, conditional failure path via `cmovneq`, and explicit `syscall` exit. Dependencies/integration: exercises subprocess register-state initialization for segment registers plus mapped-memory access. Risks/study notes: strong functional test because failure becomes a nonzero child exit.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/skip-codegen.s`
Purpose: checks when `assembled_snippet` is emitted across benchmark phases. Important bits: `assemble-measured-code` and `prepare-and-assemble-snippet` must include hex, while `prepare-snippet` must leave it empty. Dependencies/integration: front-end phase plumbing and output serialization. Risks/study notes: very useful when refactoring phase boundaries.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/snippet-address-annotations-unsupported.s`
Purpose: negative counterpart to memory-annotation support, but for snippet-address annotation. Important bits: `LLVM-EXEGESIS-SNIPPET-ADDRESS 10000` without subprocess mode must error. Dependencies/integration: same gating path as memory annotations. Risks/study notes: redundant by design, covering both annotation families.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-abnormal-exit-code.s`
Purpose: validates user-facing error reporting when the benchmark subprocess exits with a nonzero code. Important bits: snippet just performs Linux `exit(127)` via `syscall`, and exegesis must report an unknown exit code. Dependencies/integration: subprocess executor and child-status translation. Risks/study notes: pure error-path test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-address-annotation.s`
Purpose: checks requested subprocess snippet address placement works. Important bits: `LLVM-EXEGESIS-SNIPPET-ADDRESS 20000`, runtime RIP capture/round-down, comparison against `0x20000`, and syscall exit on mismatch. Dependencies/integration: subprocess loader honoring fixed code address. Risks/study notes: page-rounding in the snippet shows setup code may precede the measured body.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-preserved-registers.s`
Purpose: verifies exegesis preserves general-purpose registers across subprocess setup/ioctl work. Important bits: many `DEFREG` annotations, repeated `cmpq`/`cmovneq` checks, and syscall exit with failure flag in `%r15`. Dependencies/integration: regression coverage for register-save/restore logic in subprocess mode. Risks/study notes: strong functional test across a large preserved-register set.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-rsp.s`
Purpose: ensures subprocess mode can set `RSP` without crashing by restoring the real stack after setup. Important bits: mapped memory and `DEFREG RSP 100000`, then a store through `%rax`; failure mode checked is absence of segfault diagnostics. Dependencies/integration: special-case stack-pointer handling in subprocess setup. Risks/study notes: sensitive to setup ordering.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-segfault.s`
Purpose: positive error-reporting test for snippet-caused segmentation faults. Important bits: `DEFREG RBX 10` and `movq (%rbx), %rax` should produce an error mentioning address `10`. Dependencies/integration: subprocess signal handling and fault-address reporting. Risks/study notes: tiny but valuable for diagnosing unsafe snippets.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess.s`
Purpose: minimal successful subprocess benchmark on X86. Important bits: three `XMM` registers initialized and one `vhaddps` instruction, expecting normal measurements. Dependencies/integration: baseline subprocess-mode execution path. Risks/study notes: good first file to compare against more specialized subprocess tests.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/lbr/mov-add.s`
Purpose: latency-mode LBR sampling test on X86. Important bits: snippet file `Inputs/mov_add.att`, `--x86-lbr-sample-period=521`, loop repetition, and expectations for two specific instructions plus `num_repetitions: 10000` and an LBR-derived measurement. Dependencies/integration: exercises the LBR-backed latency measurement mode. Risks/study notes: depends on platform support and special lit feature gating.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/lit.local.cfg`
Purpose: lit gate for X86 exegesis tests. Important bits: requires X86 target support and an `x86_64` host triple. Dependencies/integration: central host filter for runtime-sensitive X86 suites. Risks/study notes: many subprocess/perf tests rely on this gate.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/mcpu_not_set_during_cross_compilation.s`
Purpose: negative test that cross-compiling exegesis runs require explicit `-mcpu`. Important bits: target triple is RISC-V while command omits `-mcpu`, expecting an instructive error with `-mcpu=help`. Dependencies/integration: command-line validation for cross-target execution/assembly. Risks/study notes: notable because it lives under X86 tests but targets cross-compilation behavior generically.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/print-assembled-snippet.s`
Purpose: verifies `assembled_snippet` hex across Linux and Windows x86_64 triples. Important bits: snippet `leaq (%rdi,%rsi), %rax`, explicit `DEFREG`s, and different expected bytes on Windows due to extra prologue/epilogue (`push/pop` of callee-saved regs). Dependencies/integration: object-byte extraction plus platform ABI differences. Risks/study notes: this is a strong ABI-sensitive test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD32mi8.s`
Purpose: uops-mode smoke test for a memory/immediate arithmetic opcode. Important bits: both duplicate and loop runs must report `mode: uops` and instruction `ADD32mi8`. Dependencies/integration: standard uops measurement path. Risks/study notes: minimal semantic checking.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD32mr.s`
Purpose: uops smoke test for memory-destination add. Important bits: verifies benchmark YAML names `ADD32mr`. Dependencies/integration: same as above, but for a different operand form. Risks/study notes: useful for memory-form coverage.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD32rm.s`
Purpose: uops smoke test for memory-source add. Important bits: checks `ADD32rm` survives snippet prep and reporting. Dependencies/integration: complementary to `ADD32mr.s`. Risks/study notes: together these files guard operand-order-specific code paths.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD_F32m.s`
Purpose: uops-mode check for FP memory opcodes that require FP control-word setup. Important bits: benchmark YAML must mention `ADD_F32m` and include `FPCW` in register initial values. Dependencies/integration: validates floating-point environment initialization in uops mode. Risks/study notes: targeted at setup state, not instruction count.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-BEXTR32rm.s`
Purpose: uops smoke test for BMI-style extract with memory source. Important bits: only checks that `BEXTR32rm` benchmarks successfully. Dependencies/integration: standard uops path with nontrivial operand encoding. Risks/study notes: simple crash/acceptance coverage.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-BSF16rm.s`
Purpose: uops smoke test for bit-scan with memory source. Important bits: benchmark YAML names `BSF16rm`. Dependencies/integration: ordinary uops coverage for a flag-producing instruction. Risks/study notes: light semantic constraint.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-BTR64mr.s`
Purpose: uops smoke test for bit-test-and-reset memory destination form. Important bits: confirms `BTR64mr` can be benchmarked. Dependencies/integration: memory-write opcode coverage in uops mode. Risks/study notes: another acceptance test more than a correctness proof.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-CMOV16rm-noreg-serialization.s`
Purpose: regression for serializing `RegNo 0` as `%noreg` in benchmark YAML. Important bits: `CMOV16rm` instruction string must explicitly contain `%noreg` placeholders instead of empty operands. Dependencies/integration: YAML serializer correctness for absent registers. Risks/study notes: narrow but high-signal serialization test.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-FLDENVm.s`
Purpose: uops smoke test for `FLDENVm` in a multi-opcode request. Important bits: command asks for `FLDENVm,FLDL2E` but check constrains only `FLDENVm`. Dependencies/integration: confirms exegesis handles this x87-related opcode without crashing. Risks/study notes: partial checking leaves room for ancillary benchmark output changes.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-HLT.s`
Purpose: regression that loop-mode uops benchmarking of terminators like `HLT` does not crash. Important bits: `--dump-object-to-disk=0`, loop mode, large loop body size, and only a benchmark record is checked. Dependencies/integration: loop repetitor fallback/robustness path. Risks/study notes: specifically documents that terminators are special.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-LEA64r.s`
Purpose: uops config-generation test for `LEA64r`. Important bits: two expected addressing-mode configs with different base/index register patterns and displacements. Dependencies/integration: mirrors the latency LEA tests but in uops mode. Risks/study notes: good side-by-side check for shared config enumerators across modes.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-POPCNT32rr.s`
Purpose: uops smoke test for `POPCNT32rr`. Important bits: benchmark YAML should at least contain the instruction entry; the check is intentionally lax. Dependencies/integration: protects against crashes or unsupported classification regressions. Risks/study notes: the source’s `CHECK` line is truncated-looking, so this test is likely fragile to formatting.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-STD.s`
Purpose: uops smoke test for `STD`. Important bits: duplicate and loop runs only need to emit a `STD` benchmark in `mode: uops`. Dependencies/integration: checks handling of a flags-affecting instruction. Risks/study notes: acceptance test only.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-VFMADDSS4rm.s`
Purpose: uops test for an FP memory opcode that requires MXCSR setup. Important bits: YAML must include `VFMADDSS4rm` and `MXCSR` in register initial values. Dependencies/integration: validates SIMD floating-point environment initialization in uops mode. Risks/study notes: parallel to `uops-ADD_F32m.s` but for MXCSR instead of FPCW.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-XCHG64rr.s`
Purpose: uops smoke test for register exchange. Important bits: checks only that `XCHG64rr` can be benchmarked in duplicate and loop modes. Dependencies/integration: ordinary uops benchmark path. Risks/study notes: minimal but useful for tied-def/use opcodes.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-by-opcode-name.s`
Purpose: canonical X86 uops-by-opcode-name smoke test. Important bits: `ADD32rr` must appear in the benchmark YAML. Dependencies/integration: simplest positive uops acceptance test. Risks/study notes: comparable to the X86 latency smoke file.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-misspelled-div.s`
Purpose: negative parser test for invalid assembly mnemonic in snippet-file mode. Important bits: bogus line `div8r cl`, expected assembler error and top-level “cannot parse asm file”. Dependencies/integration: snippet parser + asm parser error propagation. Risks/study notes: catches poor diagnostics around user-authored snippet files.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-prepare-all-snippets-exhaustively.s`
Purpose: exhaustive all-opcodes uops snippet-preparation smoke test. Important bits: `-opcode-index=-1`, very large `--max-configs-per-opcode`, no content assertions. Dependencies/integration: broad crash-detection over the uops snippet generator. Risks/study notes: Linux-only by comment due to runtime cost.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-prepare-all-snippets.s`
Purpose: cheaper all-opcodes uops preparation smoke test. Important bits: same traversal but one config per opcode. Dependencies/integration: fast wide-coverage health check for uops mode. Risks/study notes: output intentionally unconstrained.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/validation-counters.asm`
Purpose: tests exegesis validation-counter plumbing across modes and execution backends. Important bits: `--validation-counter=instructions-retired` must cause the counter to be printed in latency/inprocess, latency/subprocess, and uops/subprocess runs. Dependencies/integration: validates perf-counter collection beyond the primary measurement. Risks/study notes: high-level output only; no exact values asserted.

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/lit.local.cfg`
Purpose: top-level lit feature discovery for exegesis tests. Important bits: helper functions `can_execute_generated_snippets` and `can_use_perf_counters`, runtime probing via `subprocess.call` to `llvm-exegesis`, and dynamic feature registration such as `exegesis-can-measure-latency`, `...-uops`, and `...-latency-lbr`. Dependencies/integration: this file controls most `REQUIRES` gates throughout the exegesis tree. Risks/study notes: test availability depends on host triple, “native” feature, tool presence, libpfm/perf permissions, and successful runtime probing.
