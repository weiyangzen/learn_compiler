# Research: sources/babeltrace/src/cpp-common/vendor/fmt/os.cc

Source group: `group-000017-546d36dda67c`
Grouped report: `Docs/researches/groups/group-000017-546d36dda67c_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/os.cc`
- Purpose: OS-facing implementation for the optional fmt file/descriptor/Windows-error utilities declared in `os.h`.
- Important symbols/config:
  - Platform-dependent `rwresult` and `convert_rwcount`.
  - Windows-only `detail::system_message`, `detail::utf8_system_category`, `system_category()`, `vwindows_error`, `report_windows_error`.
  - `buffered_file` lifecycle: constructor, destructor, `close()`, `descriptor()`.
  - `file` lifecycle and I/O: constructor, destructor, `close()`, `size()`, `read()`, `write()`, `dup()`, `dup2()`, `fdopen()`, and Windows `open_windows_file`.
  - `pipe`, `getpagesize()`, and `ostream` buffer growth/flush ownership.
- Dependencies: `os.h` plus `<sys/stat.h>`, `<unistd.h>` or Windows headers, and the formatting/core error helpers from `format.h`.
- Integration role: bridges fmt’s pure formatting layer to OS resources. It supplies the actual file-descriptor, buffered-file, pipe, and Windows message behavior used by clients that include `fmt/os.h`.
- Risks:
  - Platform branching is dense; Windows and POSIX paths differ substantially, especially filename encoding and descriptor APIs.
  - Destructors report errors instead of throwing; callers must not expect hard failure on cleanup.
  - `FMT_RETRY` handles `EINTR` for some operations but intentionally not `close`, `dup`, `fdopen`, or `pipe`; this is deliberate and easy to break if edited casually.
  - `ostream` owns a raw heap buffer and relies on `flush()`/`delete[]` ordering.
- Study notes: pair this with `os.h`; most semantics are simple RAII wrappers around C/POSIX/Win32 calls, with fmt formatting only used for error construction and console-message conversion.
