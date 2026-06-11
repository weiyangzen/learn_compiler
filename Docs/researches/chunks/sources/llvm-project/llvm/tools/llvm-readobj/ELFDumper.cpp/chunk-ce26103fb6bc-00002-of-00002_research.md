## `sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp`

This chunk implements a large part of ELF-specific output for `llvm-readobj`, with parallel output styles for GNU-like text, LLVM structured text, and JSON. It focuses on stack size metadata, MIPS ABI/GOT/PLT reporting, ELF headers, sections, symbols, relocations, dynamic tables, notes, call graph metadata, basic block address maps, linker options, dependent libraries, and address-significance data.

Important symbols and behavior:

- `ELFDumper<ELFT>::printFunctionStackSize`, `printStackSize`, `printNonRelocatableStackSizes`, and `printRelocatableStackSizes` decode `.stack_sizes`.
  - Non-relocatable files read function addresses directly.
  - Relocatable files pair `.stack_sizes` with relocation sections via `Obj.getSectionAndRelocations`.
  - CREL relocations are explicitly warned as unsupported here.
  - Uses `DataExtractor` and ULEB128 decoding for stack sizes.
- `GNUELFDumper<ELFT>::printStackSizes` and `LLVMELFDumper<ELFT>::printStackSizes` share the same lower-level decoding but emit different formats.
- `printMipsGOT`, `printMipsPLT`, and `printMipsABIFlags` emit MIPS-specific ABI, GOT, and PLT state.
  - They depend on `MipsGOTParser<ELFT>`, dynamic symbols, dynamic string tables, and `.MIPS.abiflags`.
- `LLVMELFDumper<ELFT>::printFileHeaders` prints ELF identity, type, machine, offsets, flags, and section/program header metadata.
  - Contains target-specific flag decoding for MIPS, AMDGPU, RISC-V, SPARC, AVR, LoongArch, Xtensa, and CUDA.
- `printGroupSections`, `printSectionHeaders`, `printSymbols`, `printSymbol`, and `printSymbolSection` handle section and symbol presentation.
  - Section-symbol mapping uses `.symtab`, string tables, and `SHT_SYMTAB_SHNDX` data.
- Relocation output flows through `printRelocations`, `printRelocationSectionInfo`, `printRelRelaReloc`, `printExpandedRelRelaReloc`, and `printDefaultRelRelaReloc`.
  - JSON forces expanded relocation form by overriding default printing.
- Dynamic output is split between LLVM-style and JSON-style implementations.
  - `LLVMELFDumper::printDynamicTable` emits formatted rows.
  - `JSONELFDumper::printDynamicTable` emits structured entries plus auxiliary fields for names, libraries, paths, and flags.
- LLVM metadata sections handled here include:
  - `SHT_LLVM_CALL_GRAPH_PROFILE` via `printCGProfile`.
  - `SHT_LLVM_CALL_GRAPH` via `printCallGraphInfo`.
  - `SHT_LLVM_BB_ADDR_MAP` via `printBBAddrMaps`.
  - `SHT_LLVM_LINKER_OPTIONS` via `printELFLinkerOptions`.
  - `.llvm_addrsig` equivalent through `printAddrsig`.
- Note handling is centralized in `LLVMELFDumper<ELFT>::printNotes`.
  - GNU, Android, FreeBSD, AMD, AMDGPU, LLVM OpenMP offload, and core `NT_FILE` notes have custom pretty-printers.
  - Unknown or unhandled notes fall back to raw descriptor bytes.

Dependencies visible in the chunk:

- LLVM ELF object APIs: `ELFFile<ELFT>`, `Elf_Shdr`, `Elf_Sym`, `Elf_Dyn`, `Elf_Phdr`, relocation ranges, symbol tables, section contents, and version metadata APIs.
- LLVM support utilities: `Expected`, `Error`, `SmallVector`, `ArrayRef`, `StringRef`, `Twine`, `DataExtractor`, `ScopedPrinter`, `DictScope`, `ListScope`, `MapVector`.
- Target/ABI enum tables such as `ElfSymbolTypes`, `ElfMachineType`, `ElfHeaderMipsFlags`, `ElfHeaderAMDGPUFlagsABIVersion*`, `ElfHeaderRISCVFlags`, and MIPS ABI flag tables.
- Helper routines not defined in this chunk but heavily integrated: `reportUniqueWarning`, `unwrapOrError`, `getRelocationResolver`, `forEachRelocationDo`, `getFullSymbolName`, `getStaticSymbolName`, `decodeBBAddrMap`, `processNotesHelper`, and note parsers.

Integration role:

This code is the output and decoding layer between raw ELF object structures and user-facing `llvm-readobj`/`llvm-readelf` views. The same parsed ELF data is rendered through different dumper subclasses:

- `GNUELFDumper` for GNU-compatible textual output.
- `LLVMELFDumper` for LLVM structured textual output.
- `JSONELFDumper` for machine-readable JSON.

The template parameter `ELFT` keeps the implementation shared across ELF class and endianness variants.

Risks and edge cases:

- Many paths intentionally warn and continue rather than fail, especially malformed optional metadata.
- `unwrapOrError`/`cantFail` are used in places where malformed objects may terminate dumping instead of producing recoverable warnings.
- Stack size decoding is sensitive to relocation validity, function-section matching, offset bounds, and ULEB128 correctness.
- CREL relocation sections for `.stack_sizes` are recognized but unsupported.
- Symbol section resolution can fail for invalid `SHN_XINDEX`/`SHT_SYMTAB_SHNDX` references.
- Call graph and BB address map output depends on relocation pairing and symbol lookup; missing relocations degrade output quality.
- Some output behavior differs intentionally between LLVM text and JSON, e.g. zero `st_other` fields and relocation formatting.

Study notes:

- Start with the stack size path to understand the shared dumper architecture: public printer methods dispatch into common `ELFDumper` helpers, while subclasses only customize entry formatting.
- Compare GNU, LLVM, and JSON implementations of MIPS GOT/PLT output to see how the same semantic data is rendered differently.
- `printFileHeaders` is a compact map of target-specific ELF flag policy.
- `printNotes` is a useful example of layered parsing: identify owner/type, try a specialized decoder, then fall back to raw bytes.
- For malformed-object behavior, track when code uses `reportUniqueWarning` versus `unwrapOrError` or `cantFail`; that distinction controls whether dumping continues.
