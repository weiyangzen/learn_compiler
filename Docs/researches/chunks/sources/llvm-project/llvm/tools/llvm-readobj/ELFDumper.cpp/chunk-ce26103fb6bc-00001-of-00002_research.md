## `sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp`

**Purpose:** Implements the ELF-specific backend for `llvm-readobj`/`llvm-readelf` style dumping. This chunk covers object setup, dynamic table parsing, symbol/version lookup, relocation printing, section/program header dumping, hash tables, MIPS GOT/PLT support, notes, memtag metadata, SFrame display, dependent libraries, and part of stack-size/callgraph support.

**Important symbols and structure:**
- `ELFDumper<ELFT>` is the core templated dumper over ELF class/endianness. It owns references to `ELFObjectFile<ELFT>` and `ELFFile<ELFT>`, caches key sections (`.symtab`, `.dynsym`, `.gnu.version*`, `.llvm_addrsig`), dynamic regions, hash tables, and section-index extension tables.
- `GNUELFDumper`, `LLVMELFDumper`, and `JSONELFDumper` specialize output style. `createELFDumper()` selects one from `opts::Output`.
- `DynRegionInfo` models dynamic-table-discovered byte ranges and validates size/entity-size/file bounds before exposing typed arrays.
- `Relocation<ELFT>` normalizes `Rel` and `Rela`, including MIPS64 little-endian type/symbol extraction and optional addends.
- `RelSymbol<ELFT>`, `GroupSection`, `FunctionCallgraphInfo`, and `MipsGOTParser<ELFT>` are local data carriers for relocation targets, section groups, call graph metadata, and MIPS ABI tables.
- Many `EnumEntry` tables map ELF constants to display names for headers, machines, OSABI, section flags, program headers, symbol flags, dynamic flags, notes, and architecture-specific e_flags.

**Dependencies:**
- Heavy use of LLVM object APIs: `llvm/Object/ELF.h`, `ELFObjectFile.h`, `ELFTypes.h`, `SFrameParser.h`, `StackMapParser.h`, relocation helpers.
- Uses `ScopedPrinter`, `formatted_raw_ostream`, `DataExtractor`, `Expected/Error`, `ArrayRef`, `SmallVector`, `DenseMap`, `BitVector`, and target attribute parsers.
- Architecture-specific support is visible for ARM EHABI, AArch64 attributes/memtag/PAuth, AMDGPU metadata, Hexagon/MSP430/RISCV attributes, MIPS ABI/GOT/PLT, LoongArch, CUDA/NVPTX, x86 GNU properties, and core-note formats.

**Integration role:**
- This file bridges generic `ObjDumper` virtual operations to ELF-specific readers and output formats.
- Constructor scans section headers to prime caches, then calls `loadDynamicTable()` and `parseDynamicTable()` so later print operations can use dynamic strings, symbols, relocations, version data, and hash tables.
- GNU output attempts to match GNU `readelf` formatting closely, including field widths, section flag letters, relocation tables, version sections, and program header mapping.
- LLVM/JSON dumpers share the same ELF parsing layer but override rendering methods.

**Notable implementation details:**
- Dynamic-table discovery reconciles `PT_DYNAMIC` and `SHT_DYNAMIC`, warns on disagreement, prefers valid `PT_DYNAMIC`, and tolerates broken section entry sizes by using expected entry size.
- `dynamic_table()` truncates at the first `DT_NULL` while preserving malformed trailing bytes from affecting normal dumps.
- Dynamic symbol size can be derived from `DT_HASH.nchain`; unsupported nonstandard 8-byte SysV hash entries on S390/Alpha are rejected.
- Symbol names include demangling if `opts::Demangle` is enabled and append GNU version suffixes for dynamic symbols.
- RISC-V vendor relocations are stateful: `R_RISCV_VENDOR` records a vendor symbol and the immediately following matching custom relocation may be renamed.
- Hash histogram code detects SysV hash chain cycles with `BitVector`.
- Notes have pretty-printers for GNU, Android memtag, FreeBSD, AMD/AMDGPU, LLVM OpenMP offload, and `CORE` `NT_FILE`.
- AArch64 memtag dumping combines dynamic tags, Android notes, and `SHT_AARCH64_MEMTAG_GLOBALS_DYNAMIC` descriptor decoding.

**Risks and edge cases:**
- Many paths operate on raw pointers into mapped file data; correctness depends on repeated explicit bounds checks. `DynRegionInfo`, hash validators, string table checks, and note parsers mitigate this.
- Several paths use `cantFail`/`unwrapOrError`; in malformed-object cases these are only safe when earlier validation guarantees correctness. MIPS static GOT and some section-name accesses are examples to inspect carefully.
- `forEachRelocationDo()` leaves `SymTab` uninitialized for RELR-like sections before passing `nullptr`; current control flow handles this, but it is a fragile pattern.
- GNU hash symbol printing indexes `Values[SymIndex - GnuHash.symndx]`; malformed buckets are partly guarded, but this area is sensitive to out-of-range tables.
- State for RISC-V vendor relocations is stored on the dumper (`CurrentRISCVVendorSymbol/Offset`), so ordering assumptions matter across relocation iteration.
- This is a partial file; declarations for many overrides are visible, but not all implementations are included in this chunk.

**Study notes:**
- Start with `ELFDumper` construction, `loadDynamicTable()`, and `parseDynamicTable()` to understand how runtime ELF metadata is cached.
- Then follow one output path, e.g. `GNUELFDumper::printRelocations()` → `ELFDumper::printRelocationsHelper()` → `forEachRelocationDo()` → `printReloc()` → `printRelRelaReloc()`.
- For ABI-specific behavior, MIPS GOT/PLT and AArch64 memtag are the densest examples in this chunk.
- Error handling is intentionally warning-oriented: malformed ELF input should usually produce partial output plus warnings rather than aborting the whole dump.
