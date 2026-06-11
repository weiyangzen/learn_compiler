## `sources/bpf-next/fs/nls/mac-greek.c`
Purpose: loadable NLS module for the `"macgreek"` codepage, providing byte↔Unicode translation for filesystem charset handling.

Important symbols/configuration: `charset2uni[256]` is the forward decode table; reverse encoding is split into sparse Unicode pages (`page00`, `page01`, `page03`, `page20`, `page21`, `page22`) indexed through `page_uni2charset[256]`. `uni2char()` and `char2uni()` are the only conversion routines exported through `table`. `charset2lower` and `charset2upper` are entirely `0xff`, so this module effectively provides no per-byte case folding data.

Dependencies/integration: depends on `<linux/nls.h>` registration hooks and plugs into the core through `register_nls()` / `unregister_nls()`. Integration surface is the `struct nls_table table` with `.charset = "macgreek"`.

Risks: reverse tables use `0x00` as “unmapped”, so U+0000 cannot be distinguished from unmapped in `uni2char()`, and `char2uni()` rejects byte `0x00` because decoded `0x0000` is treated as invalid. `boundlen` is checked only for `uni2char()`, not used in `char2uni()`. No case tables means consumers needing case-insensitive matching must rely on other logic.

Study notes: mappings are heavily Greek-specific in `page03`, with punctuation/symbol coverage in `page20`/`page21`/`page22`. The file is fully generated data plus a minimal registration wrapper.

## `sources/bpf-next/fs/nls/mac-iceland.c`
Purpose: NLS codec module for Apple `"maciceland"` encoding.

Important symbols/configuration: same generated structure as other Mac tables: `charset2uni`, sparse reverse pages (`page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, `pagef8`), `page_uni2charset`, and `table`. Notable data points are Icelandic letters (`Ð/ð`, `Þ/þ`, `Ý/ý`) and Apple private-use `U+F8FF` mapped through `pagef8`.

Dependencies/integration: standard NLS module lifecycle through `register_nls()` and `module_init/module_exit`. The codec is named `"maciceland"` in `table.charset`.

Risks: same sentinel design as neighboring files: zero means “unmapped”, so NUL cannot round-trip through the generic helpers. Case tables are all `0xff`, unlike ASCII-like modules, so byte-level case conversion is absent despite the charset containing caseful Latin letters.

Study notes: compared with `mac-roman`, this file replaces some Western/MacRoman slots with Icelandic-specific letters while keeping much of the same punctuation/symbol layout. `page25` supports `U+25CA`; `pagef8` exists only for the Apple logo mapping.

## `sources/bpf-next/fs/nls/mac-inuit.c`
Purpose: NLS module for `"macinuit"`, mainly mapping Mac Inuit bytes to Canadian Aboriginal syllabics plus a few Latin/symbol characters.

Important symbols/configuration: forward table `charset2uni` maps most upper-half bytes into `U+1400`–`U+1676` syllabic codepoints. Reverse encoding uses `page14`, `page15`, and `page16` in addition to basic punctuation pages. `charset2lower` is all `0xff`, while `charset2upper` is all `0xfe`, which is unusual relative to the other modules in this subset.

Dependencies/integration: same `struct nls_table` registration path as the other charset modules; exposed under `.charset = "macinuit"`.

Risks: identical `0x0000`/unmapped ambiguity in the helper functions. The `charset2upper` fill value differs from the common `0xff` pattern, so anyone studying case behavior should verify the core NLS convention before assuming meaning. `char2uni()` ignores `boundlen`, which is common here but still worth noting.

Study notes: this file is the clearest example of the sparse-page reverse lookup design being used for non-Latin blocks. There is effectively no visible case-folding support for the syllabics; the module is mostly pure transliteration data plus registration glue.

## `sources/bpf-next/fs/nls/mac-roman.c`
Purpose: canonical Mac Roman NLS codec module for `"macroman"`.

Important symbols/configuration: generated data tables follow the standard pattern, but this file has broader Unicode coverage than some siblings: `page25` for `U+25CA`, `pagef8` for Apple logo `U+F8FF`, and `pagefb` for ligatures `U+FB01`/`U+FB02`. `charset2uni` includes many punctuation/math symbols and common Western European letters.

Dependencies/integration: registered as `"macroman"` via the NLS core APIs. Consumers obtain it through `load_nls("macroman")` in the base layer.

Risks: same unmapped/NUL ambiguity in both directions. Case tables are all `0xff`, so there is no byte-level case conversion metadata even though the charset is Latin-heavy. Exact generated mappings also mean no normalization or compatibility fallback beyond the listed codepoints.

Study notes: this is a useful reference table because several other Mac variants are small modifications of Mac Roman. The presence of `pagefb` shows the reverse-page design can reach into high Unicode blocks when needed.

## `sources/bpf-next/fs/nls/mac-romanian.c`
Purpose: Mac Romanian NLS codec module for `"macromanian"`.

Important symbols/configuration: structurally close to `mac-roman`, but `charset2uni` swaps in Romanian-specific letters: `U+0102/U+0103`, `U+0218/U+0219`, `U+021A/U+021B`. Reverse lookup uses the same family of sparse pages as Mac Roman (`page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, `pagef8`).

Dependencies/integration: standard `struct nls_table table` registered under `.charset = "macromanian"`.

Risks: same helper limitations as the other generated modules: `0x00` doubles as unmapped sentinel, and case tables are entirely `0xff`. This matters more here because Romanian text is caseful but the module does not advertise byte case transforms.

Study notes: compare `page01`/`page02` against `mac-roman`; those are where most Romanian-specific reverse mappings land. The file is otherwise boilerplate registration code around generated tables.

## `sources/bpf-next/fs/nls/mac-turkish.c`
Purpose: NLS codec for Apple `"macturkish"` encoding.

Important symbols/configuration: `charset2uni` contains Turkish-specific letters `Ğ/ğ`, `İ/ı`, `Ş/ş`, plus Apple private-use `U+F8A0` at byte `0xF5` and `U+F8FF` support through `pagef8`. Reverse pages include `page01` entries for Turkish Latin extensions and the usual punctuation/symbol pages.

Dependencies/integration: standard Linux NLS module shape; exposed as `.charset = "macturkish"`.

Risks: same NUL/unmapped ambiguity. Case tables are entirely `0xff`, which is especially notable for Turkish because locale-specific case handling around dotted/dotless I is subtle and this module provides no byte-level help. The private-use mapping `U+F8A0` deserves scrutiny if cross-platform interchange is expected.

Study notes: among the Mac variants here, this one mixes standard Unicode Latin extensions with a private-use codepoint. That makes it a good example of why “exact mappings only” can preserve vendor behavior but reduce interoperability.

## `sources/bpf-next/fs/nls/nls_ascii.c`
Purpose: minimal ASCII NLS codec module for `"ascii"`.

Important symbols/configuration: `charset2uni` and `page00` only cover 7-bit ASCII (`0x00`–`0x7f`); `page_uni2charset` contains just `page00`. Unlike the Mac modules, `charset2lower` and `charset2upper` are populated for ASCII letter folding (`A-Z`↔`a-z`).

Dependencies/integration: standard NLS table registration under `.charset = "ascii"`.

Risks: byte values `0x80`–`0xff` are not represented in `charset2uni`, so decoding them indexes past the visible initializer and yields zero-filled entries; `char2uni()` will reject them as invalid, which is correct but relies on C zero-initialization. `char2uni()` also rejects byte `0x00` because decoded NUL is treated as invalid by the common helper pattern.

Study notes: this is the smallest self-contained example of the generated table scheme. It is also a good contrast with `nls_base.c`’s built-in `"default"` table, which is byte-identity for all 256 values rather than strict ASCII.

## `sources/bpf-next/fs/nls/nls_base.c`
Purpose: core NLS infrastructure: UTF-8/UTF-16 helpers, runtime registration/lookup of charset tables, and a built-in `"default"` single-byte table.

Important symbols/configuration: `utf8_table[]` drives `utf8_to_utf32()` and `utf32_to_utf8()`. `utf8s_to_utf16s()` and `utf16s_to_utf8s()` handle surrogate pairs via `PLANE_SIZE`, `SURROGATE_*` constants, and endian-aware `put_utf16()` / `get_utf16()`. NLS registry state is `tables`, seeded with `default_table`, protected by `nls_lock`. Registration path is `__register_nls()` / `unregister_nls()`, lookup path is `find_nls()` + `load_nls()` using `try_then_request_module(..., "nls_%s", charset)`. `load_nls_default()` uses `CONFIG_NLS_DEFAULT`.

Dependencies/integration: depends on module refcounting (`try_module_get`, `module_put`), kernel module autoloading (`try_then_request_module`), and spinlocks. All charset modules in this subset integrate here through `register_nls()` and are later discoverable by name or alias.

Risks: UTF-8 decoder still carries 5-byte and 6-byte sequence descriptors even though valid Unicode stops at 4-byte UTF-8; the code rejects values above `UNICODE_MAX`, but the broader table is legacy-looking and worth reviewing. `utf16s_to_utf8s()` silently skips malformed surrogate cases instead of hard-failing, which is permissive behavior callers must understand. Registry lookup compares `charset` and `alias` strings under the spinlock and takes module references there; misuse outside this API could race.

Study notes: the built-in `"default"` table is an identity mapping for all 256 bytes, with ASCII-only case folding over `A-Z`/`a-z`. This file is the architectural anchor for every single-byte NLS module shown here.

## `sources/bpf-next/fs/nls/nls_cp1250.c`
Purpose: Windows Central European/Slavic codepage module for `"cp1250"`.

Important symbols/configuration: `charset2uni` maps CP1250 bytes to Latin Extended-A letters and Windows punctuation. Reverse lookup is split across `page00`, `page01`, `page02`, `page20`, and `page21`. `charset2lower` / `charset2upper` are populated, so this module supports byte-level case transforms for many Latin letters beyond ASCII.

Dependencies/integration: standard NLS registration module; visible to the base layer under charset name `"cp1250"`.

Risks: exact reverse mapping means only codepoints explicitly present in sparse pages encode back; compatibility characters outside those pages fail with `-EINVAL`. As in the other generators, `char2uni()` treats decoded `0x0000` as invalid. The case tables are hand-generated data-heavy surfaces and a likely source of subtle regressions if regenerated incorrectly.

Study notes: this file is a good example of a nontrivial single-byte charset with real case-folding support, unlike the Mac files here. Reviewing `page01` and `page02` shows how most Latin Extended-A/B letters are packed into sparse high-byte tables.

## `sources/bpf-next/fs/nls/nls_cp1251.c`
Purpose: Windows Cyrillic codepage module for `"cp1251"`.

Important symbols/configuration: `charset2uni` maps the upper half mostly into Cyrillic `U+0400`–`U+045F`, with punctuation and symbols in the Windows-defined slots. Reverse pages are `page00`, `page04`, `page20`, and `page21`. `charset2lower` / `charset2upper` are filled for Cyrillic and related letters, providing byte-level case conversion.

Dependencies/integration: registered through the generic NLS core under charset `"cp1251"`.

Risks: `page00`’s visible initializer contains repeated `0xbb` in many upper-half entries; because only the prompt content can be used, this looks unusual and is worth double-checking against authoritative generated sources before trusting the reverse map as shown. As elsewhere, unmapped is encoded as zero and `char2uni()` rejects NUL. Case-table correctness is important because Cyrillic mappings are dense and easy to misgenerate.

Study notes: `page04` is the main reverse page because Cyrillic sits in Unicode block `0x04xx`. This file demonstrates the same sparse-page technique scaling cleanly to a mostly contiguous script block.

## `sources/bpf-next/fs/nls/nls_cp1255.c`
Purpose: Hebrew NLS module for Windows CP1255, also aliased as `"iso8859-8"`.

Important symbols/configuration: `charset2uni` covers Windows punctuation, Hebrew points/niqqud (`U+05B0` etc.), Hebrew letters (`U+05D0`–`U+05EA`), Hebrew presentation punctuation (`U+05F0`–`U+05F4`), and `U+20AA` for the shekel sign. Reverse lookup uses `page00`, `page01`, `page02`, `page05`, `page20`, and `page21`. `table.alias = "iso8859-8"` plus `MODULE_ALIAS_NLS(iso8859-8)` makes alias-based loading explicit.

Dependencies/integration: standard NLS module registration, but with extra alias integration so `load_nls("iso8859-8")` can resolve to this module.

Risks: aliasing CP1255 to ISO-8859-8 is convenient but not semantically identical for all bytes; the module exposes a combined behavior and callers need to know they are not getting a strict isolated ISO-8859-8 table. Many `charset2lower`/`charset2upper` entries in the Hebrew range are identity or zero because Hebrew has no uppercase/lowercase distinction; consumers must not assume Latin-like case semantics. Same zero-sentinel caveat applies for NUL and unmapped codepoints.

Study notes: `page05` is the core reverse page for Hebrew. This file is also the clearest example in the subset of charset aliasing being first-class in the `nls_table` and module metadata.
