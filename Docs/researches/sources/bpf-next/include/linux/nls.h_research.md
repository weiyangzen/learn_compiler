# Research: sources/bpf-next/include/linux/nls.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nls.h`
- Purpose: native language support charset conversion framework.
- Key symbols: `wchar_t`/`unicode_t`, `nls_table`, UTF-8/UTF-16 conversion APIs, `register_nls`, `nls_tolower/toupper`, `nls_nullsize()`.
- Dependencies/integration: used by filesystems and charset modules to convert filenames/text.
- Risks/study notes: kernel `wchar_t` is explicitly 16-bit plane-0 only here; full Unicode requires `unicode_t`.
