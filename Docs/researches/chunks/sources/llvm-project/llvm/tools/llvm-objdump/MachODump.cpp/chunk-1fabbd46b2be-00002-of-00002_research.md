## `sources/llvm-project/llvm/tools/llvm-objdump/MachODump.cpp`

This chunk is the Mach-O-specific output backend for `llvm-objdump`. It covers four main jobs visible here: Mach-O disassembly setup/execution, external dSYM/debug-info resolution, structured dumping of unwind/load-command metadata, and dyld metadata printers (exports/rebase/bind tables).

Purpose and integration role:
- `DisassembleMachO(...)` is the central orchestration path for section disassembly. It builds LLVM MC-layer objects (`MCInstrInfo`, `MCRegisterInfo`, `MCAsmInfo`, `MCSubtargetInfo`, `MCDisassembler`, `MCInstPrinter`, `MCSymbolizer`), optionally builds a parallel Thumb pipeline, loads DWARF context/source printers when requested, then walks selected sections/symbols and prints decoded instructions.
- `getMachODSymObject(...)` resolves debug info either from an adjacent `.dSYM`, an explicit `--dsym` path, or the original Mach-O. It can open either a plain Mach-O or a universal binary and select the matching architecture slice.
- `printMachOCompactUnwindSection(...)` and `printMachOUnwindInfoSection(...)` decode Mach-O unwind metadata formats directly from section bytes plus relocations.
- The many `Print*LoadCommand` / `Print*thread_state*` helpers implement human-readable Mach-O header and load-command dumping, including architecture-specific register/thread-state decoding.
- `printMachOExportsTrie`, `printMachORebaseTable`, `printMachOBindTable`, `printMachOLazyBindTable`, and `printMachOWeakBindTable` expose dyld fixup metadata; `get_dyld_bind_info_symbolname(...)` also feeds bind names back into disassembly symbolization.

Important symbols and configuration visible in this chunk:
- Disassembly configuration is driven by globals/options such as `MCPU`, `MAttrs`, `TripleName`, `ThumbTripleName`, `DisassemblerOptions`, `PrintImmHex`, `DisassemblyColor`, `UseDbg`, `PrintSource`, `PrintLines`, `FilterSections`, `DisSymName`, `LeadingAddr`, `FullLeadingAddr`, `ShowRawInsn`, `SymbolicOperands`, `Verbose`, `FirstPrivateHeader`, `DSYMFile`, and `IsOtool`.
- `shouldInstPrinterUseColor()` gates instruction-printer color output from `DisassemblyColor`.
- The ARM64 symbolization tail reconstructs literal targets from `ADRP+ADD`, `ADRP+LDR`, and PC-relative `LDR/ADR` patterns, then calls `GuessLiteralPointer(...)`. It also demangles Itanium C++ names beginning with `__Z`.
- `emitComments(...)` flushes deferred comment text into a formatted output stream using `MCAsmInfo` comment syntax/column rules.
- Unwind parsing helpers:
  - `read<T>` / `readNext<T>` perform little-endian byte extraction with minimal bounds checks.
  - `CompactUnwindEntry` models one `__compact_unwind` record plus associated relocations.
  - `findUnwindRelocNameAddend(...)` resolves relocations to either a symbol-relative or section-relative display form.
  - `printRegularSecondLevelUnwindPage(...)` and `printCompressedSecondLevelUnwindPage(...)` decode second-level `__unwind_info` pages of kinds `2` and `3`.
- Load-command printers validate `cmdsize`, offsets, and file bounds before printing fields for segments, sections, symtab/dysymtab, dyld info, UUID, rpath, version min, build version, LC_MAIN, encryption info, linker options, subframework/subumbrella/sublibrary/subclient, routines, threads, dylibs, and generic linkedit-data commands.
- `PrintThreadCommand(...)` is especially ABI-relevant: it parses `LC_THREAD`/`LC_UNIXTHREAD` payloads for x86, x86_64, ARM, and ARM64, byte-swapping as needed and delegating to per-architecture register dump helpers.

Dependencies visible from the chunk:
- Heavy use of LLVM object and MC infrastructure: `MachOObjectFile`, `MachOUniversalBinary`, `ObjectFile`, `Binary`, `MemoryBuffer`, `Target`, `Triple`, `SubtargetFeatures`, `MCTargetOptions`, `MCContext`, `MCDisassembler`, `MCRelocationInfo`, `MCSymbolizer`, `MCInstPrinter`, `DIContext`, `DWARFContext`, `SectionRef`, `SymbolRef`, `RelocationRef`, `WithColor`, `formatted_raw_ostream`, `raw_svector_ostream`.
- Depends on external helpers/callbacks not shown here, including `GetTarget`, `GuessLiteralPointer`, `SymbolizerGetOpInfo`, `SymbolizerSymbolLookUp`, `getSectionsAndSymbols`, `DumpAndSkipDataInCode`, `SourcePrinter`, `LiveElementPrinter`, `reportError`, `unwrapOrError`, and `array_pod_sort`.
- Uses Mach-O constants/types from `llvm::MachO` extensively; this chunk is tightly coupled to Mach-O layout and dyld metadata semantics.

Risks and edge cases:
- Parsing is largely manual with raw offsets and `reinterpret_cast`/`memcpy`; many checks exist, but correctness relies on careful size math and architecture-specific layout assumptions.
- `printMachOUnwindInfoSection(...)` assumes valid top-level indices and fixed 4 KiB second-level pages; malformed inputs could still lead to confusing partial output.
- `DisassembleMachO(...)` mixes symbol-table traversal, section filtering, data-in-code skipping, debug line lookup, and Thumb/ARM mode selection in one large function, which raises maintenance risk.
- Several paths depend on global mutable state (`TripleName`, `ThumbTripleName`, option globals, cached demangled names/bind tables), so reentrancy/thread-safety is weak.
- Bad-opcode fallback is architecture-specific and sometimes advances by a fixed width (`1`, `2`, or `4` bytes); malformed streams on other architectures degrade to warnings and heuristic skipping.
- ARM64 literal reconstruction relies on exact instruction-pattern matching and adjacent-instruction assumptions (`ReferencePC - 4 == info->adrp_addr`), so symbolization quality is best-effort.

Study notes:
- The best entry points in this chunk are `DisassembleMachO`, `printMachOUnwindInfo`, `PrintLoadCommands`, and the dyld table printers; they map closely to end-user `llvm-objdump` features.
- The unwind code is useful if you need ABI-level understanding of Mach-O exception metadata without relying on higher-level LLVM abstractions.
- The thread/load-command printers are mostly schema-to-text translators with validation; they are broad rather than algorithmically deep.
- For future changes, separate concerns worth isolating are: MC disassembly setup, section/symbol iteration, unwind parsing, and load-command formatting.
