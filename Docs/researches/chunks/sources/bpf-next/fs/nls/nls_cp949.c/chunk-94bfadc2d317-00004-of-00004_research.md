## `sources/bpf-next/fs/nls/nls_cp949.c`

Purpose: this chunk contains the tail of the Linux NLS CP949/EUC-KR charset implementation. It defines large Unicode-to-CP949 lookup pages, ASCII-only case-folding tables, the conversion callbacks, and module registration metadata.

Important symbols/configuration:
- `u2c_C7` through `u2c_D7`, plus `u2c_DC`, `u2c_F9`, `u2c_FA`, `u2c_FF`: static Unicode page lookup tables. Each entry stores two output bytes for one Unicode low-byte index; `0x00, 0x00` marks unmappable characters.
- `page_uni2charset[256]`: dispatch table from Unicode high byte to the matching `u2c_*` page. Missing pages are `NULL`.
- `charset2lower[256]` / `charset2upper[256]`: bytewise case mappings. Only ASCII letters are folded; bytes `0x80`-`0xff` are identity-mapped.
- `uni2char(...)`: converts one Unicode `wchar_t` to CP949 bytes. It emits two bytes when a Unicode page table exists, emits one byte for nonzero low ASCII on page `0x00`, returns `-EINVAL` for unmappable values, and `-ENAMETOOLONG` for insufficient output capacity.
- `char2uni(...)`: converts one CP949 byte sequence to Unicode using `page_charset2uni` defined earlier in the same file. With only one input byte available, it treats that byte as Unicode directly.
- `table`: `struct nls_table` registered as charset `"cp949"` with alias `"euc-kr"`.
- `init_nls_cp949` / `exit_nls_cp949`: module lifecycle hooks using `register_nls` and `unregister_nls`.
- Module metadata declares `"NLS Korean charset (CP949, EUC-KR)"`, dual BSD/GPL license, and `MODULE_ALIAS_NLS(euc-kr)`.

Dependencies/integration:
- Integrates with the kernel NLS subsystem through `struct nls_table`.
- Depends on kernel error codes such as `-EINVAL` and `-ENAMETOOLONG`, module macros, and NLS registration APIs.
- `char2uni` depends on `page_charset2uni`, which is not visible in this chunk but is required for reverse CP949-to-Unicode lookup.

Risks:
- The lookup tables are hand/generated data; a single incorrect byte pair changes filesystem filename transcoding behavior.
- `char2uni` treats any unavailable two-byte mapping page as a one-byte character, so lead-byte validation relies heavily on `page_charset2uni` coverage.
- `boundlen == 1` in `char2uni` always returns the raw byte as Unicode, even if the byte is a CP949 lead byte; this is visible behavior to callers that provide truncated input.
- `uni2char` rejects Unicode `U+0000` because ASCII fallback requires `cl` to be nonzero and table entries of `00 00` are invalid.

Study notes:
- This file is mostly data-driven: conversion correctness comes from table completeness and dispatch table alignment.
- The two conversion directions are asymmetric in this chunk: Unicode-to-charset tables are visible here, while charset-to-Unicode tables are earlier.
- Case conversion intentionally does not attempt Korean-specific case behavior; only ASCII byte ranges are affected.
- For compiler/build study, this is a good example of large `static const` data placed in the object/module plus small callback functions wired into a runtime registry.
