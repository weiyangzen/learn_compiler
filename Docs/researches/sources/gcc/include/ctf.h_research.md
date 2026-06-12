# Research: sources/gcc/include/ctf.h

## Purpose

This header defines the Compact C Type Format (CTF) wire layout used by `libctf`. It is both a format specification and a C ABI contract: it describes file headers, type records, version differences, string-table encodings, member layouts, and archive containers for compact type information associated with binaries.

## Important APIs/data structures

- File identity and versioning: `CTF_MAGIC`, `CTF_VERSION_1`, `CTF_VERSION_1_UPGRADED_3`, `CTF_VERSION_2`, `CTF_VERSION_3`, `CTF_VERSION`.
- Header types: `ctf_preamble_t`, `ctf_header_v2_t`, `ctf_header_t`.
- Core type records: `ctf_stype_v1_t`, `ctf_type_v1_t`, `ctf_stype_t`, `ctf_type_t`.
- Metadata entries: `ctf_lblent_t`, `ctf_varent_t`, `ctf_enum_t`, `ctf_array_v1_t`, `ctf_array_t`, `ctf_slice_t`, `ctf_member_v1_t`, `ctf_lmember_v1_t`, `ctf_member_t`, `ctf_lmember_t`.
- Archive container: `struct ctf_archive` and `ctf_archive_modent_t`.
- Bitfield and name/type helpers: `CTF_V1_INFO_*`, `CTF_V2_INFO_*`, `CTF_NAME_*`, `CTF_TYPE_INFO`, `CTF_TYPE_NAME`, `CTF_TYPE_LSIZE`, `CTF_LMEM_OFFSET`.
- Kind and encoding constants: `CTF_K_*`, `CTF_INT_*`, `CTF_FP_*`, `CTF_F_*`, `CTFA_MAGIC`.

## Control flow

Like `btf.h`, this is declarative rather than executable, but it defines a concrete parsing flow. A consumer begins at the preamble/header, validates magic and version, checks flags such as compression or index sorting, and then uses header-relative offsets to find label, object, function, variable, type, and string sections.

Once in the type section, parsing branches on record version and on `ctt_info`. Small and large type records split between `ctf_stype*` and `ctf_type*` depending on whether the size fits inline or requires the `LSIZE` sentinel path. `ctt_info` then determines kind, root/child status, and trailing payload length. Different kinds lead to different payload shapes: arrays carry a single array record, structs and unions carry member arrays, integers and floats encode flags/bitness in a packed word, and slices modify the effective bit window of another encoded type.

The format also models parent/child type relationships and archive composition. Type IDs can name either local or imported parent types, and archive records describe multiple CTF dictionaries stored together with a shared name table and CTF table. The header comments explicitly say endianness-swapping logic must stay in sync with every field layout here, so these declarations are directly coupled to low-level load/open code.

## Dependencies

- `<sys/types.h>`, `<limits.h>`, and `<stdint.h>`.
- Consumers that understand version-specific CTF semantics and, for compressed data, the associated decompression path outside this header.
- ELF-oriented environments for the documented symtab and string-table relationships, though the file also leaves room for non-ELF variable mapping.

## Integration points

- Shared boundary between raw CTF data and `libctf` open/import/manipulation code.
- String table integration is explicit: names can reference either the internal CTF string table or an external ELF string table.
- Parent/child type ID macros connect this file to import logic that stitches dictionaries together.
- Archive structures integrate with `mmap`-style zero-copy loading and multi-dictionary packaging.

## Risks

- The format is highly version-sensitive; code that assumes v2/v3 layouts without honoring v1 upgrade rules can misinterpret IDs or size boundaries.
- Every structure field must remain synchronized with endianness-swapping code elsewhere, so even small layout edits would be high risk.
- The header encodes many packed integers and sentinel-based alternate layouts; malformed data can easily cause offset, overflow, or desynchronization bugs in consumers.
- There is a duplicated `CTF_FP_ENCODING` macro definition, which is benign if identical but still a maintenance smell.
- Some kinds are marked internal-only until a later format version, so external producers that emit them prematurely may create unreadable data.

## Test/build signals

- Compile-time success confirms the declarations are self-consistent for the target compiler and headers.
- Stronger signals come from opening, swapping, and walking real CTF blobs across versions, endianness, and archive forms.
- Boundary cases worth validating include large types using `CTF_LSIZE_SENT`, large-structure member offsets using `ctf_lmember*`, and parent/child type ID translation.
- Compression and index-order flags in the header are key build/runtime signals because they determine which downstream loader paths must activate.
