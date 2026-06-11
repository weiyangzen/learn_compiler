# Research: sources/babeltrace/src/cpp-common/bt2c/unicode-conv.cpp

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/unicode-conv.cpp`
Purpose: implements `bt2c::UnicodeConv`, a small UTF-16/UTF-32 to UTF-8 adapter around GLib `g_iconv`.

Important symbols/configuration: `invalidGIConv` uses `reinterpret_cast<GIConv>(-1)` as the sentinel; `_justDoIt()` lazily opens one converter per source encoding, resizes `_mBuf` to a safe upper bound (`codepoints * 4`), runs `g_iconv`, and returns a `ConstBytes` view into the internal buffer. Destructor closes any opened descriptors with `tryCloseGIConv()`.

Dependencies: GLib `g_iconv_open/g_iconv/g_iconv_close`, `common/assert.h` for `BT_ASSERT`, `cpp-common/bt2/exc.hpp` plus logging macros for throwing `bt2::Error`, and local aliases/logger types from the header.

Integration role: this is a reusable low-level conversion utility for libbabeltrace2 code that needs UTF-8 output while participating in the project’s logging/error-cause stack.

Risks: returned bytes alias `_mBuf`, so any subsequent conversion invalidates prior results; the class is not thread-safe; successful conversion assumes `g_iconv` consumes all input and asserts that in debug builds; zero-length / malformed / incomplete input paths rely entirely on `g_iconv` error behavior.

Study notes: conversion descriptors are cached, so repeated calls avoid reopen cost; all four public entrypoints are thin wrappers selecting encoding name and code-unit size.
