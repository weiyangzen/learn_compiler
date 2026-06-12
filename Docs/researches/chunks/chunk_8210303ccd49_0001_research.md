# Chunk Research: chunk_8210303ccd49_0001

Source path: `sources/llvm-project/lldb/source/Plugins/ObjectFile/Mach-O/ObjectFileMachO.cpp`
Line range: 1-6451

## Scope

This chunk covers the beginning of LLDB's Mach-O object-file plugin implementation through the first half of `ObjectFileMachO::SaveCore`. It includes plugin registration, Mach-O header parsing, section creation, symbol-table parsing and synthesis, architecture/UUID/version/dependency discovery, corefile metadata readers, load-address mapping, and the start of Mach-O corefile writing.

The chunk ends in the middle of `SaveCore`, immediately after dispatching LC_THREAD register serialization for ARM64, ARM, and x86_64 and just before handling the RISC-V case.

## Public and Internal APIs Defined

- `ObjectFileMachO::Initialize`, `Terminate`, `CreateInstance`, `CreateMemoryInstance`, and `GetModuleSpecifications` implement plugin lifecycle and object creation for file-backed and memory-backed Mach-O images.
- Segment/section-name helpers return canonical `ConstString`s for `__TEXT`, `__DATA`, `__DATA_DIRTY`, `__DATA_CONST`, `__OBJC`, `__LINKEDIT`, `__DWARF`, `__LLVM_COV`, `__eh_frame`, and `__lldb_no_nlist`.
- `MagicBytesMatch`, static `ParseHeader`, instance `ParseHeader`, `GetByteOrder`, `GetAddressByteSize`, `IsExecutable`, `IsDynamicLoader`, `IsSharedCacheBinary`, and `IsKext` implement basic Mach-O identity and header decoding.
- `GetAddressClass`, `IsStripped`, `GetEncryptedFileRanges`, `CreateSections`, `ProcessSegmentCommand`, `ProcessDysymtabCommand`, and `ParseSymtab` build LLDB sections and symbols from load commands, nlists, dyld tries, indirect symbols, function starts, and optional eh-frame information.
- `Dump`, `GetUUID`, `GetAllArchSpecs`, static/instance `GetArchitecture`, `GetVersion`, `GetMinimumOSVersion`, `GetSDKVersion`, and `GetDependentModules` expose object metadata to LLDB.
- `GetEntryPointAddress`, `GetBaseAddress`, `GetNumThreadContexts`, `FindLC_NOTEByName`, `GetIdentifierString`, `GetAddressableBits`, `GetCorefileMainBinaryInfo`, `GetCorefileThreadExtraInfos`, `GetCorefileProcessMetadata`, and `GetThreadContextAtIndex` handle executable entry points and Mach-O corefile metadata.
- `CalculateType`, `CalculateStrata`, `GetProcessSharedCacheUUID`, `GetLLDBSharedCacheUUID`, `GetIsDynamicLinkEditor`, `CanTrustAddressRanges`, `AllowAssemblyEmulationUnwindPlans`, `GetMachHeaderSection`, `IsGOTSection`, `SectionIsLoadable`, `CalculateSectionLoadAddressForMemoryImage`, and `SetLoadAddress` classify object files and map file sections to target load addresses.
- `CreateAllImageInfosPayload` writes the custom `all image infos` LC_NOTE payload used by LLDB Mach-O corefiles.
- `SaveCore` begins Mach-O core creation by validating Apple target triples, selecting core memory ranges, creating segment commands, initializing a Mach-O core header, and preparing per-thread LC_THREAD data.

## Register Context Helpers

Lines 142-749 define a small LC_THREAD serialization/parsing layer for Mach-O core/debug use:

- `PrintRegisterValue` reads a named register from a `RegisterContext`, falls back to an alternate name, writes exactly the requested byte width, and zero-fills missing/unreadable registers.
- `RegisterContextDarwin_x86_64_Mach`, `RegisterContextDarwin_arm_Mach`, `RegisterContextDarwin_arm64_Mach`, and `RegisterContextDarwin_riscv32_Mach` subclass Darwin register contexts and load register state from LC_THREAD payloads.
- Each class overrides backend read/write hooks to avoid live kernel/thread I/O; register data is treated as already materialized from the Mach-O command.
- Each class has `Create_LC_THREAD(Thread *, Stream &)`, used later by `SaveCore`, to serialize live thread registers into LC_THREAD payload bytes.

State handled here includes GPR, FPU, exception, debug, and CSR register sets depending on architecture. Some FPU support is partial or omitted, especially x86_64 FPU serialization, which is commented out.

## Header, Plugin, and Object Creation Control Flow

`Initialize` registers this plugin with `PluginManager` using file instance creation, memory instance creation, module-spec discovery, and core saving callbacks. `Terminate` unregisters the file creation callback.

File object creation works as follows:

1. `CreateInstance` maps file data if the caller did not provide an extractor.
2. It rejects non-Mach-O magic or `MH_FILESET` files.
3. It remaps the whole requested object if the extractor only contained a prefix.
4. It constructs `ObjectFileMachO`, calls `ParseHeader`, and returns the object only on success.

Memory object creation mirrors this flow with `WritableDataBufferSP` and a process/header address. Both constructors initialize Mach-O section state, entry-point cache, thread-context cache flags, reexported dylibs, assembly-emulation unwind permission, and zeroed header/dysymtab storage.

`ParseHeader` sets byte order and address byte size based on magic (`MH_MAGIC`, `MH_MAGIC_64`, `MH_CIGAM`, `MH_CIGAM_64`), reads six 32-bit header fields, and skips the 64-bit reserved word when present. The instance form also computes possible architecture specs from load commands, matches the module's requested architecture, calls `SetModulesArchitecture`, and ensures load commands are present by reading from memory or mapping the file as needed.

## Section Construction

`CreateSections` builds `m_sections_up` once. It scans all load commands, delegates `LC_SEGMENT` and `LC_SEGMENT_64` to `ProcessSegmentCommand`, records `LC_DYSYMTAB`, and notifies the owning module if dSYM segment addresses forced section-file-address changes.

Important section helpers:

- `SanitizeSegmentCommand` adjusts shared-cache segment file offsets when parsing local shared-cache images and clamps or clears corrupt segment file ranges that exceed `m_length`.
- `GetSegmentPermissions` maps Mach VM protections to LLDB section permissions.
- `GetSectionType` maps Mach-O section flags and well-known section names to LLDB `SectionType` values, including code, C strings, pointer tables, ObjC metadata, DWARF, EH frame, compact unwind, CTF, Swift AST, LLDB summaries/formatters, and zero-fill.
- `SegmentParsingContext` carries encrypted file ranges, the unified section list, next segment/section IDs, and whether file addresses changed.

`ProcessSegmentCommand` reads a segment, sanitizes it, creates a top-level container `Section`, and then creates child sections for each `section_64`/`section`. It handles several non-trivial cases:

- dSYM files reuse existing unified sections except private `__LINKEDIT`.
- dSYM file addresses can replace object-file section addresses when shared-cache rearrangement makes the dSYM addresses the correct basis for DWARF resolution.
- Unnamed segments are represented by synthetic/fake segment containers derived from child `segname` fields.
- Shared-cache local images rewrite section offsets from VM addresses relative to the cached `__TEXT` base.
- 64-bit Mach-O sections only carry 32-bit file offsets; the code tracks overflow with `section_offset_adjust` for files crossing 4 GB boundaries.
- Segment-level encryption comes from `SG_PROTECTED_VERSION_1`; section-level encryption can also be inferred from `LC_ENCRYPTION_INFO`/`LC_ENCRYPTION_INFO_64` ranges.

## Symbol Table Parsing

`ParseSymtab` is the largest API in this chunk and is highly stateful. It reads load commands for `LC_SYMTAB`, `LC_DYSYMTAB`, dyld info/export trie commands, dylib dependency commands, `LC_FUNCTION_STARTS`, and `LC_UUID`.

Data sources differ by object location:

- For in-memory process images, it derives live `__LINKEDIT` addresses from the target, reads nlists, indirect symbols, string tables, function starts, and dyld data from process memory according to `target.memory-module-load-level`. Dyld itself is forced to complete loading.
- For file-backed objects, it creates subset extractors from `m_data_nsp`.
- For local shared-cache images, it slides linkedit-related file offsets from shared-cache-relative offsets to image-relative offsets.

Symbol synthesis and classification use these sources:

- nlist entries from `LC_SYMTAB`;
- dyld export trie entries parsed recursively by `ParseTrieEntries`;
- function starts from `LC_FUNCTION_STARTS`;
- fallback function starts from `__eh_frame` FDEs for non-dSYM objects;
- indirect symbol tables for stubs/trampolines;
- reexport dylib information and undefined-symbol descriptors;
- iOS-only dyld shared cache local nlist data via dyld SPI and Mach VM reads.

The parser tracks `symbols_added` to avoid duplicate synthetic symbols, maps original nlist indexes to final symbol indexes for later indirect-symbol synthesis, and keeps STABS state stacks/maps for function, source-file, include, brace, common-block, static, and global symbols.

Normal nlist parsing is intentionally two-pass:

1. Parse all nlists into a vector.
2. Process debug/STABS symbols first.
3. Process non-debug symbols second so linker symbols can merge into existing debug symbols.

Types are inferred from nlist type, section type, section ancestry, known ObjC symbol prefixes, import sections, EH frame sections, resolver addresses, and section flags. The code coalesces matching `N_FUN`, `N_STSYM`, and `N_GSYM` symbols to avoid duplicate entries, sets weak/reference flags, synthesizes ObjC demangled names when possible, trims unused symbol slots, then adds synthetic dyld-trie symbols, function-start symbols, indirect trampoline/resolver symbols, and reexported symbols.

## Architecture, UUID, Version, and Dependency Metadata

`GetUUID(header, data, lc_offset)` scans `LC_UUID`, ignores a known repeated OpenCL UUID, and returns an empty UUID on malformed data. Instance `GetUUID` guards with the module mutex.

`GetAllArchSpecs` builds candidate `ModuleSpec`s by combining Mach-O CPU type/subtype with OS information from legacy `LC_VERSION_MIN_*` commands and modern `LC_BUILD_VERSION` commands. It handles preload binaries specially, sets Apple vendor for standalone ARM preload binaries, treats legacy x86 non-macOS version-min binaries as simulators, and includes platform-to-OS/environment mapping for macOS, iOS, tvOS, watchOS, bridgeOS, DriverKit, Mac Catalyst, simulators, and XROS.

`GetDependentModules` scans dylib/rpath load commands, skips delayed-init alternate `LC_LOAD_DYLIB` encodings, records direct absolute dependencies, expands `@rpath`, `@loader_path`, and `@executable_path` where possible, and only resolves `@executable_path` dependencies when the object is itself the executable.

`GetVersion` extracts the current version from `LC_ID_DYLIB`. `FindMinimumVersionInfo`, `GetMinimumOSVersion`, and `GetSDKVersion` decode version-min/build-version payloads, although both minimum OS and SDK accessors currently call the same helper that reads the minimum OS field.

## Corefile and LC_NOTE Readers

Corefile metadata support includes:

- `GetNumThreadContexts`, which caches file ranges for `LC_THREAD` payloads.
- `GetThreadContextAtIndex`, which creates one of the architecture-specific `RegisterContextDarwin_*_Mach` wrappers over the cached LC_THREAD data.
- `FindLC_NOTEByName`, which returns `(payload_offset, payload_size)` tuples for matching LC_NOTE owners.
- `GetIdentifierString`, which prefers the `kern ver str` LC_NOTE version 1 payload and falls back to obsolete `LC_IDENT`.
- `GetAddressableBits`, which reads `addrable bits` LC_NOTE versions 3 and 4.
- `GetCorefileMainBinaryInfo`, which reads `main bin spec` LC_NOTE versions up to 2, yielding a main binary address or slide, UUID, and binary type.
- `GetCorefileThreadExtraInfos`, which validates `process metadata` JSON thread count against LC_THREAD count and extracts per-thread IDs.
- `GetCorefileProcessMetadata`, which reads and parses the first `process metadata` LC_NOTE JSON dictionary.

These readers all rely on load-command payload offsets being valid in `m_data_nsp`; most are guarded by the module mutex and log malformed or unexpected metadata rather than throwing.

## Load Address and Classification Control Flow

`CalculateType` maps Mach-O filetype to LLDB object type. It treats 32-bit `MH_OBJECT` files with UUIDs as possible kext-like shared libraries and sets kernel strata as a side effect.

`CalculateStrata` maps Mach-O filetype and flags to user/kernel/raw/unknown strata. Notable behavior: `MH_EXECUTE` with `MH_DYLDLINK` is user strata; otherwise the presence of a `__KLD` section makes it kernel, else raw image.

`GetEntryPointAddress` caches the entry point. It reads `LC_UNIXTHREAD`/`LC_THREAD` register state for ARM, ARM64, and x86_64 by hard-coded PC/RIP offsets; supports `LC_MAIN` by adding the entry offset to `__TEXT`; falls back to `_dyld_start` for dynamic loaders; and finally tries a `start` code symbol.

`GetMachHeaderSection`, `SectionIsLoadable`, `CalculateSectionLoadAddressForMemoryImage`, and `SetLoadAddress` work together to map Mach-O file sections to a target:

- loadable sections must belong to the same module, not be thread-specific, and must exclude special cases such as firmware `__LLVM_COV`, most file-backed/kernel `__LINKEDIT`, and `__DWARF`;
- the Mach header section is preferably loadable `__TEXT`, otherwise the first loadable top-level section at file offset zero;
- `SetLoadAddress` either adds a slide to every loadable top-level section or computes each load address relative to the Mach header section.

## Corefile Writing Start

The chunk defines POD structs for the `all image infos` LC_NOTE payload:

- `all_image_infos_header`
- `image_entry`
- `segment_vmaddr`

`CreateAllImageInfosPayload` gathers the target image list, optionally reduces stack-only corefiles to modules executing in selected stack frames, records UUIDs of executing modules, computes fixed and variable payload layout, writes image entries, segment-name/load-address arrays, and filepath C strings, and returns the final file offset after the payload.

`SaveCore` begins by asserting a process and output file, defaulting unspecified style to dirty-only, validating Apple OS/vendor and supported CPU families, calling `CalculateCoreFileSaveRanges`, converting memory ranges to Mach-O segment commands, creating the Mach-O core header, and preparing per-thread LC_THREAD payloads. The function is incomplete in this chunk; line 6451 is inside the architecture switch at the `CPU_TYPE_RISCV` case.

## Persistent State Mutated

- `m_header`: parsed Mach-O header, used by almost every API.
- `m_dysymtab`: lazily filled by `IsStripped`, `CreateSections`, or `ParseSymtab`.
- `m_sections_up`: object-local section list built by `CreateSections`.
- `m_mach_sections`: raw Mach-O section records, indexed with a leading `NO_SECT` placeholder, later used for indirect symbol stub synthesis.
- `m_entry_point_address`: cached entry point.
- `m_thread_context_offsets` and `m_thread_context_offsets_valid`: cached LC_THREAD payload ranges.
- `m_reexported_dylibs`: populated while scanning dylib load commands.
- `m_allow_assembly_emulation_unwind_plans`: disabled when user binaries lack function starts/eh-frame function boundary information.
- `m_text_address` and `m_linkedit_original_offset`: shared-cache offset normalization state.
- `m_min_os_version` and `m_sdk_versions`: cached version tuples.

## Key Dependencies

This chunk depends heavily on LLDB core abstractions: `ObjectFile`, `Module`, `ModuleSpec`, `PluginManager`, `Section`, `SectionList`, `Symtab`, `Symbol`, `Address`, `Target`, `Process`, `Thread`, `ThreadList`, `DynamicLoader`, `DataExtractor`, `FileSpec`, `FileSpecList`, `Status`, `UUID`, `StreamString`, `Progress`, `Debugger`, `StructuredData`, and `DWARFCallFrameInfo`.

It also depends on LLVM/Mach-O definitions and helpers: `llvm::MachO` load command constants and structs, CPU/filetype/platform constants, `llvm::Triple`, `llvm::VersionTuple`, `llvm::StringRef`, `llvm::SmallString`, `llvm::DenseMap`, `llvm::DenseSet`, `llvm::scope_exit`, and `formatv`.

Apple-only paths depend on dyld SPI, Mach VM APIs, `dlsym`, `uuid_t`, `vm_read`, `vm_region_64`, `vm_deallocate`, `dyld_for_each_installed_shared_cache`, `dyld_shared_cache_*`, and `dyld_image_local_nlist_content_4Symbolication`.

## Risks and Edge Cases

- Many load-command loops trust `cmdsize` for advancement after partially failed reads; malformed `cmdsize` values can cause missed parsing or bad offsets, although most reads are guarded.
- `SanitizeSegmentCommand` reports warnings but cannot propagate errors, so corrupt/truncated segment data is represented by cleared or truncated sections.
- Shared-cache local image handling mutates symbol/linkedit offsets and segment file offsets; incorrect `m_text_address` or `m_linkedit_original_offset` propagation would affect sections and symbols across the object.
- `ParseSymtab` is highly entangled. Symbol array resizing invalidates raw `Symbol *` pointers, so the code explicitly nulls some pointers after resize; other future edits must maintain that discipline.
- The iOS shared-cache local symbol path uses platform-specific block syntax and Mach VM copies, making behavior conditional on target/platform availability and SPI stability.
- `ParseTrieEntries` is recursive and does not appear to track visited trie offsets; corrupt tries with cycles could risk excessive recursion.
- `GetCorefileProcessMetadata` trims trailing NUL bytes with `while (buf.back() == '\0')`; an empty payload would make `back()` unsafe.
- `GetMinimumOSVersion` and `GetSDKVersion` both call `FindMinimumVersionInfo`, which reads minimum OS fields; SDK extraction may be incomplete or intentionally unresolved elsewhere.
- LC_THREAD parsing/serialization support is uneven across architectures and register classes; x86_64 FPU serialization is commented out, and the SaveCore RISC-V branch lies beyond this chunk.
- `GetEntryPointAddress` uses hard-coded register-state offsets for thread commands, which are brittle across ABI changes or unsupported CPU types.
- `GetDependentModules` resolves `@loader_path` and `@executable_path` rpaths using this object's directory; this is pragmatic but may not match all dyld runtime resolution contexts.

## Unresolved Cross-Chunk References

- `ObjectFileMachO::SaveCore` continues past line 6451. The remaining RISC-V LC_THREAD handling, load-command sizing, LC_NOTE emission, memory writing, file I/O, error handling, and final return behavior are outside this chunk.
- `ObjectFileMachO::GetCorefileAllImageInfos` and `ObjectFileMachO::LoadCoreFileImages` are declared later in this source file and are not covered here, although this chunk defines the `all image infos` payload format they likely consume.
- Header declarations and member definitions in `ObjectFileMachO.h` are outside this chunk; inferred member state should be checked there for exact types and invariants.
- Helper types such as `LinkeditDataCommandLargeOffsets`, `DyldInfoCommandLargeOffsets`, `DysymtabCommandLargeOffsets`, `SymtabCommandLargeOffsets`, `EncryptedFileRanges`, and `FileRangeArray` are used here but defined elsewhere.
- Base-class behavior for `ObjectFile::GetSectionList`, `GetSymtab`, `SetModulesArchitecture`, `ReadMemory`, `MapFileData`, `CalculateType`, `CalculateStrata`, and `SaveCoreOptions` is outside this chunk.
- Architecture-specific Darwin register-context base classes determine register layouts, flavor constants, and word counts consumed by the LC_THREAD wrappers but are defined in other files.
