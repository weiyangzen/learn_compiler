# Research: sources/binutils-gdb/gnulib/import/stdio-write.c

Source group: `group-000426-054907683834`
Grouped report: `Docs/researches/groups/group-000426-054907683834_research.md`

## `sources/binutils-gdb/gnulib/import/stdio-write.c`
Purpose: Windows-only replacement layer for stdio write-side functions to emulate POSIX nonblocking pipe and `SIGPIPE` semantics. Important configuration is `GNULIB_NONBLOCKING || GNULIB_SIGPIPE`; the main machinery is `CALL_WITH_SIGPIPE_EMULATION`, plus `HANDLE_ENOSPC` for rewriting pipe-buffer `ENOSPC` to `EAGAIN` and `HANDLE_ERROR_NO_DATA` for translating broken-pipe `ERROR_NO_DATA` into `SIGPIPE`/`EPIPE`. Dependencies are the same Windows CRT and Win32 APIs as the read wrapper, plus `<signal.h>`; integration role is to back `rpl_printf`/`rpl_fwrite`-style symbol interposition declared in `stdio.in.h`. Risks: emulated `SIGPIPE` depends on `raise(SIGPIPE)` and blocked/ignored signal handling, non-pipe handles are not rewritten, and the wrappers must avoid colliding with separate gnulib `printf`/`vfprintf` replacements. Study notes: the actual exported wrappers are `printf`/`fprintf`/`vprintf`/`vfprintf` when not replaced elsewhere, plus `putchar`, `fputc`, `fputs`, `puts`, and `fwrite`.
