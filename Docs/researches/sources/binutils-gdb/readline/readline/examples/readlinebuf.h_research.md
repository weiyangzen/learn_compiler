# Research: sources/binutils-gdb/readline/readline/examples/readlinebuf.h

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/readlinebuf.h`
Purpose: C++ `streambuf` wrapper that sources input lines via `readline()` and optional history recording.

Important symbols/configuration:
- Class `readlinebuf : public streambuf`.
- Constructor options: `prompt` and `history`.
- Core overrides: `showmanyc`, `xsgetn`, `underflow`, `uflow`, `pbackfail`.
- Internal state: `prompt_`, `history_`, `line_`, `low_`, `high_`.

Dependencies:
- C++ iostream/streambuf headers.
- Readline/history headers and heap APIs (`malloc`, `realloc`, `free`).

Integration role:
- Adapts line-oriented Readline input into stream semantics for C++ code.

Risks:
- `xsgetn` copies from `line_` instead of `line_ + low_`, so repeated reads will reread from the start of the buffer.
- No destructor is defined, so the last allocated `line_` is leaked.
- `pbackfail` mutates storage manually and does not update streambuf get pointers because it bypasses normal buffer management.
- Uses recursion in `xsgetn`, which is simple but not ideal for long chained reads.

Study notes:
- This is a wrapper with custom buffering logic, not a standard `setg`/`eback` implementation.
- The bug in `xsgetn` is the first thing to verify if behavior seems wrong.
