# Research: sources/bpf-next/fs/nls/nls_cp737.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp737.c`
- Purpose: NLS module for codepage 737, focused on Greek text plus DOS box-drawing characters.
- Important symbols: dense Greek mappings in `charset2uni` (`0x80` onward), reverse tables mainly in `page03`, plus `page00/page20/page22/page25`; `charset2lower`/`charset2upper` model Greek case relations inside the codepage; `table.charset = "cp737"`.
- Dependencies/integration: same kernel NLS registration pattern as other modules; consumers resolve this module by charset name `"cp737"`.
- Risks: same U+0000 rejection path in `char2uni()`; reverse mapping is exact-only and sparse, so visually similar Greek forms not explicitly listed will fail `uni2char()`; handwritten-looking case tables are data-heavy and error-prone if regenerated incorrectly.
- Study notes: compare `page03` with `charset2lower/upper` to see how uppercase/lowercase Greek bytes are paired; unlike cp437, Greek letters occupy major parts of the single-byte range.
