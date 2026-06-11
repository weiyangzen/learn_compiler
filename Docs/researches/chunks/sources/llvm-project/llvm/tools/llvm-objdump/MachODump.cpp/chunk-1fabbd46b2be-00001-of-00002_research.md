## `sources/llvm-project/llvm/tools/llvm-objdump/MachODump.cpp`

Partial view of the Mach-O backend for `llvm-objdump`. This chunk covers option parsing, Mach-O/universal/archive dispatch, relocation and section dumping, chained fixups/dyld info, Objective-C metadata decoding, and the beginning of symbolic disassembly support.

**Purpose and Role**

This file implements Mach-O-specific behavior behind `llvm-objdump` and otool-compatible modes. It translates command-line options into global objdump state, opens Mach-O objects, universal binaries, and archives, selects architecture slices, and routes each object through `ProcessMachO()` for requested outputs such as disassembly, relocations, private headers, indirect symbols, data-in-code, function starts, dylib load commands, rpaths, chained fixups, dyld info, DWARF, and Objective-C metadata.

`MachODumper` extends the generic `Dumper` interface for Mach-O private headers. `createMachODumper()` is the integration point used by the generic objdump path.

**Important Symbols and Configuration**

Global option state in `objdump` includes `FirstPrivateHeader`, `ExportsTrie`, `Rebase`, `Rpaths`, `Bind`, `LazyBind`, `WeakBind`, `FullLeadingAddr`, `LeadingHeaders`, `UniversalHeaders`, `IndirectSymbols`, `DataInCode`, `FunctionStartsType`, `LinkOptHints`, `InfoPlist`, `ChainedFixups`, `DyldInfo`, `DylibsUsed`, `DylibId`, `Verbose`, `ObjcMetaData`, `DisSymName`, `IsOtool`, `UseMemberSyntax`, `SymbolicOperands`, and `ArchFlags`. `parseMachOOptions()` populates these from `InputArgList`.

Architecture handling is centered around `ArchFlags`, `ArchAll`, `ValidateArchFlags()`, `checkMachOAndArchFlags()`, and `GetTarget()`. `GetTarget()` derives the target triple from the object when no explicit triple exists and also prepares a Thumb triple for 32-bit ARM Mach-O.

The main processing path is:

- `parseInputMachO(StringRef Filename)`
- `parseInputMachO(MachOUniversalBinary *UB)`
- `ProcessMachO(...)`

`ProcessMachO()` is the command dispatcher for a single Mach-O object and calls the relevant dump helpers based on global option state.

**Key Implementation Areas**

Relocations are handled by `getMachORelocationValueString()`, `printRelocationTargetName()`, `PrintRelocations()`, and `PrintRelocationEntries()`. The code has architecture-specific formatting for x86_64, i386, ARM, ARM64/ARM64_32, PPC, and RISC-V addend relocations. It understands paired relocations such as `X86_64_RELOC_SUBTRACTOR`, `GENERIC_RELOC_SECTDIFF`, `GENERIC_RELOC_LOCAL_SECTDIFF`, and ARM half/sectdiff pairs.

Section content dumping is handled by `DumpSectionContents()` and helpers for raw bytes, cstrings, 4/8/16-byte literals, literal pointers, initializer/terminator pointers, and Info.plist sections. Verbose mode changes behavior substantially: instruction sections are disassembled, literal sections are decoded semantically, and pointer sections may be annotated with symbol names.

Mach-O link-edit and dynamic metadata support includes:

- `PrintIndirectSymbols()` / `PrintIndirectSymbolTable()`
- `PrintDataInCodeTable()` and `DumpAndSkipDataInCode()`
- `PrintFunctionStarts()`
- `PrintLinkOptHints()`
- `PrintChainedFixups()`
- `PrintDyldInfo()`
- `PrintDylibs()`
- `printRpaths()`

Universal binary and archive support is visible in `printMachOUniversalHeaders()`, `printArchiveHeaders()`, `printArchiveChild()`, and the overloads of `parseInputMachO()`. otool-style `archive(member)` syntax is supported when `IsOtool && UseMemberSyntax`.

Objective-C metadata decoding is a major part of the chunk. It defines local ABI structs for ObjC1 and ObjC2 metadata, including class, category, protocol, method, ivar, property, image info, message refs, and CFString layouts. It provides endian swap helpers for each struct, then decoders for 64-bit ObjC2, 32-bit ObjC2, and 32-bit ObjC1 metadata. Entry points include `printObjcMetaData()`, `printObjc2_64bit_MetaData()`, `printObjc2_32bit_MetaData()`, and `printObjc1_32bit_MetaData()`.

Symbolic disassembly support begins with `DisassembleInfo`, `SymbolizerGetOpInfo()`, `SymbolizerSymbolLookUp()`, and helpers such as `GuessSymbolName()`, `GuessCstringPointer()`, `GuessIndirectSymbol()`, `GuessPointerPointer()`, and ObjC-specific name resolution helpers. This chunk ends mid-function inside the ARM64 `ADDXri` symbolic lookup path, so the full disassembly flow is not visible.

**Dependencies**

This file depends heavily on LLVM object and MC infrastructure:

- `llvm/Object/MachO.h`, `MachOUniversal.h` for Mach-O parsing.
- `llvm/BinaryFormat/MachO.h` for constants and ABI structures.
- `llvm/MC/*` and `llvm/MC/TargetRegistry.h` for disassembly.
- `llvm/DebugInfo/DWARF/DWARFContext.h` and `DIContext` for DWARF dumping.
- `llvm/Demangle/Demangle.h` for C++ demangling during symbolic disassembly.
- LLVM support utilities for endian conversion, LEB128 decoding, formatting, diagnostics, memory buffers, and raw streams.

It also integrates with local objdump files: `MachODump.h`, `ObjdumpOptID.h`, `SourcePrinter.h`, and `llvm-objdump.h`.

**Risks and Fragile Areas**

Bounds handling is mixed. Many metadata readers check section remaining size before `memcpy`, but some paths still rely on pointer arithmetic into object contents and null-terminated strings. Malformed Mach-O files are partially tolerated, but the code contains many places where bad offsets or truncated structures can produce partial output rather than hard errors.

There are several typo-level output strings such as “entends” and “optimiztion”; these are user-visible but likely preserved for compatibility.

Endian handling is explicit and repeated. Any new metadata struct or field must be added to the relevant `swapStruct()` overload or output may be wrong on opposite-endian Mach-O input.

Symbol and relocation handling is architecture-specific. Paired relocations require correct ordering; malformed pairs call `reportError()`. Adding a new relocation type requires updates in both printed relocation tables and symbolic operand logic.

Objective-C decoding encodes private ABI knowledge directly in this file. The code has separate logic for ObjC1, ObjC2, 32-bit, 64-bit, relative method lists, Swift markers, and dyld-bound symbols, so changes here can affect both `--objc-meta-data` output and disassembly annotations.

**Study Notes**

Start with `parseMachOOptions()` to map command-line flags to behavior, then read `ProcessMachO()` to understand dispatch order. For file traversal behavior, study both `parseInputMachO()` overloads because archive, universal binary, architecture filtering, and otool member syntax are handled before per-object dumping.

For binary-format work, focus on the recurring pattern: locate section/load command, read raw bytes through `MachOObjectFile`, endian-swap if needed, resolve symbols/relocations if verbose, then print otool-like text. For disassembly annotations, follow `DisassembleInfo` through `SymbolizerGetOpInfo()` and `SymbolizerSymbolLookUp()`; those functions bridge Mach-O relocation/symbol metadata into LLVM’s disassembler callback API.
