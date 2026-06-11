# Research: sources/binutils-gdb/binutils/rename.c

Source group: `group-000162-12f4bb094aea`
Grouped report: `Docs/researches/groups/group-000162-12f4bb094aea_research.md`

## `sources/binutils-gdb/binutils/rename.c`
- Purpose: fallback “smart rename” for binutils outputs that actually copies bytes into an existing destination path, preserves the destination symlink object by writing through it, optionally restores timestamps, then unlinks the source.
- Important symbols: `COPY_BUF`, `simple_copy()`, nanosecond `stat` helpers copied from gnulib, `set_times()`, `smart_rename()`.
- Dependencies: POSIX file APIs (`open/read/write/lseek/unlink`), optional `utimensat`/`utimes`/`utime`, and binutils diagnostics via `non_fatal()`/`_()`.
- Integration role: utility layer for tools that need atomic-ish output replacement while keeping target symlink semantics and some metadata.
- Risks and study notes: `smart_rename()` unlinks `from` even when `simple_copy()` fails; `preserve_dates` assumes `target_stat` is usable and passes it to `set_times()` without a null guard; `simple_copy()` opens `to` without `O_CREAT`, so callers must provide an already-existing target path.
