# Research: sources/elfutils/libelf/elf-knowledge.h

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf-knowledge.h`
Purpose: internal “ELF policy” header collecting non-ABI rules and compatibility exceptions that libelf code can query while processing files.

Important symbols/configuration:
- `SECTION_STRIP_P(shdr, name, remove_comment)` encodes strip eligibility: rejects `SHF_ALLOC`, preserves `SHT_NOTE`, preserves `.gnu.warning.*`, and only strips `.comment` when explicitly allowed.
- `SH_INFO_LINK_P(Shdr)` centralizes when `sh_info` should be interpreted as a section index.
- `SH_ENTSIZE_HASH(Ehdr)` captures ABI quirks for `SHT_HASH` entry size on Alpha and 64-bit s390.
- GNU annobin/build-attribute note constants define owner prefix, note kinds, and attribute tag/type values.
- Hexagon-specific flags, special section indices, and a large relocation table extend the generic ABI definitions in `elf.h`.

Dependencies:
- Uses ELF constants/types such as `SHF_ALLOC`, `SHT_*`, `EM_*`, `EI_CLASS`, `ELFCLASS64`, so it depends on inclusion alongside ELF ABI headers.
- Uses libc string helpers in macros (`strncmp`, `strcmp`), so callers must have those declarations in scope.

Integration role:
- Shared decision table for stripping/checksum/section-interpretation logic elsewhere in libelf.
- Supplements `elf.h` with project-local knowledge not appropriate for the public ABI header.

Risks:
- Macro arguments may be evaluated multiple times; callers should avoid side effects.
- String-based strip policy is brittle if a caller passes unresolved or noncanonical section names.
- Architecture quirks are hardcoded; missing future exceptions would produce subtly wrong behavior.

Study notes:
- Treat this as “operational semantics” for libelf, not canonical ELF ABI.
- `SECTION_STRIP_P` is especially important because higher-level behavior depends on it.
