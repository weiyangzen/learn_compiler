# Research: sources/babeltrace/src/cpp-common/vendor/fmt/os.h

Source group: `group-000017-546d36dda67c`
Grouped report: `Docs/researches/groups/group-000017-546d36dda67c_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/os.h`
- Purpose: declarations and small inline wrappers for optional OS/file functionality on top of fmt.
- Important symbols/config:
  - Feature gates: `FMT_USE_FCNTL`, `FMT_POSIX`, `FMT_SYSTEM`, `FMT_POSIX_CALL`, `FMT_RETRY`.
  - String adapters for C APIs: `basic_cstring_view`, `cstring_view`, `wcstring_view`.
  - Windows error API: `system_category`, `vwindows_error`, `windows_error`, `report_windows_error`.
  - File abstractions: `buffered_file`, `file`, `pipe`, `ostream`, `output_file`.
  - Tunables: `detail::ostream_params`, `buffer_size`.
- Dependencies: includes `format.h`, errno/stdio/system_error, optional `fcntl.h`, optional `xlocale.h`, and platform macros from Windows/UWP headers.
- Integration role: public interface for `os.cc`. It extends fmt from string formatting into file and low-level output operations without exposing raw OS calls directly to callers.
- Risks:
  - Public behavior depends on `FMT_USE_FCNTL`; consumers may see classes disappear on unsupported targets.
  - `FMT_SYSTEM`/`FMT_POSIX_CALL` allow test-time interception; changing them changes call sites globally.
  - `file` move assignment can throw because it closes the previous fd first.
  - Windows and MinGW behavior diverge in several API paths.
- Study notes: this header is mostly API surface and portability macros. The most important thing to track is which operations are inline wrappers versus implemented in `os.cc`.
