## `sources/llvm-project/llvm/test/tools/obj2yaml/Archives/regular.yaml`
Purpose: regression matrix for archive dumping, covering empty archives, multi-member regular archives, non-regular/thin archive rejection, truncated headers/data, bad size parsing, and padding-byte emission rules. Key fields are `!Arch`, `Members`, per-member metadata (`Name`, `LastModified`, `UID`, `GID`, `AccessMode`, `Size`, `Terminator`, `Content`, `PaddingByte`); dependencies are `yaml2obj`, `obj2yaml`, `FileCheck`, `diff`, and `count`, and the main risk surface is default-elision/formatting drift or wrong error text/offsets for malformed archives.

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/bss.s`
Purpose: assembly-driven COFF round-trip test proving `.bss` section size survives `obj2yaml | yaml2obj`. Important symbols are `.bss` and `gv_bss`; it depends on `llvm-mc`, `llvm-objdump`, and the x86 Windows COFF path, and guards against a prior regression where BSS size became zero after YAML conversion.

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/long-file-symbol.yaml`
Purpose: checks COFF file-symbol dumping when the `IMAGE_SYM_CLASS_FILE` auxiliary filename exceeds short-name storage. Important fields are `.file`, `SectionNumber: 65534`, and `File: filename_with_22_chars`; integration is pure `yaml2obj | obj2yaml`, with risk around string-table decoding and preserving long file names rather than truncating or mangling them.

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/long-section-name.yaml`
Purpose: validates long COFF section-name round-tripping through the string table. The key configuration is a section named `.long_section_name` under an I386 header; the main risk is obj2yaml emitting a shortened/raw representation instead of the symbolic long name.

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/section-aux-symbol.yaml`
Purpose: exercises COFF section auxiliary symbol dumping for many `.CRT$...` subsection symbols with `SectionDefinition` aux records. Important symbols are the ordered `.CRT$X*` names and aux fields `Length`, `NumberOfRelocations`, and `NumberOfLinenumbers`; integration role is verifying obj2yaml decodes static section symbols plus aux data precisely, with risk around subsection ordering, relocation counts, or omitted aux blocks.

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/weak-external.yaml`
Purpose: verifies weak external auxiliary records survive COFF round-trip and preserve `Characteristics: 0`. Key pieces are symbol `___main`, its relocation in `.text`, and the `WeakExternal` block (`TagIndex`, `Characteristics`); risk is accidental default-elision or misclassification of weak externals as ordinary externals.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/DXILPart.yaml`
Purpose: validates DXContainer round-tripping with both `DXIL` and `ILDB` parts parsed as embedded program payloads. Important symbols/configuration are `Header` (`FileSize`, `PartCount`, `PartOffsets`) and per-part `Program` fields (`MajorVersion`, `ShaderKind`, `DXILMajorVersion`, `DXILSize`, `DXIL` bytes); dependencies are `yaml2obj`, `obj2yaml`, `FileCheck`, and `diff`, with risk around offset/size accounting and part-specific pretty-printing.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ExplicitSizeAndOffsets.yaml`
Purpose: confirms obj2yaml preserves explicitly supplied DXContainer `FileSize` and `PartOffsets` rather than recomputing different values. Important fields are the full `Header` layout and seven dummy `FKE*` parts; study note is that this is a layout-preservation test, not part-semantic decoding.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart-compute-flags.yaml`
Purpose: checks yaml2obj can synthesize missing `Flags` for an `ILDN` debug-name part from the rest of the structure. Key fields are `NameLength` and `DebugName`; obj2yaml is expected to materialize `Flags: 0`, so the risk is inconsistent default computation between writer and dumper.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart-compute-length.yaml`
Purpose: checks yaml2obj computes `NameLength` automatically for an `ILDN` part when only `Flags` and `DebugName` are given. Integration role is another normalization test: obj2yaml must dump the synthesized length, with risk around string-length calculation or terminator handling.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart-compute.yaml`
Purpose: minimal `ILDN` synthesis case where both `Flags` and `NameLength` are omitted and must be inferred. Important behavior is normalization to `Flags: 0` and `NameLength: 36`; this guards the defaulting path used by yaml2obj before obj2yaml re-emits canonical YAML.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart.yaml`
Purpose: full DXContainer regression combining a parsed `ILDN` debug-name part with a parsed `DXIL` program part. Important fields are the eight-part header layout plus `DebugName` and `Program`; risk is interaction bugs between adjacent typed parts and offset propagation.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/InvalidOffset.yaml`
Purpose: negative test for yaml2obj rejecting impossible `PartOffsets` that do not leave enough room for data. Important check is the exact diagnostic `Offset mismatch, not enough space for data`; this is a build-time validation guard rather than obj2yaml parsing coverage.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/InvalidSize.yaml`
Purpose: negative test for yaml2obj rejecting a container `FileSize` smaller than the required header-plus-parts footprint. Important fields are `FileSize: 64`, `PartCount: 2`, and two fixed-size parts; risk is silent generation of structurally invalid containers.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/OmitSizeAndOffsets.yaml`
Purpose: checks yaml2obj computes omitted `FileSize` and `PartOffsets`, and obj2yaml emits the computed canonical header. Important study note: this is the complement of `ExplicitSizeAndOffsets.yaml`, validating automatic layout synthesis.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/PartTooSmall.yaml`
Purpose: negative parse test showing obj2yaml falls over to a bounds error when a typed part (`HASH`) is too small for its payload structure. The exact dependency is `yaml2obj | not obj2yaml | FileCheck`; risk area is safe bounds checking in part decoders.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderFlags.yaml`
Purpose: exercises full `SFI0` shader-feature flag decoding with a dense mix of true/false bits. Important symbols are the many named flag fields under `Flags`; integration role is proving obj2yaml emits the structured bitfield instead of opaque bytes, with risk around bit-position mapping and omission policy.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderFlagsEmpty.yaml`
Purpose: confirms obj2yaml omits the `Flags` block entirely when all shader feature bits are false. This is a default-elision regression test; risk is noisy YAML or semantic mismatch between empty flags and absent flags.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderHash.yaml`
Purpose: validates structured dumping of a `HASH` part into `IncludesSource` plus 16-byte `Digest`. Important integration detail is automatic header computation (`FileSize`, `PartOffsets`) alongside typed-part decoding; risk is endian/packing errors in digest extraction.

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/VERSPart.yaml`
Purpose: checks `VERS` compiler-version part decoding in a multi-part container. Important fields are `IsDebugBuild`, `IsValidated`, `CommitCount`, `ContentSizeInBytes`, `CommitSha`, and `CustomVersionString`; risk is mixed fixed/variable payload parsing or string truncation.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/DWARF/debug-addr.yaml`
Purpose: DWARF `.debug_addr` coverage across 32/64-bit and LSB/MSB encodings, section-header overrides, parser fallback-to-raw on invalid version/content, and empty-section handling. Important symbols are `DWARF.debug_addr` tables with `Format`, `Length`, `Version`, `AddressSize`, `Entries`; integration depends on `yaml2obj`, `obj2yaml`, and `FileCheck`, and the main risks are address-size sensitivity, header override preservation, and correct raw fallback when parsing fails.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/DWARF/debug-aranges.yaml`
Purpose: exercises `.debug_aranges` dumping for DWARF32/64, cross-endian/class combinations, section-header override preservation, address-size mismatches, malformed-length raw fallback, and empty content. Key fields are `CuOffset`, `AddressSize`, and `Descriptors`; study note is that obj2yaml should prefer the `DWARF` block whenever parsing is still structurally possible, even with early terminators.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/DWARF/debug-ranges.yaml`
Purpose: validates `.debug_ranges` decoding, which depends on matching `debug_info` compilation-unit `AddrSize` values, plus raw fallback when those prerequisites conflict. Important configuration is the coupled `DWARF.debug_info` and `DWARF.debug_ranges` blocks; risk is that parser state spans sections, so a bad CU-address-size matrix should demote the whole section to `Content`.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/DWARF/debug-str.yaml`
Purpose: checks `.debug_str` pretty-printing as string arrays, section-header override preservation, empty-section handling, and raw fallback when a string lacks a null terminator. Important fields are `DWARF.debug_str` entries and `.debug_str` section header attributes; risk is over-eager DWARF decoding of broken bytes.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/DWARF/unrecognized-debug-section.yaml`
Purpose: documents that unknown `.debug_*` sections are not interpreted as DWARF schemas and are dumped as ordinary `Sections` content. Integration role is a boundary test for DWARF section-name dispatch.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/aarch64-sym-other.yaml`
Purpose: validates AArch64-specific `st_other` decoding. Important symbols are `foo1` and `foo2` with `Other: [ STO_AARCH64_VARIANT_PCS ]` plus a raw residual bit value; risk is losing architecture extension bits when generic visibility decoding runs.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/arm-exidx-section.yaml`
Purpose: covers `SHT_ARM_EXIDX` decoding for valid entries, truncated-content fallback, empty sections, and machine-sensitive interpretation of raw type `0x70000001`. Important fields are `Entries` with `Offset` and `Value` including `EXIDX_CANTUNWIND`; risk is endianness bugs and incorrectly decoding the section on non-`EM_ARM` objects.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/bb-addr-map-pgo-analysis-map.yaml`
Purpose: exercises structured dumping of `.llvm_bb_addr_map` version 5 sections including `Entries` plus `PGOAnalyses`, multiple sections, and fallback to raw `Content` for truncation or feature/data mismatches. Important fields are `Feature`, `BBRanges`, `BBEntries`, `FuncEntryCount`, `PGOBBEntries`, and successor branch statistics; risk is feature-bit-driven schema drift or omission of required PGO payloads.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/bb-addr-map.yaml`
Purpose: validates base `.llvm_bb_addr_map` decoding across versions 3 and 4, optional `BaseAddress`/`Feature` elision, multiple same-named sections, basic-block hashes, and fallback on truncation or bogus counts. Important symbols are `CallsiteEndOffsets`, `Hash`, `NumBBRanges`, and `NumBlocks`; study note is that this file distinguishes schema evolution by version and feature bits.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/call-graph-profile-section.yaml`
Purpose: covers `SHT_LLVM_CALL_GRAPH_PROFILE` dumping across 32/64-bit and endian variants, plus many broken-link/size/entry-size cases. Important fields are `Link: .symtab`, `Entries` with `Weight`, and explicit `EntSize` when non-default; risk is deciding when to decode versus leave opaque `Content`, especially if section-to-symbol-table linkage is invalid.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/crel-section.yaml`
Purpose: tests `SHT_CREL` relocation decoding into structured relocations, including signed addends and symbol resolution, plus a bad-`sh_entsize` error path. Important fields are `Link`, `Info`, and `Relocations` with `Offset`, `Symbol`, `Type`, `Addend`; risk is LEB128 decoding failure and correct treatment of empty dynamic relocation sections.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/duplicate-symbol-and-section-names.yaml`
Purpose: verifies obj2yaml uniquifies duplicate section and symbol names using ` (n)` suffixes, preserves relocation references to duplicate symbols, and avoids needless renaming when `.symtab` and `.dynsym` share the same symbol identity. This is an integration test for name canonicalization across sections, symbols, and relocations; risk is ambiguous references or unstable suffix numbering.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/dynamic-section-arch-tags.yaml`
Purpose: validates architecture-specific `.dynamic` tag name decoding for MIPS, Hexagon, PPC, PPC64, AArch64, and RISC-V, plus rejection when a numerically-colliding tag name from the wrong architecture is used. Important symbols are the various `DT_*` enums under `Entries`; risk is machine-sensitive enum tables leaking across architectures.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/dynamic-section.yaml`
Purpose: large baseline for standard `.dynamic` entry dumping, showing recognized tag names, preserved section attributes, and omission of default `EntSize`; it also checks failure on invalid entry size. Important fields are `.dynamic` `Address`, `AddressAlign`, and exhaustive `Entries`; study note is that this file anchors the generic dynamic-tag printer before arch-specific extensions are tested elsewhere.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/eflags.yaml`
Purpose: checks ELF header `Flags` pretty-printing for SPARC-specific `e_flags`. Important configuration is `Machine: EM_SPARC32PLUS` with single-flag variants; risk is numeric fallback or missing named decoding in header emission.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/emachine.yaml`
Purpose: validates ELF header `Machine` dumping for unknown numeric values, known enum values, and omission when `EM_NONE`. This is a simple header-normalization test, with risk around default suppression and enum lookup.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/entsize.yaml`
Purpose: documents `sh_entsize` emission policy: keep it for ordinary sections, omit it for `SHT_SYMTAB`/`SHT_DYNSYM` when it matches `sizeof(ELF_Sym)`, and hard-fail when those symbol-table entry sizes are wrong. Important fields are `.mysymtab` and `.mydynsym`; risk is silently decoding malformed symbol tables.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/eshnum.yaml`
Purpose: covers edge cases for ELF `e_shnum == 0`, including extended section counts stored in section 0, zero-section tables, and no-section-header-table objects. Important header fields are `EShNum` and `EShOff`; study note is the embedded FIXME that obj2yaml still lacks a better `SectionHeaderTable: NoHeaders` representation on dump.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/gnu-hash-section.yaml`
Purpose: validates structured dumping of `SHT_GNU_HASH` into `Header`, `BloomFilter`, `HashBuckets`, and `HashValues`, with many malformed-size/count cases falling back to raw `Content`. Important header fields are `SymNdx`, `Shift2`, `MaskWords`, and `NBuckets`; risk is overflow in size arithmetic and misinterpreting technically malformed hash sections.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/gnu-unique-symbols.yaml`
Purpose: checks GNU-specific symbol binding decoding for `STB_GNU_UNIQUE`. Integration role is small but ABI-relevant: symbol binding must survive round-trip only when `OSABI: ELFOSABI_GNU` is present.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/hash-section.yaml`
Purpose: exercises SysV `SHT_HASH` dumping into `Bucket`/`Chain`, fallback to raw `Content` for malformed headers/sizes/overflow cases, and `EntSize` emission policy. Important fields are `NBucket`, `NChain`, `Bucket`, and `Chain`; risk is count arithmetic overflow and distinguishing default versus explicit entry size.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/hexagon-eflags.yaml`
Purpose: checks Hexagon `e_flags` decoding where machine-generation flags imply matching ISA flags. Important cases are `EF_HEXAGON_MACH_V68/V71T/V91/V93` and expected paired `EF_HEXAGON_ISA_*`; risk is incomplete composite-flag expansion.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/implicit-sections-order.yaml`
Purpose: validates when allocatable implicit sections like `.dynsym`, `.dynstr`, `.symtab`, `.strtab`, and `.shstrtab` must be emitted explicitly, and preserves their interleaving among ordinary sections. Important dependencies are `llvm-readelf` plus `obj2yaml`; risk is wrong omission of allocatable implicit sections or broken `Link` relations when only some implicit tables are materialized.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/invalid-section-name.yaml`
Purpose: regression test against crashes/asserts when section names contain non-representable bytes in `.shstrtab`. Important behavior is graceful YAML emission with some escaped/quoted `Name` instead of termination; risk is unsafe character handling in section-name printing.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/linker-options.yaml`
Purpose: checks `SHT_LLVM_LINKER_OPTIONS` decoding into structured `{Name, Value}` pairs and raw fallback for empty, unterminated, or odd-string-count content. Integration role is a format-specific string-pair parser; risk is partial parsing of corrupt option blobs.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/llvm-addrsig-section.yaml`
Purpose: validates `SHT_LLVM_ADDRSIG` decoding as symbol-name lists when possible, raw numeric indices when unresolved, and full raw `Content` when any ULEB128 entry is malformed. Important fields are `Link: .symtab` and `Symbols`; risk is mixed-mode decoding where one bad entry should poison the whole structured view.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/llvm-deplibs-section.yaml`
Purpose: checks `SHT_LLVM_DEPENDENT_LIBRARIES` string-list decoding into `Libraries`, including empty valid sections and non-null-terminated fallback to `Content`. This is a straightforward string-table parser; risk is accepting unterminated data as valid library names.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/loongarch-eflags.yaml`
Purpose: exhaustively checks LoongArch `e_flags` combinations for ABI float mode and object ABI version across ELF32/ELF64. Important symbols are `EF_LOONGARCH_ABI_*_FLOAT` and `EF_LOONGARCH_OBJABI_V*`; risk is incomplete decoding of combined bitfields.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/mips-abi-flags.yaml`
Purpose: validates structured decoding of `SHT_MIPS_ABIFLAGS`, machine-sensitive interpretation of raw type `0x7000002a`, and `EntSize` policy. Important fields are `ISA`, `ISARevision`, `ISAExtension`, `ASEs`, `FpABI`, register sizes, and `Flags1`; risk is special-section decoding on the wrong machine or default-entry-size confusion.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/mips-eflags.yaml`
Purpose: broad MIPS `e_flags` decoder coverage for flag bits, ABI variants, machine variants, and architecture variants, including the subtle case where `EF_MIPS_ARCH_1` is zero and therefore omitted. Integration role is header enum/bitset validation; risk is overlapping bitfields being printed incorrectly or redundantly.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/no-symbol-reloc.yaml`
Purpose: ensures relocations with no symbol or `Symbol: 0` are dumped without forcing a named symbol reference. Important section is `.rela.text` with two `R_X86_64_NONE` relocations; risk is wrongly inventing symbol names for null-symbol relocations.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/no-symtab.yaml`
Purpose: documents when obj2yaml emits `Symbols`/`DynamicSymbols`: absent for no symbol table, present for a valid empty table, and suppressed again for non-conforming zero-sized tables lacking a null entry. This is an integration boundary test between implicit section materialization and high-level symbol blocks.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/note-section.yaml`
Purpose: checks `SHT_NOTE` dumping into structured `Notes` when sizes are valid and raw `Content` when headers are truncated or claim overlong name/desc fields. Important symbols are note `Name`, `Desc`, and `Type`; risk is bounds checking and byte-printing of arbitrary desc data.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/null-section.yaml`
Purpose: validates when `SHT_NULL` sections are emitted: index 0 only if customized, always when they appear later, with either field form or raw zero `Content` depending on position. Important fields are `Flags`, `Link`, `Info`, `AddressAlign`, `EntSize`, `Address`, and `Size`; risk is losing explicit non-default metadata on the null section.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/offset.yaml`
Purpose: large layout test for section `Offset` emission, expected-offset computation from headers/alignment/order, and special handling of `SHT_NOBITS` and program headers. Important fields are per-section `Offset`, `AddressAlign`, `SectionHeaderTable` reordering, and segment-aware first-section offset rules; risk is incorrect inferred-default offsets causing noisy YAML or hidden layout changes.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/ppc64-relocations.yaml`
Purpose: exhaustive enum coverage for PPC64 relocation type names in `.rela.text`. Integration role is pure relocation-name decoding; the main study note is that this is breadth coverage rather than behavioral semantics.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/program-headers.yaml`
Purpose: comprehensive program-header dumping test covering nested/duplicate/misaligned/empty/non-alloc/NOBITS-containing segments, edge inclusion of zero-sized sections, and validation that segment section ranges are ordered. Important symbols are `ProgramHeaders` fields (`Type`, `Flags`, `FirstSec`, `LastSec`, `VAddr`, `Align`, `Offset`) and their interaction with section layout; risk is incorrect segment-to-section mapping heuristics, especially around empty and `SHT_NOBITS` sections.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/rel-rela-section.yaml`
Purpose: generic `SHT_REL`/`SHT_RELA` emission test showing minimal output for default cases and hard-failure on invalid entry sizes. Important configuration is `.rela.dyn` and `.rel.dyn` with implicit `sh_info == 0`; risk is broken default-field suppression or accepting malformed relocation tables.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/reladyn-section-shinfo.yaml`
Purpose: documents that dynamic relocation section `.rela.dyn` normally keeps `sh_info == 0` without needing explicit YAML, while obj2yaml still preserves flags/link metadata. Integration role is a focused regression against past incorrect `Info` emission.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/relocation-addend.yaml`
Purpose: checks that relocation addends are emitted as signed decimal values across 64-bit and 32-bit ELF, including min/max bounds, and omitted when zero. Important symbols are `.rela.text`/`.rela.text` plus `Addend`; risk is sign-extension or formatting mistakes when converting stored addends to YAML.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/relocation-type.yaml`
Purpose: validates relocation type printing under unknown versus known `e_machine` values. Important behavior is numeric hex emission for unknown machines and enum-name lookup for known machines, with unknown per-machine values still left numeric; risk is applying the wrong machine’s relocation table.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/relr-section.yaml`
Purpose: covers `SHT_RELR` dumping across class/endian variants, raw fallback for truncated payloads, and explicit `EntSize` emission when non-default. Important field is `Entries` as machine-word-sized integers; risk is word-size/endian interpretation or silently ignoring bad entry size metadata.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/retain-section.yaml`
Purpose: checks decoding of retention-related section flags `SHF_GNU_RETAIN` and Solaris `SHF_SUNW_NODISCARD`. Integration role is section-flag enum coverage gated partly by `OSABI`.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/riscv-sym-other.yaml`
Purpose: validates RISC-V-specific `st_other` decoding, parallel to the AArch64 test. Important symbols are `STO_RISCV_VARIANT_CC` plus residual raw bits; risk is architecture-specific other-bits being lost under generic visibility handling.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/section-group.yaml`
Purpose: checks `SHT_GROUP` dumping with symbolic members, signature-symbol resolution through `sh_info`, omission of default `EntSize`, and failure modes for bad entry size or invalid signature symbol index. Important fields are `Members` with `GRP_COMDAT` and section references; risk is confusion between section indices and special group flag words.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/section-type.yaml`
Purpose: validates section-type name printing for known generic types, unknown numeric types, known machine-specific types, and unknown machine-specific numerics. This is simple enum coverage with machine-sensitive decoding.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/sections-info.yaml`
Purpose: regression test for suppressing `Info` when zero and emitting it when non-zero on ordinary sections. Important sections are `.foo` versus `.bar`; risk is noisy/default YAML.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/shinfo.yaml`
Purpose: minimal proof that obj2yaml can dump a non-zero `sh_info` on a regular section. Integration role is ordinary-section metadata coverage, not special-format parsing.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/shlink.yaml`
Purpose: verifies obj2yaml reports unresolved `sh_link` errors for regular sections and resolves valid numeric or named links correctly. Important field is `Link`; risk is silent loss of broken references, which the first test explicitly guards against.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/shstrtab.yaml`
Purpose: extensive coverage of `SectionHeaderStringTable` header emission, including custom names, `SHN_XINDEX`, shared use with `.strtab`/`.dynstr`, absence when default or no headers, reordering/placement behavior, property preservation, bad-name errors, and name uniquification. Important fields are `SectionHeaderStringTable`, `EShStrNdx`, explicit `.shstrtab`/custom `SHT_STRTAB` sections, and several FIXMEs documenting current dump limitations; risk is especially high around interaction with implicit string tables and DWARF `.debug_str` name collisions.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/sht-symtab-shndx.yaml`
Purpose: covers `SHT_SYMTAB_SHNDX` decoding for extended section indices, including valid cases for both `.symtab` and `.dynsym` linkage plus multiple structural error conditions. Important fields are `Entries`, `Link`, and symbol `Index: SHN_XINDEX`; risk is table-length/link validation and correctly pairing one shndx table to the right symbol table.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/special-symbol-indices.yaml`
Purpose: verifies dumping of reserved and processor-specific symbol indices such as `SHN_ABS`, `SHN_COMMON`, machine-defined `0xff01`, and unknown `0xFFFE`. Integration role is symbol-index enum coverage with machine-sensitive naming.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/stack-sizes.yaml`
Purpose: checks `.stack_sizes` section decoding into `<Address, Size>` pairs, raw fallback for truncation, empty-section behavior, and duplicate-section uniquification. Important fields are `Entries` and raw `Content`; risk is variable-length decoding or partial parse acceptance.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/symbol-type.yaml`
Purpose: validates symbol `Type` printing for known enums and unknown numeric values. This is a narrow enum-printer regression with little integration complexity.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/symbol-visibility.yaml`
Purpose: checks symbol visibility decoding through the `Other` field for `STV_DEFAULT`, `INTERNAL`, `HIDDEN`, and `PROTECTED`. Important note: `default` visibility is effectively omitted while non-default visibilities are emitted, so this is also a default-elision test.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/symbol.yaml`
Purpose: validates base symbol dumping policy: omit zero `Size`/`Value`, emit non-zero values, and assign usable names to unnamed `STT_SECTION` symbols based on their referenced section. Important symbols are `foo`, `bar`, and duplicate `.section` section symbols; risk is unstable naming for anonymous section symbols and incorrect default-field suppression.
