# Research: sources/bpf-next/fs/nls/nls_euc-jp.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_euc-jp.c`
Implements the `euc-jp` NLS module by translating through an underlying `cp932` table loaded at init into `p_nls`. Important symbols are the byte-classification macros for Shift-JIS/EUC-JP ranges, the `MAP_SJIS2EUC`/`MAP_EUC2SJIS` formulas, large IBM/NEC extension lookup tables, and the exported `uni2char()`/`char2uni()` callbacks in `table`. Integration is layered: kernel NLS calls land here, this module converts between EUC-JP byte sequences and CP932-compatible Shift-JIS, then delegates Unicode conversion to `p_nls`; init also reuses `charset2upper/lower` from CP932. Risks/study notes: correctness depends on table ordering and index arithmetic, especially the binary search in `euc2sjisibm_jisx0212()` and packed IBM extension maps; invalid or incomplete mappings return `-EINVAL`, upper-half UDC paths require 3-byte buffer space, and the module is tightly coupled to CP932 behavior rather than being fully standalone.
