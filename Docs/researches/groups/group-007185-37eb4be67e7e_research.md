## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/shared-strtab-shstrtab.s`
- Purpose: ELF regression test proving `llvm-objcopy` preserves a single shared string table used for both section names and symbol names, instead of materializing a separate `.shstrtab`. It assembles one `.foo` section and one absolute symbol `foo = 0x4321`, then exercises copy, section/symbol rename, section/symbol removal, section/symbol addition, and `--strip-all`.
- Dependencies/integration/risk/study notes: Depends on `llvm-mc`, `llvm-objcopy`, `llvm-readobj`, and `FileCheck`; the `--implicit-check-not=.shstrtab` assertions are the key ABI-level invariant. Good study point for objcopy pass ordering and shared-name-table mutation bugs, especially when names are inserted or deleted.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/zdebug.yaml`
- Purpose: YAML-authored ELF fixture verifying `.zdebug_*` is treated as an opaque non-debug section, so `--decompress-debug-sections` must not rewrite `.zdebug_str`. The file contains `.text` plus a synthetic `.zdebug_str` payload with zlib-like bytes.
- Dependencies/integration/risk/study notes: Uses `yaml2obj`, `llvm-objcopy`, and `llvm-readelf`; gated by `# REQUIRES: zlib`. The risk area is legacy-name heuristics: the test documents that current behavior is name-insensitive unless the section is recognized as actual compressed debug metadata.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/Inputs/ungzip.py`
- Purpose: Tiny helper that gunzips a file to stdout, used by tests that need decompressed byte streams without depending on shell-specific tooling. Core logic is `gzip.open(sys.argv[1], "rb")` plus writing to `sys.stdout` or `sys.stdout.buffer`.
- Dependencies/integration/risk/study notes: Depends only on Python stdlib (`gzip`, `sys`, and on Windows `os`, `msvcrt`). Main portability risk is binary stdout handling on Windows; the explicit `msvcrt.setmode(..., os.O_BINARY)` is the important test-infrastructure detail.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/code-signature-check.py`
- Purpose: Standalone Mach-O code-signature validator used by tests around `LC_CODE_SIGNATURE` preservation. It parses superblob/code-directory structures, prints them, extracts the identifier string, then recomputes per-page SHA-256 hashes over the signed code range and exits nonzero on mismatch.
- Dependencies/integration/risk/study notes: Important symbols are `CodeDirectoryVersion`, `CodeDirectory.make`, versioned `NamedTuple` layouts, `CodeDirectorySuperBlob.make`, and `unpack_null_terminated_string`; all parsing is big-endian via `struct.unpack_from(">...")`. Risk is narrow format coverage: hash algorithm is hardcoded to SHA-256, magic values are not validated beyond dispatching on version, and malformed offsets/counts are trusted, but that is acceptable for controlled test fixtures.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/i386.yaml`
- Purpose: Minimal 32-bit Mach-O object fixture with `__text`, `__eh_frame`, one `_main` symbol, and classic `LC_VERSION_MIN_MACOSX`/`LC_SYMTAB`/`LC_DYSYMTAB` load commands. It gives objcopy tests a deterministic x86 object without needing assembly.
- Dependencies/integration/risk/study notes: Depends on `yaml2obj` Mach-O schema fields such as `FileHeader`, `LoadCommands`, `LinkEditData.NameList`, and `StringTable`. Good study target for how symbol/string-table offsets (`symoff`, `stroff`, `n_strx`) map into a compact relocatable object.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/macho.32.s`
- Purpose: Real 32-bit Mach-O assembly fixture containing `_main`, helper `__Z1fi`, data symbol `_x`, and CFI directives. It exercises text/data section layout, relocations via PIC-style `calll L0$pb` and `_x-L0$pb(%eax)`, and unwind metadata emission.
- Dependencies/integration/risk/study notes: Important symbols are `__Z1fi`, `_main`, `_x`, local label `L0$pb`, and `.subsections_via_symbols`. The study value is that it produces a richer object than YAML, including relocation and CFI side effects that objcopy must preserve.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/macho.64.s`
- Purpose: 64-bit analogue of `macho.32.s`, with `_main`, `__Z1fi`, and `_x` in `__DATA,__data`. It uses RIP-relative addressing (`_x(%rip)`) and normal 64-bit prologue/epilogue patterns.
- Dependencies/integration/risk/study notes: Key symbols are unchanged, but the ABI surface differs: 64-bit registers, 16-byte stack frame style, and Mach-O 64 unwind/CFI emission. Useful for comparing how objcopy handles x86_64 Mach-O versus i386 fixtures.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/macho_sections.s`
- Purpose: Very small assembly fixture that creates `__TEXT,__text` and `__DATA,__storage` with `.space`-allocated contents only. It is suited for section-oriented tests where symbols are unnecessary.
- Dependencies/integration/risk/study notes: The only relevant configuration is section naming and fixed sizes `64` and `128`. Low semantic complexity makes it a clean baseline for tests that mutate section tables.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_iphoneos_version_lc.yaml`
- Purpose: Minimal Mach-O containing only an `LC_VERSION_MIN_IPHONEOS` load command. It isolates version-load-command handling from all other Mach-O features.
- Dependencies/integration/risk/study notes: Uses a single-command `LoadCommands` array with `version: 327680`. Study note: this family of fixtures is about load-command recognition and preservation, not executable semantics.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_macos_version_lc.yaml`
- Purpose: Same pattern as above, but for `LC_VERSION_MIN_MACOSX`. It provides a minimal macOS version-load-command fixture.
- Dependencies/integration/risk/study notes: The interesting field is the command kind, not the common header values. Together with sibling files, it forms coverage across platform-specific legacy version commands.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_tvos_version_lc.yaml`
- Purpose: Minimal Mach-O fixture for `LC_VERSION_MIN_TVOS`.
- Dependencies/integration/risk/study notes: Same schema and risk profile as the iPhone/macOS/watchOS variants. Its integration role is breadth of platform load-command coverage with almost no unrelated noise.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_watchos_version_lc.yaml`
- Purpose: Minimal Mach-O fixture for `LC_VERSION_MIN_WATCHOS`.
- Dependencies/integration/risk/study notes: Like the other `min_*_version_lc.yaml` files, it checks that objcopy or readers do not special-case only one legacy platform command. Study it as a “single feature per file” pattern.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all-with-codesignature.yaml`
- Purpose: Full Mach-O executable fixture used to test `--strip-all` behavior when a binary carries `LC_CODE_SIGNATURE` and related link-edit state. It includes multiple `LC_SEGMENT_64` segments, dyld info, symbol tables, export trie, indirect symbols, and code-signature-related load commands.
- Dependencies/integration/risk/study notes: Important configuration includes `LC_DYLIB_CODE_SIGN_DRS`, `LC_CODE_SIGNATURE`, `dataoff/datasize` values, and a populated `LinkEditData` block. The main risk area is synchronized rewriting of `__LINKEDIT`-backed metadata when symbols are stripped; this file is intentionally dense to catch offset recalculation bugs.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all-with-dwarf.yaml`
- Purpose: Mach-O object fixture for strip behavior in the presence of DWARF and Apple accelerator sections. It packs `__debug_*`, `__apple_*`, relocations inside debug sections, plus regular text/data/unwind content.
- Dependencies/integration/risk/study notes: Important visible schemas are `DWARF.debug_str`, `debug_abbrev`, `debug_info`, `debug_line`, section relocation lists, and symbol/string tables. This is a high-value study file for understanding how strip operations should remove symbol/debug records without corrupting section layout or relocation-bearing debug sections.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all.yaml`
- Purpose: General Mach-O strip fixture with mixed local/debug/external symbols, `__TEXT`/`__DATA`/`__LINKEDIT`, export trie, and function starts. It is designed to stress symbol-table and string-table pruning more than DWARF handling.
- Dependencies/integration/risk/study notes: Watch the `NameList` mix of stab-like/debug entries, `__common` section semantics, and exported `_mh_execute_header`, `_foo`, `_main`. Risk surface is misclassification of symbol kinds during stripping or failure to preserve non-symbol link-edit tables.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-chained-fixups.yaml`
- Purpose: Mach-O executable fixture with modern `LC_DYLD_CHAINED_FIXUPS` and `LC_DYLD_EXPORTS_TRIE`, used to validate stripping or copying when chained fixups exist instead of classic rebasing/binding tables. The payload is compact: small text, unwind info, linkedit, and two symbols.
- Dependencies/integration/risk/study notes: The key commands are `LC_DYLD_CHAINED_FIXUPS`, `LC_DYLD_EXPORTS_TRIE`, `LC_SYMTAB`, and `LC_DYSYMTAB`. Integration risk is that tools written for older dyld metadata can damage or ignore chained-fixup layout.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-stabs.yaml`
- Purpose: Mach-O executable fixture specifically including STABS/debug-style symbol entries in the symbol table. It targets strip behavior around legacy debug symbols without involving DWARF sections.
- Dependencies/integration/risk/study notes: The dense `NameList` includes `n_type` values such as `0x64`, `0x66`, `0x24`, alongside normal externals. Study note: this file separates “symbol table cleanup” bugs from “debug section rewrite” bugs.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/various-symbols.s`
- Purpose: Small source fixture creating one local BSS symbol `_i` and one external function `_f` that references it. It models local-vs-external symbol handling in Mach-O with minimal code.
- Dependencies/integration/risk/study notes: Key directives are `.globl _f`, `_i(%rip)`, and `.zerofill __DATA,__bss,_i,4,2`. Useful for tests that need predictable symbol-class differences without extra metadata.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/x86_64.yaml`
- Purpose: Minimal 64-bit Mach-O object YAML counterpart to `i386.yaml`, with `__text`, `__eh_frame`, one `_main` symbol, and classic version/symbol load commands. It supplies a deterministic x86_64 object for objcopy tests.
- Dependencies/integration/risk/study notes: Fields worth noticing are `LC_SEGMENT_64`, `symoff`, `stroff`, and the one-entry `NameList`. Study it when a test needs Mach-O 64 structure without assembly-generated relocations.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/arm64-relocs.s`
- Purpose: Copy-roundtrip test proving Mach-O ARM64 relocations, specifically `ARM64_RELOC_ADDEND` and `ARM64_RELOC_BRANCH26`, survive `llvm-objcopy` unchanged. The source is just `_foo` calling `_bar + 123`.
- Dependencies/integration/risk/study notes: Depends on `aarch64-registered-target`, `llvm-mc`, `llvm-objcopy`, and `cmp`. The entire ABI point is in the encoded relocation pair behind `bl _bar + 123`; this is a narrow but critical relocation-preservation case.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/bitcode-strip-object.s`
- Purpose: Test for `llvm-bitcode-strip -r` on Mach-O objects, verifying removal of all `__LLVM` sections while preserving normal code. It creates several `__LLVM` subsection names (`__bundle`, `__bitcode`, `__cmdline`, `__swift_cmdline`, `__asm`) plus `_main`.
- Dependencies/integration/risk/study notes: The check is on section listing via `llvm-readobj --macho-segment --sections`. Risk is over- or under-matching section names under `__LLVM`, so the multiple subsection variants are important coverage.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/indirect-symbol-table-copy.s`
- Purpose: Regression test that `llvm-objcopy` copies Mach-O indirect symbol tables correctly. It builds `__nl_symbol_ptr` and `__la_symbol_ptr` sections, marks indirection with `.indirect_symbol`, then checks both symbol records and indirect symbol entries.
- Dependencies/integration/risk/study notes: Important symbols are `bar`, `baz`, `foo`; important directives are `.non_lazy_symbol_pointer`, `.lazy_symbol_pointer`, and `.indirect_symbol`. Study the checked `0x80000000` sentinel and symbol index mapping, since indirect-table corruption is easy when symbol order changes.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/lc-linker-optimization-hint.s`
- Purpose: Test that `llvm-objcopy` preserves `LC_LINKER_OPTIMIZATION_HINT` in ARM64 Mach-O objects. It emits an `adrp`/`add` pair and annotates them with `.loh AdrpAdd`.
- Dependencies/integration/risk/study notes: Uses `llvm-objdump --macho --link-opt-hints` before and after objcopy and diffs the output. The core integration detail is that `.loh` metadata is extra load-command content, not ordinary text relocation data.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/load-commands.yaml`
- Purpose: Minimal Mach-O YAML fixture containing only `LC_LINKER_OPTION`, then a byte-for-byte copy test. It isolates generic load-command copy behavior for a command with payload bytes.
- Dependencies/integration/risk/study notes: Important configuration is `count: 1` and `PayloadBytes`. Useful to study how yaml2obj expresses opaque Mach-O command payloads and how objcopy should treat them losslessly.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/mh-preload-unsupported.yaml`
- Purpose: Negative test asserting `llvm-objcopy` rejects `MH_PRELOAD` Mach-O files. The fixture is intentionally minimal: header only, `filetype: 0x5`.
- Dependencies/integration/risk/study notes: The expected failure text is the real contract: “`MH_PRELOAD files are not supported`”. Good study note for explicit unsupported-format handling rather than accidental acceptance.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/redefine-symbol.s`
- Purpose: Symbol-renaming test for Mach-O `llvm-objcopy`, covering direct `--redefine-sym`, file-driven `--redefine-syms`, nonexistent-symbol no-op behavior, and interaction with `--strip-symbol`. It defines `_func` in `__text` and `_foo` in `__TEXT,__const`.
- Dependencies/integration/risk/study notes: Important behavioral detail is ordering: the test documents that redefine runs before strip, and also records a known limitation where stripping the renamed destination `_ba` does not yet work. This file is useful for studying pass ordering and current FIXME boundaries.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/weaken-all.s`
- Purpose: Tests `llvm-objcopy --weaken` by checking that all external definitions become `WeakDef`, while locals remain unchanged and pre-existing weak definitions stay weak. It spans text and const sections with local, global, weak, and weak-global symbols.
- Dependencies/integration/risk/study notes: Key directives are `.globl`, `.weak_definition`, and the sorted-symbol readback. The risk area is symbol-class filtering: tools must weaken externals only, not local section symbols.

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/weaken.s`
- Purpose: Targeted weakening tests for single symbols and weaken-list files, plus interaction with `--redefine-sym`. It verifies `_func` and `_foo` can be selectively marked weak and that weakening applies to the post-rename identity.
- Dependencies/integration/risk/study notes: Important command coverage is `-W`, `--weaken-symbols`, and `--redefine-sym`. Study note: like `redefine-symbol.s`, this is mostly about option ordering and symbol-identity transforms.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/AMDGPU/elf-disassemble-symbolize-operands.yaml`
- Purpose: Dual YAML ELF fixtures for AMDGPU disassembly with `--symbolize-operands`, one relocatable (`ET_REL`, zero section addresses) and one shared (`ET_DYN`, nonzero section addresses). The check ensures objdump invents branch labels `L0/L1/L2` consistently and anchors them correctly even when there are no local symbols left.
- Dependencies/integration/risk/study notes: Important visible state is the lone global symbol `break_cond_is_arg`, `.text` contents, and section addresses differing between variants. This is a good study file for symbolization heuristics that derive labels from control flow rather than symbol tables.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/AMDGPU/lit.local.cfg`
- Purpose: Local lit configuration that disables the AMDGPU test directory unless `AMDGPU` is present in `config.root.targets`.
- Dependencies/integration/risk/study notes: It integrates with LLVM’s lit infrastructure only. The file is trivial but important for keeping target-specific tests from failing in unsupported builds.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/BPF/Inputs/test.c`
- Purpose: Small BPF-oriented C source with functions `foo`, `bar`, `buz`, `quux`, and section attributes on `buz`/`quux`. It is an input generator for tests that care about per-function sections or symbolized disassembly.
- Dependencies/integration/risk/study notes: The meaningful symbols are `consume`, default text functions, and explicit sections `"a"` and `"b"`. It is intentionally simple so compiled output differences are attributable to section placement and call sites.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/BPF/core-relo-formatting.s`
- Purpose: Handwritten BPF assembly plus embedded DWARF/BTF/BTF.ext metadata validating `llvm-objdump` formatting of CO-RE relocation annotations under `-d`, `-dr`, `--no-addresses`, and `--adjust-vma`. It models `__builtin_preserve_type_info`, field-offset, and enum-value CO-RE records.
- Dependencies/integration/risk/study notes: Critical integration points are `.BTF`, `.BTF.ext`, line/field relocation entries, and the expected interleaving of relocation comments with instructions. This is high-value study material for how objdump fuses executable instructions with semantic metadata from `BTF.ext`.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/BPF/disassemble-symbolize-operands.s`
- Purpose: Tests that BPF disassembly defaults to operand symbolization, and that `--no-symbolize-operands` suppresses synthetic labels. The tiny program uses forward/backward branches so objdump can label `main`, `L0`, and `L1`.
- Dependencies/integration/risk/study notes: Important behavior is option-defaulting rather than instruction semantics. This file cleanly separates label synthesis from raw immediate formatting.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/eh_frame-coff.yaml`
- Purpose: Large COFF/PE executable fixture carrying an `.eh_fram` section and related runtime data, used by objdump/readobj tests that need GNU-style exception frame content inside PE/COFF. The file is mostly raw section data rather than symbolic structure.
- Dependencies/integration/risk/study notes: Important configuration is the populated `OptionalHeader` data directories, plus sections `.eh_fram`, `.gcc_exc`, `.tls`, and `.reloc`. Risk/study note: because most content is opaque bytes, this is better treated as a realistic binary corpus than a hand-maintained semantic fixture.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/file-aux-record.yaml`
- Purpose: Minimal COFF object with a `.file` symbol carrying a long filename auxiliary record, plus an `@comp.id` static symbol. It supports tests around symbol-table printing of file aux records.
- Dependencies/integration/risk/study notes: Key fields are `StorageClass: IMAGE_SYM_CLASS_FILE` and `File: eighteen-chars.obj`, which forces long-name handling. Good study example for COFF aux-symbol schema rather than executable content.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/long-section-name.yaml`
- Purpose: Minimal COFF object with a section and symbol both named `LongSectionName`, used to validate long section-name handling. It avoids all other complexity.
- Dependencies/integration/risk/study notes: Important pieces are the long `Name` and matching static symbol entry. This is a narrow formatting/parsing fixture, not an ABI-behavior fixture.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/win64-unwind.exe.coff-x86_64.asm`
- Purpose: Handwritten x86_64 COFF assembly exercising Windows SEH unwind directives, including frame setup, register/XMM saves, chained/split epilogues, small functions, and large stack allocations. It is a source generator for unwind-info decoding tests.
- Dependencies/integration/risk/study notes: Important directives are `.seh_proc`, `.seh_pushframe`, `.seh_stackalloc`, `.seh_savereg`, `.seh_savexmm`, `.seh_setframe`, `.seh_handler`, `.seh_splitchained`, and `.seh_endproc`. Study this to understand how assembler directives map to `.pdata`/`.xdata` unwind encoding.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/arm64ec.yaml`
- Purpose: Dual COFF fixtures verifying recognition and disassembly of mixed ARM64EC/ARM64X binaries using CHPE metadata code maps. The first document varies `Machine` between AMD64 and ARM64; the second is a negative test for an invalid code-map RVA.
- Dependencies/integration/risk/study notes: Key structures are `LoadConfig` with `CHPEMetadataPointer`, the `.data` code-map table entries, and disassembly expectations showing ARM64 and x64 bytes in different ranges. This is a strong study file for hybrid-ISA metadata routing and error reporting when CHPE RVAs are wrong.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/private-headers.yaml`
- Purpose: COFF/PE header-printing tests for both PE32+ ARM64 and PE32 i386 objects. It validates `llvm-objdump -p` formatting of file characteristics, DLL characteristics, optional header fields, and data-directory entries.
- Dependencies/integration/risk/study notes: The visible schema is almost entirely `OptionalHeader` plus section table metadata; the second document intentionally sets many characteristic bits to cover textual decoding. Study note: this is formatting coverage, but it indirectly documents LLVM’s mapping from bitfields to human-readable header names.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/win64-unwindv2.yaml`
- Purpose: COFF executable fixture for `--unwind-info`, specifically covering Windows x64 unwind info version 2 epilog opcodes plus a version 1 entry with exception/terminate handler flags. It wires `.pdata` to `.xdata` manually and supplies function symbols.
- Dependencies/integration/risk/study notes: Important fields are `.xdata` bytes, `.pdata` runtime function entries, and symbol names like `_ZN4RAIID2Ev`, `entry`, `_Unwind_Resume`, `__gxx_personality_seh0`. High-value study case for how raw unwind tables are interpreted and printed, especially newer v2 epilog encodings.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/DXContainer/input-output-signatures.yaml`
- Purpose: DXContainer fixture validating objdump printing of input/output/patch-constant signatures and dynamic table-width formatting. It uses deliberately large indexes, registers, long names, and verbose system-value enums to force column widening.
- Dependencies/integration/risk/study notes: Important parts are `ISG1`, `OSG1`, and `PSG1` signature `Parameters`. This is a formatting-heavy test, but it also documents the semantic mapping from masks/system values/min precision to printed signature tables.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/DXContainer/part-headers.yaml`
- Purpose: DXContainer fixture checking section-like header and content dumping for arbitrary parts plus a final `DXIL` program part. It verifies that `llvm-objdump -h` and `-s` map container parts into indexed sections with correct offsets/sizes.
- Dependencies/integration/risk/study notes: Important configuration is `Header.PartOffsets`, per-part `Name`/`Size`, and the structured `DXIL` program block. Study note: this file shows objdump’s section abstraction over a non-ELF/COFF/Mach-O container format.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/disassemble-align.s`
- Purpose: Alignment/formatting test for AArch64 disassembly output with `--no-print-imm-hex`. It checks tab alignment and `.word` fallback formatting by piping tabs to `|`.
- Dependencies/integration/risk/study notes: The instruction mix is `add`, `nop`, and raw `.word 0xffff`. This is a pure presentation regression test; the notable risk is spacing drift rather than decoding errors.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/disassemble-print-comments.s`
- Purpose: Tests that AArch64 disassembly prints synthesized immediate comments like `// =8192` and `// =0xff00`, and that those comments coexist with `--debug-vars` overlays. The source also embeds minimal DWARF needed to name a variable `bar` in register `W1`.
- Dependencies/integration/risk/study notes: Key pieces are SVE instructions, `.debug_abbrev`, `.debug_info`, and the debug-expression location `DW_OP_reg1`. This file is a compact example of LLVM combining disassembler commentary with debug-variable lane rendering.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/lit.local.cfg`
- Purpose: lit gate for the AArch64-specific ELF objdump tests.
- Dependencies/integration/risk/study notes: It simply marks the directory unsupported if `AArch64` is absent from configured targets. No ABI content, but essential harness plumbing.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/mattr.s`
- Purpose: Tests disassembler feature defaulting on AArch64: with no `--mattr/--mcpu`, objdump should decode all known instructions; if either is specified, unsupported instructions should fall back to `<unknown>` or generic sysreg names. The instructions target feature-gated HBC, MTE, and RNDR decoding.
- Dependencies/integration/risk/study notes: Important symbols are only `_start`; important options are `--mattr=+all`, `--mattr=+v8a`, and `--mcpu=generic`. Study note: this file documents a non-obvious policy choice in disassembly feature selection.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/pcrel-address.yaml`
- Purpose: ELF executable fixture checking how objdump prints AArch64 PC-relative `adr` and `adrp` targets against both symbol and plain address contexts. The `.text` bytes are hand-authored; `_start` is the only symbol.
- Dependencies/integration/risk/study notes: The key relationship is `.text` at `0x200100` versus `.data` at `0x220000`, producing absolute and intra-function target renderings. This is a compact study case for PC-relative pretty-print rules.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/symbolize-operands-executable.yaml`
- Purpose: Executable ELF fixture verifying operand symbolization in AArch64 disassembly with actual section addresses and optional `--adjust-vma`. It expects synthesized loop labels plus use of the global data symbol `symbol`.
- Dependencies/integration/risk/study notes: Important visible state is `_start` at `0x4000`, `symbol` at `0x500c`, and branch/ADR/ADRP instruction bytes. Study note: this complements the relocatable test by showing how symbolization behaves once addresses are fixed.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/symbolize-operands-relocatable.s`
- Purpose: Relocatable AArch64 test exercising branch-label synthesis together with explicit relocation printing for `bl`, `adr`, `adrp/add`, and `ldr` forms. It distinguishes global `fn2` from local `.Lfn2` and private `.Lfn3`.
- Dependencies/integration/risk/study notes: Important symbols are `fn1`, `fn2`, `.Lfn2`, `.Lfn3`; important relocations include `R_AARCH64_CALL26`, `ADR_PREL_LO21`, `LD_PREL_LO19`, `ADR_PREL_PG_HI21`, and `ADD_ABS_LO12_NC`. This is one of the best study files in the set for objdump’s coexistence of symbolic operands and raw relocation annotations.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-cov5.s`
- Purpose: Tests AMDHSA kernel-descriptor disassembly across code object versions 4, 5, and 6, specifically the presence of `.amdhsa_uses_dynamic_stack` only on COV5+. It also checks that an explicit objdump COV override is ignored when the object itself carries a newer version.
- Dependencies/integration/risk/study notes: Important directives are `.amdhsa_code_object_version`, `.amdhsa_kernel`, `.amdhsa_next_free_vgpr`, and `.amdhsa_next_free_sgpr`. Study note: this is about version-sensitive pretty-print semantics rather than raw bytes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-failure.s`
- Purpose: Negative AMDGPU KD test that constructs a malformed 64-byte kernel descriptor by hand, then round-trips objdump output back through the assembler. One reserved-byte field is intentionally nonzero.
- Dependencies/integration/risk/study notes: Important symbols are `my_kernel.kd` with `.type @object` and `.size 64`; the file documents descriptor field layout in comments. This is a strong study reference for raw descriptor layout and reserved-byte validation behavior.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx10.s`
- Purpose: Multi-part roundtrip disassembly tests for gfx10 AMDHSA kernel descriptors, varying wavefront size and shared VGPR count. Each subfile assembles a descriptor, disassembles it as directives, reassembles, and compares objects.
- Dependencies/integration/risk/study notes: Important fields include `.amdhsa_shared_vgpr_count`, `.amdhsa_wavefront_size32`, `.amdhsa_forward_progress`, and SGPR/VGPR counts. Study note: the expected text effectively documents the normalized disassembler view of defaulted descriptor bits.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx11.s`
- Purpose: Same roundtrip pattern for gfx11, but with gfx11-specific fields such as `.amdhsa_inst_pref_size` and printed comment-only bits like `TRAP_ON_START`, `TRAP_ON_END`, and `IMAGE_OP`. It covers wave32/wave64 and explicit preference-size variations.
- Dependencies/integration/risk/study notes: Compared with gfx10, field set changes materially; `enable_private_segment` is also visible. Useful for studying architecture-specific descriptor schema drift across GPU generations.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx12.s`
- Purpose: gfx12 kernel-descriptor disassembly/roundtrip tests, focusing on new fields such as `.amdhsa_round_robin_scheduling` and different interpretation of `.amdhsa_inst_pref_size`. It covers both wave32 and wave64 configurations.
- Dependencies/integration/risk/study notes: Important printed comment bits now include `GLG_EN` and `IMAGE_OP`. Study note: this file is best read comparatively against gfx11/gfx1250 to see descriptor evolution.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx1250.s`
- Purpose: gfx1250 kernel-descriptor tests extending the gfx12 family with fields like `.amdhsa_named_barrier_count` and commentary bits `ENABLE_DYNAMIC_VGPR`, `TCP_SPLIT`, `ENABLE_DIDT_THROTTLE`, `FLAT_SCRATCH_IS_NV`. It includes one defaultish case and one nontrivial field-populated case.
- Dependencies/integration/risk/study notes: Important semantic additions are named barriers and the default `reserve_xnack_mask 1` expectation. Good study target for newest visible descriptor-generation changes.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx90a.s`
- Purpose: gfx90a descriptor roundtrip tests centered on `.amdhsa_accum_offset` and, in one variant, kernarg preload fields. It varies SGPR/VGPR counts and kernarg size while checking normalized disassembly.
- Dependencies/integration/risk/study notes: Important directives include `.amdhsa_accum_offset`, `.amdhsa_kernarg_size`, `.amdhsa_user_sgpr_kernarg_preload_length`, and `.amdhsa_user_sgpr_kernarg_preload_offset`. Study note: these cases show when extra descriptor fields become visible only if prerequisite sizes/offsets are set.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx950.s`
- Purpose: gfx950 descriptor disassembly test for a newer architecture with a slightly different field set, notably `enable_private_segment` instead of some earlier gfx9-only fields. It is not full roundtrip-checked yet (`FIxMe: cmp ...`).
- Dependencies/integration/risk/study notes: Important directives are `.amdhsa_group_segment_fixed_size 163840`, `.amdhsa_accum_offset 4`, and SGPR/VGPR defaults. Residual risk is explicitly documented: reassembly parity is not yet asserted.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-sgpr.s`
- Purpose: Tests how disassembly computes normalized `.amdhsa_next_free_sgpr` from raw SGPR-count-affecting directives and reserve bits. Three variants isolate only `next_free_sgpr`, only reserve directives, and both combined.
- Dependencies/integration/risk/study notes: Important directives are `.amdhsa_reserve_flat_scratch`, `.amdhsa_reserve_xnack_mask`, `.amdhsa_reserve_vcc`, and `.amdhsa_next_free_sgpr`. This is a precise study file for granulation/rounding semantics rather than raw encoding.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-vgpr.s`
- Purpose: Companion to `kd-sgpr.s`, validating normalized `.amdhsa_next_free_vgpr` derived from hardware granulation rules. Three variants probe thresholds around 14/23/32 requested VGPR counts.
- Dependencies/integration/risk/study notes: The key observation is that printed `next_free_vgpr` is rounded up (for example 23 becomes 24). Useful when reasoning about descriptor pretty-printing versus programmer-supplied directive values.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-gfx10.s`
- Purpose: Tests disassembly of an all-zero-ish gfx10 kernel descriptor authored via directives, while noting that the assembler still sets `FWD_PROGRESS` in bytes, so raw bytes are not entirely zero. It checks both section bytes and normalized directive disassembly.
- Dependencies/integration/risk/study notes: Important risk is documented inline: source-level zero directives do not produce the same bytes as fully raw-zeroed data on gfx10. This file is a good warning that assembler defaults can leak into supposedly “zeroed” descriptors.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-gfx9.s`
- Purpose: gfx9 counterpart where an all-zero descriptor authored via directives truly round-trips to a 64-byte zero block. It assembles, disassembles back to directives, reassembles, and diffs successfully.
- Dependencies/integration/risk/study notes: Important difference from gfx10 is the absence of forced nonzero forward-progress bits. Study it together with the raw-zero fixture to see where directive-based and byte-based encodings coincide.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-raw.s`
- Purpose: Raw-byte AMDGPU kernel descriptor consisting of literal zeroed fields, used as a baseline for disassembler output and for comparison with directive-authored zeroed descriptors. It disassembles `my_kernel.kd` and reassembles only the printed directives.
- Dependencies/integration/risk/study notes: Important symbols are `.type my_kernel.kd, @object` and `.size 64`; comments document the descriptor’s field ordering. Integration role is as the “ground truth” zero-byte corpus, independent of assembler policy defaults.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/lit.local.cfg`
- Purpose: lit gate for ELF AMDGPU objdump tests.
- Dependencies/integration/risk/study notes: Like the other `lit.local.cfg` files, it only checks target availability. No binary-format semantics, but necessary test harness scoping.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/Inputs/debug.c`
- Purpose: Simple C source with `foo` and `bar`, used to generate ARM debug-info/disassembly fixtures. The code is intentionally tiny so variable-location tracking is easy to inspect.
- Dependencies/integration/risk/study notes: Important symbols are the local variables `x` and `y` in `foo`. This source matters mostly as provenance for the larger handwritten DWARF assembly test.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/Inputs/wide-char.c`
- Purpose: Tiny C source using a Unicode identifier `喵` in a pointer parameter, likely to generate debug/symbol data testing wide-character handling in ARM-related tooling.
- Dependencies/integration/risk/study notes: The main risk area is encoding/path/name preservation rather than code generation. It is a concise fixture for identifier-printing edge cases.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/branch-symbols.s`
- Purpose: ARM/Thumb disassembly test for branch-target symbolization and relocation printing, covering direct branches, calls with immediate offsets, calls with relocations, low-overhead branch instructions, and CBZ/CBNZ. It exercises both `.arm` and `.thumb` modes in one file.
- Dependencies/integration/risk/study notes: Important symbols are `foo`, `bar`, `baz`; important relocations are `R_ARM_CALL`, `R_ARM_JUMP24`, and `R_ARM_THM_CALL`. Study note: the file explicitly documents a current limitation where relocated calls display self-referential branch targets because relocations are not folded into printed branch destinations.

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf4-sections.s`
- Purpose: Full ARM assembly+DWARF4 fixture validating `llvm-objdump --debug-vars` when functions live in separate sections and variable locations are simple registers or location lists. It encodes `foo` and `bar` from `Inputs/debug.c` plus the relevant `.debug_*` sections by hand.
- Dependencies/integration/risk/study notes: Important integration points are `.text.foo`/`.text.bar`, `.debug_loc`, `.debug_abbrev`, `.debug_info`, `.debug_ranges`, and the explicit register-location opcodes. This is a rich study file for how objdump reconstructs source variable lifetimes across multiple sections using DWARF4 location lists.
