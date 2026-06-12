# Research: sources/gcc/gcc/ada/locales.c

## Purpose
`locales.c` provides the C side of `Ada.Locales`. It inspects the process locale and converts language/country designators into normalized ISO codes expected by the Ada runtime.

## Important APIs/data structures
- Static lookup tables `iso_639[]` and `iso_3166[]` map language and country aliases to canonical ISO forms.
- Exported entry points `c_get_language_code(char4)` and `c_get_country_code(char4)`.
- Helper routines: `str_case_equals`, `str_copy`, `str_get_last_byte`, `iso_639_1_to_639_3`, `is_iso_639_3`, `language_name_to_639_3`, and `country_name_to_3166`.
- `char4` is a fixed 4-byte buffer used to return NUL-terminated short codes.

## Control flow
Each exported routine snapshots the current locale string with `setlocale(LC_ALL, NULL)`, temporarily activates environment-based locale selection via `setlocale(LC_ALL, "")`, parses the returned locale string, writes a default fallback (`"und"` or `"ZZ"`), then overwrites it if parsing succeeds. Parsing handles language names, ISO-639-1 to ISO-639-3 conversion, direct ISO-639-3 values, and country-name to ISO-3166 conversion. `c_get_country_code` also uses `str_get_last_byte` to cope with duplicated locale strings seen on some platforms like AIX.

## Dependencies
- Standard C locale and character support from `<locale.h>` and `<ctype.h>`.
- No GNAT-specific headers; this is intentionally small and portable.

## Integration points
- Called from Ada runtime locale support to populate Ada-visible language and country codes.
- Its outputs are normalized to the Ada contract instead of exposing raw libc locale spellings.

## Risks
- `setlocale` is process-global, so these routines are not inherently thread-safe if called concurrently with other locale mutations.
- Lookup tables encode policy and historical aliases; stale mappings can produce surprising normalizations.
- Parsing relies on libc locale-string conventions and may degrade to fallback values on vendor-specific formats.

## Test/build signals
- Build signal is plain C compilation on supported targets.
- Functional signals are locale-driven tests that verify common forms like `en_US.UTF-8`, language names, country names, and duplicate `LC_ALL` payloads resolve to the documented fallback or canonical code.
