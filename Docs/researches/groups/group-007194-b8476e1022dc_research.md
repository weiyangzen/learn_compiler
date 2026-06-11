## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/call-graph-profile-section.yaml`
- Purpose: covers `SHT_LLVM_CALL_GRAPH_PROFILE` creation across ELF32/ELF64 and little/big endian, plus raw `Content`, `Size`, and structured `Entries` modes.
- Important details: default `sh_link` points at `.symtab`, default `EntrySize` checked as `8`, weights are serialized endian-dependently, and `Entries` is mutually exclusive with `Content`/`Size`; study note: the comment says “entry size ... 16” while the checks assert `8`, so the file also documents a comment/check mismatch.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/class-endianness.yaml`
- Purpose: validates `FileHeader.Class`/`Data` enum substitution via `[[BITS]]` and `[[ENCODE]]`, proving yaml2obj emits the expected ELF header identity bytes.
- Risks/integration: this is pure header-enum coverage for yaml enum parsing; bad enum values (`BITS=16`, empty `ENCODE`) must fail with `unknown enumerated scalar`.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken-info.yaml`
- Purpose: tests `SHT_GROUP` `Info` handling in two modes: arbitrary numeric `Info` passthrough and multi-error reporting for unknown symbol names.
- Integration role: exercises group-section signature resolution and confirms diagnostics are accumulated across multiple bad sections instead of stopping after the first failure.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken-members.yaml`
- Purpose: negative coverage for `SHT_GROUP.Members` resolution when member section names do not exist.
- Study note: the important behavior is multi-diagnostic reporting for each unknown member entry, not just one group-level failure.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken.yaml`
- Purpose: shows yaml2obj can build a group with a custom group type word (`0xFF`) and numeric member section indices.
- Important symbols/configuration: `Info: foo` resolves through `Symbols`, the first `Members` entry becomes the group type, and numeric section references bypass name lookup; this is ABI-relevant because it tests raw section-index and group-flag encoding.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/content-array.yaml`
- Purpose: covers `ContentArray` as an alternate byte-wise section payload description, including multiline YAML with inline comments.
- Risks/rules: `ContentArray` cannot be combined with `Content`; with `Size`, smaller sizes error, equal sizes are a no-op, and larger sizes zero-pad the payload.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/custom-fill.yaml`
- Purpose: documents the synthetic `Fill` chunk type, which emits file bytes and participates in layout/program-header spans without becoming a real ELF section header.
- Important rules: `Size` is mandatory, `Pattern` is optional and can be empty, fills can be named and referenced by `ProgramHeaders`, duplicate fill names are rejected, `Offset` cannot go backward, and fills can force segment `p_filesz` growth and consume virtual/file space like ordinary non-`NOBITS` data.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/custom-null-section.yaml`
- Purpose: special-cases explicit `SHT_NULL` definitions, including redefining the first null section’s metadata and overriding `ShOffset`/`ShSize`/`Offset`.
- Study notes: changing the first null section’s logical `Size` does not grow file data, unspecified null-section fields default to zero, multiple `SHT_NULL` sections are allowed, and bad `Link` references still diagnose normally.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/duplicate-section-names.yaml`
- Purpose: exercises yaml2obj’s duplicate-section-name scheme where YAML names may include suffixes like `(.1)`-style disambiguators but the emitted ELF names can collapse back to the same visible string.
- Risks/integration: exact duplicate suffixed names are rejected, symbol/group references can still target the suffixed YAML identities, and this file is important for understanding “display name” vs “YAML lookup name” divergence.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/duplicate-symbol-names.yaml`
- Purpose: same suffix/disambiguation model as duplicate sections, but for symbols and relocation lookup.
- Important behavior: exact duplicate symbol names error, suffixed variants are legal and relocations resolve them correctly; this matters for tests that need repeated visible names but distinct symbol-table entries.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-relocations.yaml`
- Purpose: proves relocation sections linked to `.dynsym` resolve against `DynamicSymbols`, while sections linked to `.symtab` resolve against regular `Symbols`.
- Integration role: the shared name `both` intentionally has different values in the two tables, so the file verifies symbol-table selection logic rather than just relocation emission.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-section-i386.yaml`
- Purpose: validates `.dynamic` entry emission in a 32-bit ELF shared object and confirms llvm-readobj can decode the resulting dynamic table.
- Important configuration: explicit `SHT_DYNAMIC`, `Entries`, and `PT_DYNAMIC`/`PT_LOAD` headers are used to cover both section-level serialization and program-header integration.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-section-raw-content.yaml`
- Purpose: covers raw `.dynamic` payload construction through `Content` and/or `Size`, without structured dynamic entries.
- Rules: `Entries` cannot be mixed with `Content` or `Size`; absent all three keys yields an empty `SHT_DYNAMIC` section.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-section.yaml`
- Purpose: checks default `sh_entsize` for `SHT_DYNAMIC` is class-dependent (`16` for ELF64, `8` for ELF32).
- Study note: also confirms `EntSize` can be overridden arbitrarily, so default ABI sizing and raw header override paths are both covered.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-symbols.yaml`
- Purpose: tests explicit `DynamicSymbols` handling, implicit `.dynsym`/`.dynstr` insertion/order, and dynamic symbol binding display through `llvm-nm --dynamic`.
- Risks: dynamic symbols may reference sections by numeric index, invalid numeric indices only produce consumer warnings, and unknown named sections are hard errors during yaml2obj parsing.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynsym-section.yaml`
- Purpose: focuses on explicitly listed `.dynsym` sections, especially when `.dynstr` is missing or when `Link`/`Offset` is manually overridden.
- Integration role: documents default `sh_link=0` without `.dynstr`, default linking to `.dynstr` when present, and explicit link-by-index or link-by-name override behavior.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynsymtab-implicit-sections-size-content.yaml`
- Purpose: covers the implicit dynamic symbol table section when `DynamicSymbols` exist, versus raw custom `.dynsym` contents when they do not.
- Rules: `.dynsym` cannot use `Size` or `Content` together with `DynamicSymbols`; without symbols, raw `Content`/`Size` are allowed and zero-padding behavior matches ordinary sections.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/eflags.yaml`
- Purpose: minimal coverage for `FileHeader.Flags` encoding with `Machine: EM_NONE`.
- Study note: an empty flag list must serialize to `e_flags = 0`, confirming the generic bitset path works even for a machine with no named `EF_*` bits.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/emachine.yaml`
- Purpose: validates `FileHeader.Machine` parsing for numeric values, named enums, and range failures.
- Risks: machine values are limited to 16 bits, unknown strings fall into numeric parsing and error as invalid hex16 input, and this file documents both behaviors explicitly.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/empty-symbols.yaml`
- Purpose: regression test that an empty optional mapping `Symbols:` is accepted as equivalent to an empty symbol list.
- Integration role: this is parser robustness coverage, not ELF-layout coverage.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/ent-size.yaml`
- Purpose: verifies explicit `EntSize` passthrough on ordinary `PROGBITS` and `SHT_DYNAMIC` sections.
- Study note: yaml2obj does not force ABI-derived entry sizes when the test explicitly sets them, even to `0` for `.mydynamic`.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/gnu-hash-section.yaml`
- Purpose: comprehensive `SHT_GNU_HASH` coverage for raw `Content`, structured `Header`/`BloomFilter`/`HashBuckets`/`HashValues`, default `.dynsym` linking, and 32/64-bit layout differences.
- Important rules: the structured keys are all-or-nothing, `Header.SymNdx` and `Shift2` are mandatory, structured mode cannot mix with `Content`/`Size`, `NBuckets`/`MaskWords` can override derived header counts, and empty/no-key sections are legal.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/gnu-unique-symbols.yaml`
- Purpose: checks creation of `STB_GNU_UNIQUE` symbols.
- Integration role: requires GNU OSABI and validates consumer-side symbol-binding decoding rather than section layout.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/group.yaml`
- Purpose: generic `SHT_GROUP` content construction tests using raw `Content`, `Size`, or structured `Members`.
- Rules: `Members` is mutually exclusive with `Content`/`Size`, default `EntrySize` is `4`, and explicit `EntSize` overrides are allowed.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/hash-section.yaml`
- Purpose: broad `SHT_HASH` coverage for raw content, structured `Bucket`/`Chain` emission, default and explicit `Link`, and `NBucket`/`NChain` header overrides.
- Risks: `Bucket` and `Chain` must appear together, they cannot mix with `Content`/`Size`, and the file distinguishes logical header-count overrides from payload-size computation.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/header-elfdatanone.yaml`
- Purpose: demonstrates yaml2obj can deliberately emit an invalid ELF identification value `ELFDATANONE`.
- Integration role: this is raw-binary tooling coverage for malformed-but-emittable headers, checked via `od` rather than structural readers.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/header-osabi.yaml`
- Purpose: exhaustive table-driven coverage of `FileHeader.OSABI` parsing across standard names, aliases like `ELFOSABI_LINUX`, arch-specific numerics, and raw numeric input.
- Study note: the file is mainly an enum-to-byte mapping oracle; it matters because OSABI-dependent behaviors exist elsewhere, such as retain-flag decoding.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/header-sh-fields.yaml`
- Purpose: validates explicit overrides for ELF header table metadata: `EShOff`, `EShNum`, `EShStrNdx`, `EShEntSize`, `EPhOff`, `EPhNum`, `EPhEntSize`.
- Risks/integration: overrides can produce nonstandard headers and are checked partly via raw byte dumps, so this file documents that yaml2obj permits header-level inconsistency when explicitly requested.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections-addr.yaml`
- Purpose: shows that explicitly listed implicit sections (`.dynstr`, `.dynsym`, `.strtab`, `.symtab`) retain their explicit `Address` values.
- Integration role: covers address propagation for sections that yaml2obj usually synthesizes automatically.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections-info.yaml`
- Purpose: checks default and explicit `sh_info` behavior for implicit symbol/string table sections.
- Important symbols/configuration: `.symtab` info becomes first non-local symbol index, `.dynsym` info becomes first non-local dynsym index, string tables default to `0`, and explicit `Info` overrides suppress those derived values.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections-types.yaml`
- Purpose: verifies default section types for implicit sections and confirms they can be overridden arbitrarily when listed explicitly.
- Study note: even “normally implicit” sections use the explicit YAML `Type` verbatim, while separate symbols are used only to make resulting sizes readable by consumers.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections.yaml`
- Purpose: covers explicit insertion and ordering of `.dynstr`, `.dynsym`, `.symtab`, `.strtab`, `.shstrtab`, including offsets and addresses.
- Risks: explicit listing without dynamic symbols still creates empty `.dynstr`/`.dynsym`; `.symtab` is only added implicitly when a `Symbols` key exists.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/invalid-docnum.yaml`
- Purpose: negative CLI coverage for `--docnum` values beyond the number of YAML documents.
- Integration role: this tests document-selection plumbing, not ELF semantics.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/linker-options.yaml`
- Purpose: tests `SHT_LLVM_LINKER_OPTIONS` emission from structured `Options` pairs or raw `Content`/`Size`.
- Important rules: each option requires both `Name` and `Value`, `Options` cannot mix with `Content`/`Size`, omitted payload keys produce an empty section, and string-dump output proves NUL-separated encoding.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/llvm-addrsig-section.yaml`
- Purpose: covers `SHT_LLVM_ADDRSIG` construction via `Symbols` lists, raw `Content`, or `Size`.
- Risks/study notes: symbol references may be names or numeric indices, max accepted numeric width is 32 bits, `Symbols` is mutually exclusive with `Content`/`Size`, default `Link` goes to `.symtab`, and the overflow case reports through the symbol-resolution diagnostic path.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/llvm-deplibs-section.yaml`
- Purpose: tests `SHT_LLVM_DEPENDENT_LIBRARIES` using `Libraries` string lists or raw `Content`/`Size`.
- Important details: `Libraries` serializes as consecutive NUL-terminated names, cannot mix with `Content`/`Size`, and empty sections are legal when no payload keys are present.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/local-symbols.yaml`
- Purpose: focused regression for `.symtab.sh_info` derived from the count of local symbols.
- Integration role: this is the core “first non-local symbol index” rule isolated from the larger implicit-sections tests.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/mips-abi-flags.yaml`
- Purpose: machine-specific coverage for structured `SHT_MIPS_ABIFLAGS` emission, including ISA, ASE, FP ABI, register sizes, and flags.
- Risks: the section type only parses meaningfully for `EM_MIPS`, and raw `Content`/`Size` are explicitly unimplemented here, so this file defines current feature limits as much as supported behavior.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/no-phdrs.yaml`
- Purpose: confirms ELF headers zero `e_phoff` and `e_phentsize` when no `ProgramHeaders` are present.
- Study note: a small but ABI-relevant default-header regression guard.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/nobits.yaml`
- Purpose: documents `SHT_NOBITS` section handling.
- Rules: `Size` alone or no payload keys are valid, but `Content` is forbidden because `NOBITS` sections reserve logical size without file bytes.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/none-value.yaml`
- Purpose: explains the special substitution token `<none>` for `Optional<>` YAML fields.
- Integration role: it is a parser/no-op contract test showing `<none>` is semantically identical to omitting the field.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/note-section.yaml`
- Purpose: extensive `SHT_NOTE` coverage for structured `Notes` entries, raw `Content`, `Size`, endianness/class differences, note-type enums, and alignment/padding rules.
- Important rules: `Type` is mandatory per note, `Name`/`Desc` are optional, `Notes` cannot mix with `Content`/`Size`, note-entry layout follows `AddressAlign` rather than `ShAddrAlign`, invalid alignment/offset are diagnosed, and an empty `Notes: []` array is explicitly allowed.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/output-limit.yaml`
- Purpose: tests yaml2obj’s default 10 MB output-size limit and the `--max-size` override.
- Risks/integration: both oversized section data and oversized alignment gaps can trigger the limit, and `--max-size=0` disables it entirely.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shaddralign.yaml`
- Purpose: verifies `ShAddrAlign` overrides the header field independently of actual placement, which still follows `AddressAlign`.
- Study note: this is a “header lies about layout” test; file size and section offsets stay driven by real placement rules.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shflags.yaml`
- Purpose: covers raw `ShFlags` overrides for both implicit and ordinary sections.
- Rules: `ShFlags` exists to bypass normal flag validation and therefore cannot be combined with symbolic `Flags`.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shname.yaml`
- Purpose: shows `ShName` can override the section-header string-table index without changing the actual `.shstrtab` contents.
- Integration role: important for binary-tooling tests that need mismatched displayed names vs stored string-table layout.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shoffset.yaml`
- Purpose: validates `ShOffset` header overrides across many section kinds.
- Study note: `ShOffset` changes only the reported `sh_offset`; it does not move payload bytes or alter file size.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shsize.yaml`
- Purpose: validates `ShSize` header overrides, including cases where `sh_size` diverges from actual emitted bytes and where overlaps become representable.
- Risks: `Size` still controls written byte count, while `ShSize` only changes header metadata; consumers may therefore see overlapping or misleading section extents.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shtype.yaml`
- Purpose: shows `ShType` can replace the on-disk section-header type while yaml2obj still accepts the YAML schema for the original semantic `Type`.
- Integration role: the `SHT_GNU_verneed` payload is serialized from `Dependencies`, then presented in the header as `SHT_PROGBITS`, which is useful for malformed-header tests.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-address.yaml`
- Purpose: documents how yaml2obj derives `p_vaddr` and `p_paddr` for empty segments and section-backed segments.
- Important rules: with included sections, defaults come from section placement; if `VAddr` is explicit, `PAddr` defaults to the same value unless separately overridden.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-align.yaml`
- Purpose: covers `p_align` computation.
- Rules: explicit `Align` wins; otherwise yaml2obj infers alignment from the maximum `AddressAlign` of sections spanned by the segment.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-nobits.yaml`
- Purpose: tests when `SHT_NOBITS` sections contribute to segment file size.
- Study notes: a `NOBITS` region gets file space only if some later non-`NOBITS` chunk in the same segment forces it; fills count as such chunks, behavior is per-segment, and trailing `NOBITS` in a span need not allocate file bytes.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-size-offset.yaml`
- Purpose: covers explicit `ProgramHeaders.Offset`, `FileSize`, and `MemSize`, plus default derivation from included sections.
- Risks: explicit `Offset` for a segment with sections must be `<=` the minimum contained section offset, `ShOffset` does not participate in that validation, and `NOBITS` sections affect mem/file span calculations in segment-specific ways.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header.yaml`
- Purpose: general segment-construction test for `ProgramHeaders`, including PT_LOAD and GNU-specific segment types.
- Important rules: `FirstSec`/`LastSec` must be supplied together, missing or reversed section/fill ranges error, empty segments are allowed, and spans include all sections and fills between the endpoints in YAML order.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec-entry-size.yaml`
- Purpose: checks default `sh_entsize` for relocation section kinds (`RELA`, `REL`, `RELR`) by class, and explicit overrides including `CREL`.
- Integration role: this is pure section-header ABI coverage for relocation tables.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec-info.yaml`
- Purpose: validates `Info` on relocation sections as either an arbitrary numeric value or a named target section.
- Risks: unknown named `Info` targets accumulate diagnostics across sections.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec.yaml`
- Purpose: generic raw relocation-section payload handling through `Content`, `Size`, or structured `Relocations`.
- Rules: `Relocations` cannot mix with `Content`/`Size`, size/content padding rules match ordinary sections, and omitting all three yields an empty relocation section.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-addend.yaml`
- Purpose: documents accepted relocation addend syntax and numeric ranges for ELF64 and ELF32 `SHT_RELA`.
- Important details: decimal negatives are accepted down to signed minimum, positive values are accepted up to unsigned maximum, negative hex is rejected, and invalid/out-of-range tokens fail parse before emission.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-crel.yaml`
- Purpose: validates `SHT_CREL` emission and consumer decoding for varied relocation types, symbols, and signed/large addends.
- Study note: the second document captures a max-size accounting edge case for compressed relocation encoding, where conservative headroom for the final SLEB128 byte affects `--max-size` acceptance.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-explicit-symbol-index.yaml`
- Purpose: proves a relocation’s `Symbol` can be given directly as a numeric symbol-table index.
- Integration role: uses a hex dump because standard readers reject invalid indices, so this file is about raw relocation record encoding rather than semantic validity.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-implicit-symbol-index.yaml`
- Purpose: shows omitted relocation `Symbol` defaults to symbol index `0`.
- Risk: yaml2obj does not reject relocation types that semantically “should” reference a nonzero symbol, so malformed but encodable relocations are permitted.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-missing-symbol.yaml`
- Purpose: negative coverage for relocation symbol lookup in both `SHT_RELA` and `SHT_CREL`.
- Study note: the important behavior is multi-error accumulation for multiple bad relocation entries in one section.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-type.yaml`
- Purpose: verifies relocation `Type` accepts arbitrary numeric values and maps them to machine-specific names only when `e_machine` is recognized.
- Integration role: big-endian emission is used here, so the file simultaneously covers raw relocation-type encoding and machine-dependent symbolic decoding.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relr-section.yaml`
- Purpose: comprehensive `SHT_RELR` coverage for 32/64-bit endianness-dependent entry serialization, custom `EntSize`, raw `Content`/`Size`, and structured `Entries`.
- Rules: 32-bit objects reject 64-bit-sized entry values, `Entries` cannot mix with `Content`/`Size`, default `EntrySize` is class-based, and empty RELR sections are valid.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/retain-section.yaml`
- Purpose: tests OSABI-dependent retain flags: GNU `SHF_GNU_RETAIN` and Solaris `SHF_SUNW_NODISCARD`.
- Risks: the flag names are not interchangeable across OSABIs, so wrong combinations fail at flag-value validation rather than later in layout.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-address-assign.yaml`
- Purpose: documents automatic `sh_addr` assignment for allocatable sections in `ET_EXEC`/`ET_DYN`, including gaps from `Fill` and effects of explicit addresses and alignment.
- Important rules: `ET_REL` does not auto-assign addresses unless explicitly requested, `ShSize` does not influence VA assignment, and implicit `.dynsym`/`.dynstr` creation participates in the address space.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-headers-exclude.yaml`
- Purpose: covers `SectionHeaderTable.Excluded`, which removes chosen sections from the section header table and from `.shstrtab`.
- Risks/integration: excluded sections cannot be explicit link/info/member/symbol targets, implicit links to excluded `.strtab`/`.symtab`/`.dynsym`-style sections fall back to `0`, exclude-all is supported, `.shstrtab` exclusion forces `e_shstrndx=0`, and `Excluded` is incompatible with `NoHeaders`.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-headers.yaml`
- Purpose: broad coverage for explicit `SectionHeaderTable` ordering, placement via `Offset`, middle-of-file insertion, and `NoHeaders` mode.
- Important details: reordering changes section indices seen by symbols/links, fills cannot appear in the header description, every real section must be either listed or excluded, multiple `SectionHeaderTable` chunks are rejected, and `NoHeaders: true` suppresses both header bytes and implicit `.shstrtab` emission.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-link.yaml`
- Purpose: generic `Link` field handling plus `SHT_GROUP` defaults.
- Rules: named `Link` targets must exist, `SHT_GROUP` defaults to `.symtab` if present and `0` otherwise, and arbitrary numeric link values are allowed.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-offset.yaml`
- Purpose: demonstrates `Offset` as a real file-layout control distinct from `AddressAlign`, and shows its interaction with `ShOffset`.
- Risks: `Offset` cannot go backward, it affects subsequent section placement and section-header-table position, while `ShOffset` only changes reported metadata.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-ordering.yaml`
- Purpose: regression that explicitly listed implicit sections keep the user-specified order inside `Sections`.
- Integration role: this isolates ordering semantics from other implicit-section defaults.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-size-content.yaml`
- Purpose: baseline `Content`/`Size` semantics for ordinary `SHT_PROGBITS` sections.
- Rules: content larger than size is an error, equal size is accepted, larger size zero-pads, size-only emits zeroes, no keys emits an empty section, and the final document also checks YAML error-location reporting.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-type.yaml`
- Purpose: validates section `Type` parsing from named enums, machine-specific named enums, and raw numeric values.
- Risk: unknown strings are not treated as symbolic pass-through; they fail numeric parsing.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-unnamed.yaml`
- Purpose: shows omitted `Name` defaults to the empty string.
- Study note: this matters because unnamed non-null sections are distinct from the implicit null section even though both display with blank names.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/sh-addralign.yaml`
- Purpose: confirms `AddressAlign` affects both `sh_addralign` and actual file offset alignment.
- Integration role: this is a simple physical-layout regression ensuring placement honors alignment, not just header metadata.
