# Research: sources/binutils-gdb/binutils/winduni.c

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/winduni.c`
Purpose: platform-dependent Unicode/codepage support for `windres`/`windmc`. Key symbols/config: non-Windows static `codepages[]` and `languages[]`, conversion wrappers `unicode_from_codepage` / `codepage_from_unicode`, printing helpers, duplication helpers, Windows API wrappers, iconv path, and lossy fallback conversions when neither Windows APIs nor iconv are used. Integration/deps: depends on BFD/libiberty, optional `<windows.h>` or `<iconv.h>`, and shared `res_alloc`. Risks/study: behavior is host-dependent by design, fallback conversion is intentionally lossy, `unichar_len(NULL)` underflows by returning `rc_uint_type` all-ones, and failed conversion paths can encode “-1 length” in unsigned form.
