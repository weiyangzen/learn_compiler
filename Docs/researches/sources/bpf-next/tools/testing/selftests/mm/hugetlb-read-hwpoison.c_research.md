# Research: sources/bpf-next/tools/testing/selftests/mm/hugetlb-read-hwpoison.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb-read-hwpoison.c`
- Purpose: regression tests for reading hugetlb file mappings normally and after `MADV_HWPOISON`, including seek-then-read behavior.
- Important symbols/config: chunked file initialization via `setup_filemap()`; validators `read_hugepage_filemap()` and `seek_read_hugepage_filemap()` check how much data remains readable after poisoning a base page inside a hugepage.
- Dependencies: hugetlb memfd (`MFD_HUGETLB`), `fstatfs()` against `HUGETLBFS_MAGIC`, `madvise(..., MADV_HWPOISON)`.
- Integration role: checks user-visible read semantics for hwpoisoned hugetlb-backed files.
- Risks: `MADV_HWPOISON` needs privilege/support; expectations are sensitive to hugepage layout assumptions described in comments.
- Study notes: the test is really about file `read()` truncation/termination behavior when one subpage inside a huge folio is poisoned.
