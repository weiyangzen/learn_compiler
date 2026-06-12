# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_all.c

## Purpose
This file is the aggregate format-enablement entry point for libarchive's read side. `archive_read_support_format_all()` bulk-registers all supported archive-format bidders on a newly created read handle and deliberately optimizes bidder order for probe cost rather than alphabetic grouping.

## Important APIs and data structures
- `archive_read_support_format_all(struct archive *a)`: public helper clients call to enable "everything".
- `archive_check_magic(...)`: validates that the caller passes a read archive in `ARCHIVE_STATE_NEW`.
- `archive_clear_error(a)`: clears warnings generated while enabling individual formats.
- External registration APIs used here: `archive_read_support_format_ar`, `..._cpio`, `..._empty`, `..._lha`, `..._mtree`, `..._tar`, `..._xar`, `..._warc`, `..._7zip`, `..._cab`, `..._rar`, `..._rar5`, `..._iso9660`, `..._zip`.

There are no file-local structs. The function operates entirely through the libarchive `struct archive` handle and the side effects of downstream registration calls.

## Control flow
1. Validate the archive object and state with `archive_check_magic`.
2. Register "cheap" bidders first: formats that inspect only a small prefix and usually avoid large read-ahead or seeks.
3. Register "expensive" bidders last: formats such as 7zip, CAB, RAR, ISO9660, and especially ZIP can require large look-ahead or seeking.
4. Ignore warning return codes from individual registration calls on purpose.
5. Clear any warning state and return `ARCHIVE_OK`.

The comments explain the intent: later expensive bidders may be skipped by the core bidding machinery if an earlier bidder already wins decisively.

## Dependencies
- Internal headers: `archive_platform.h`, `archive.h`, `archive_private.h`.
- Link-time dependency on every per-format registration function named in the file.
- The read-core bid manager in libarchive, which later consumes the registered bidders.

## Integration points
- This is a convenience wrapper for client code that does not want to opt into formats one by one.
- Ordering here directly affects startup probe cost and the amount of buffered/seeked input consumed during format detection.
- The function intentionally masks partial enablement issues; callers that require a specific format are expected to enable that format directly and inspect its return code.

## Risks
- Warning suppression can hide partially unavailable functionality. If one format registration returned `ARCHIVE_WARN`, this function still returns success.
- Bidder ordering is hand-maintained. Adding a new expensive bidder in the wrong place can regress probe performance.
- The file assumes all referenced registration symbols are available in the build; missing linkage shows up at build time, not here.

## Test/build signals
- There is no format-specific conditional compilation in this file; build success depends on the broader libarchive configuration exporting all referenced support functions.
- The comments define the expected behavioral signal: "enable as much as possible" and never fail the aggregate call due to a non-fatal per-format warning.
- A useful behavioral test is that a read handle created with this helper can still detect cheap formats without paying the cost of expensive bidders unless needed.
