# Research: sources/babeltrace/tests/cpp-common/test-unicode-conv.cpp

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cpp-common/test-unicode-conv.cpp`
- Purpose: verifies UTF-16/UTF-32 big-/little-endian to UTF-8 conversion and error reporting in `bt2c::UnicodeConv`.
- Key symbols/config: fixture creates `bt2c::UnicodeConv` with a no-op logger; `requireUtf8Eq()` compares raw UTF-8 bytes including terminator; success tests feed fixed encoded byte arrays; `requireThrowsWithInvalidData()` validates thrown `bt2::Error` and current-thread error-cause text from C API.
- Dependencies/integration/risks: depends on `unicode-conv.hpp`, C error APIs, and Catch2. Error tests are precise about `g_iconv()` message text and byte offsets, so implementation or libc-message changes could be visible.
