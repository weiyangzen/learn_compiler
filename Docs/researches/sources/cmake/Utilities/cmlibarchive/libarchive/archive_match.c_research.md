# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_match.c

## Purpose
Implements libarchive's `archive_match` engine for filtering entries by pathname patterns, timestamp rules, and owner identifiers. It builds an internal matcher object that front-end archive commands can populate before iterating archive entries.

## Important APIs/data structures
- `struct archive_match`: owns matcher state, embedded `struct archive`, inclusion/exclusion lists, time filter fields, red-black tree of per-path time exclusions, and owner filter tables.
- `struct match_list` / `struct match`: linked lists of pathname or owner-name patterns plus unmatched tracking state.
- `struct match_file`: per-path timestamp exclusion record stored both in a linked list and in `archive_rb` tree nodes.
- Public entry points include `archive_match_new`, `archive_match_free`, `archive_match_excluded`, `archive_match_path_excluded`, `archive_match_time_excluded`, `archive_match_owner_excluded`, `archive_match_include_*`, `archive_match_exclude_*`, and unmatched-inclusion iterators.
- `id_array`: sorted dynamic array used for UID/GID inclusion checks with binary search.

## Control flow
`archive_match_new` allocates and initializes the matcher, including linked lists, the exclusion red-black tree, and current time for date parsing. Configuration APIs append pathname patterns, owner names, owner ids, or time constraints; pattern strings are normalized to ignore a trailing slash, owner ids are inserted in sorted order, and per-path time exclusions are inserted or overwritten in the tree by pathname.

`archive_match_excluded` is the main dispatcher. It applies pathname logic first, then time logic, then owner logic depending on `setflag`. Path checks first mark matching inclusions as satisfied, then give exclusion patterns priority, then fall back to inclusion-default-exclude semantics. Time checks compare entry mtime/ctime against global newer/older bounds and optional pathname-specific exclusion records. Owner checks require every configured UID/GID/name filter to match. Pattern lists loaded from files are read through `archive_read` raw/empty handlers, split by newline or NUL, and fed back through the in-memory add functions.

## Dependencies
- Internal libarchive headers: `archive_private.h`, `archive_entry.h`, `archive_string.h`, `archive_time_private.h`, `archive_pathmatch.h`, `archive_rb.h`.
- Public/archive-core APIs: `archive_set_error`, `archive_copy_error`, `archive_read_*`, `archive_entry_*`, `archive_parse_date`.
- Platform C APIs: allocation, `strcmp`/`wcscmp`, `stat` or Windows `FindFirstFile`, `time`.

## Integration points
Used by higher-level archive read/extract/list flows that want GNU-tar-like include and exclude behavior. The pathname matcher depends on `archive_pathmatch.c`; pathname-specific time exclusions depend on the reusable red-black tree implementation in `archive_rb.c`. Date strings rely on `archive_parse_date.c`, and wide-character conversions go through `archive_mstring` and `archive_string` helpers.

## Risks
The file contains a lot of cross-platform branching for multibyte versus wide paths and for Windows versus POSIX timestamp collection, so behavior can diverge subtly. Inclusion and exclusion semantics intentionally mimic GNU tar rather than strict glob anchoring, which is easy to misunderstand. Pattern-file ingestion reuses `archive_read` and accumulates partial lines across blocks, so malformed separators or allocation failures can surface as matcher errors. The per-path exclusion tree overwrites duplicate path rules silently, which may surprise callers expecting additive behavior.

## Test/build signals
Build signals are strong because this file includes many internal headers and uses `archive_check_magic`, meaning it must compile against the core libarchive object model. Useful test signals would cover include/exclude precedence, recursive inclusion toggling, unmatched inclusion iteration, UID/GID/name filters, date parsing, per-path timestamp exclusion overwrites, and wide-character path handling on Windows.

