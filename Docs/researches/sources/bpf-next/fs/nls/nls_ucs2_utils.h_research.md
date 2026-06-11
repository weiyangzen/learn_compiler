# Research: sources/bpf-next/fs/nls/nls_ucs2_utils.h

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_ucs2_utils.h`
Header-only UCS-2/UTF-16-style utility layer with Windows filename special-code macros, Unicode string primitives (`UniStr*`), little-endian variants, and optional uppercase helpers (`UniToupper`, `UniStrupr`) backed by the compressed tables. Dependencies include endianness helpers, NLS types, Unicode types, and `nls_ucs2_data.h`. Integration role is reusable low-level string/case support for filesystem code, especially Windows/CIFS-like paths. Risks/study notes: the APIs operate on `wchar_t` but mix native and `__le16` representations, so endianness discipline matters; several functions mimic libc semantics but are not bounds-safe beyond their explicit parameters.
