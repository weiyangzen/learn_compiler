# Research: sources/bpf-next/lib/ucs2_string.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/ucs2_string.c`
Purpose: UCS-2 string helpers for length, size, copy, compare, and UTF-8 conversion. It is the wide-character analogue of several byte-string utilities.

Important symbols/config: `ucs2_strnlen`, `ucs2_strlen`, `ucs2_strsize`, `ucs2_strscpy`, `ucs2_strncmp`, `ucs2_utf8size`, and `ucs2_as_utf8`. `ucs2_strscpy()` mirrors `strscpy()` semantics, including `-E2BIG` on zero size or truncation.

Dependencies/integration: depends on `<linux/ucs2_string.h>` and exports symbols for firmware/EFI/filesystem-style users that manipulate UCS-2. UTF-8 conversion is manual and limited to UCS-2 code units.

Risks/study notes: no surrogate-pair or full Unicode handling exists here; this is 16-bit UCS-2, not UTF-16-aware text processing. `ucs2_as_utf8()` returns bytes written and NUL-terminates only if space remains.
