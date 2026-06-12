# Research: sources/ccache/src/third_party/fmt/fmt/ostream.h

## Purpose

This header adds `std::ostream` integration to the vendored `fmt` library. It lets callers format types through their `operator<<` implementations, and it provides `fmt::print` / `fmt::println` overloads that target `std::ostream` rather than `FILE*` or returned strings.

## Important APIs and Data Structures

- `detail::write_buffer(std::basic_ostream<Char>&, buffer<Char>&)` is the low-level bridge that drains a `fmt` buffer into a C++ stream in chunks sized to `std::streamsize`.
- `detail::streamed_view<T>` and the `fmt::streamed(const T&)` helper wrap an arbitrary value so the formatter dispatches through `operator<<`.
- `basic_ostream_formatter<Char>` is the key formatter adapter. It derives from `formatter<basic_string_view<Char>, Char>`, renders the target value into a temporary `basic_memory_buffer`, then reuses regular string formatting rules for width/alignment.
- `formatter<detail::streamed_view<T>, Char>` forwards formatting of `streamed_view` objects to `basic_ostream_formatter`.
- `vprint(std::ostream&, string_view, format_args)`, `print(std::ostream&, format_string<T...>, T&&...)`, and `println(std::ostream&, format_string<T...>, T&&...)` are the public stream-oriented output functions.
- `detail::file_access` and `get_file(std::filebuf&)` are platform/compiler-specific hooks used on some MSVC/libstdc++ combinations to recover a `FILE*` from a stream buffer for console-aware output.

## Control Flow

1. For `fmt::streamed(value)` or formatter specializations inheriting from `basic_ostream_formatter`, the library constructs a temporary `basic_memory_buffer<Char>`, wraps it in `detail::formatbuf`, and streams the value into a `std::basic_ostream<Char>`.
2. The formatter forces `std::locale::classic()` on that stream so formatted output is unlocalized by default and remains consistent with the rest of `fmt`.
3. Once the streamed representation is captured, formatting falls back to the normal `formatter<basic_string_view<Char>, Char>` path, so width, fill, and alignment are applied as if the streamed data were a string.
4. For `fmt::print(os, ...)` and `fmt::println(os, ...)`, arguments are first formatted into a `memory_buffer` through `detail::vformat_to` or `fmt::format`.
5. `vprint` then tries to discover whether the target stream ultimately maps to a Windows console file descriptor. If it does, it flushes the stream and calls `detail::write_console(...)` for Unicode-aware console output.
6. If console-specialized output is unavailable or not applicable, `detail::write_buffer` copies the formatted bytes into the stream using `os.write(...)`.

## Dependencies

- Depends directly on `chrono.h`, which provides `detail::formatbuf` and therefore the `std::streambuf` adapter used to capture ostream output.
- Inherits the full formatting core from `format.h` transitively through `chrono.h`, including `formatter`, `memory_buffer`, `format_args`, `format_string`, and `detail::vformat_to`.
- Uses `<fstream>` and platform-specific headers such as `<io.h>` and, on libstdc++/Windows, `<ext/stdio_filebuf.h>` and `<ext/stdio_sync_filebuf.h>` to recover file handles for console detection.
- Relies on RTTI for the `dynamic_cast` paths that inspect `os.rdbuf()` when attempting to detect stream buffers backed by files.

## Integration Points

- `std.h` uses this header to implement formatter specializations for types that already support `operator<<`, such as `std::thread::id`.
- User code can opt into ostream-based formatting non-invasively by calling `fmt::streamed(value)` instead of writing a full `formatter<T>` specialization.
- Stream printing integrates with the rest of `fmt` by reusing the same format string parsing and argument formatting pipeline before the final stream write.
- Windows console support is an important integration seam: when a stream maps to a TTY-backed file descriptor, the code hands output to `detail::write_console` instead of blindly emitting raw bytes.

## Risks

- Ostream formatting is inherently slower and more allocation-heavy than native `fmt` formatter specializations because it round-trips through a temporary stream and buffer.
- The `dynamic_cast`-based `FILE*` recovery logic is implementation-specific and gated on RTTI and library internals. It can silently fall back to plain byte output if a standard library changes internal buffer types.
- `println` currently formats the full message into a temporary string via `fmt::format(fmt, ...)` and then prints `"{}\n"`, which is simple but adds an extra intermediate allocation compared with direct buffer appending.
- Streaming behavior depends on the target type’s `operator<<`, including any side effects, exception behavior, or formatting quirks. That makes output less predictable than dedicated `fmt` formatters.
- Locale is intentionally reset to `classic()` inside `basic_ostream_formatter`, which avoids ambient locale drift but may surprise callers expecting stream-localized formatting semantics.

## Test and Build Signals

- The file is guarded by `FMT_OSTREAM_H_` and compiles different code paths based on `_WIN32`, `__GLIBCXX__`, `FMT_USE_RTTI`, and `FMT_MSVC_STL_UPDATE`, so cross-platform build coverage matters.
- Successful builds should exercise both the generic stream path and, on Windows-capable environments, the console-aware branch in `vprint`.
- A basic integration signal is that `fmt::streamed(value)` compiles for types with `operator<<` and produces width/alignment behavior matching string formatting.
- Failure modes are mostly stream-related rather than parser-related in this file; meaningful tests should include large buffers, non-file-backed streams, file-backed streams, and stream insertion operators that throw or set fail bits.
