# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_cmdline.c

## Purpose
`archive_cmdline.c` parses a shell-like command string into an internal argv-style structure. It is a small utility for libarchive components that need to execute external helper programs configured as command lines.

## Important APIs/Data Structures
- Private structure from the companion header: `struct archive_cmdline { char *path; char **argv; int argc; }`.
- Public internal APIs:
  `__archive_cmdline_allocate()`, `__archive_cmdline_parse()`, `__archive_cmdline_free()`.
- Internal parsing helpers:
  `extract_quotation()` handles quoted segments and backslash escapes inside quotes.
  `get_argument()` tokenizes one argument, handling whitespace, backslashes, and quoted substrings.
  `cmdline_set_path()` stores the executable path.
  `cmdline_add_arg()` appends a duplicated argument and maintains the trailing NULL.

## Control Flow
- Allocation returns a zeroed `archive_cmdline`.
- Parsing reads the first token as the full executable path, stores it in `path`, and also appends its basename as `argv[0]`.
- It then loops over the remaining command string, repeatedly tokenizing arguments and appending them until end-of-string.
- Invalid quoting produces `ARCHIVE_FAILED`; allocation failures produce `ARCHIVE_FATAL`.
- Freeing walks `argv`, releases each duplicated string, then frees the container.

## Dependencies
- Includes `archive.h`, `archive_cmdline_private.h`, `archive_string.h`, plus standard string/allocation headers.
- Uses `archive_string` as a growable temporary token buffer during parsing.

## Integration Points
- This helper exists for internal call sites that accept user/build-provided external program commands, such as program-based filters.
- The basename-to-`argv[0]` behavior means downstream process-launch code sees a conventional program name independent of the original absolute path.

## Risks
- The parser is intentionally simple and not a full shell parser: it handles spaces, backslashes, and double quotes, but not shell expansions, single quotes, or environment interpolation.
- Argument parsing assumes `/` as the path separator for deriving `argv[0]`, so Windows-style backslash paths are not specially normalized here.
- Partial allocation failure after some arguments are appended relies on later cleanup by the caller.

## Test/Build Signals
- The header allows inclusion under `__LIBARCHIVE_TEST`, suggesting this parser is intended to be unit-testable.
- Error codes are carefully differentiated between malformed input and out-of-memory conditions.
