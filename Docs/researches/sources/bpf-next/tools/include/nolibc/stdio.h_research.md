# Research: sources/bpf-next/tools/include/nolibc/stdio.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/stdio.h`
Purpose: substantial stdio subset for nolibc, including fake `FILE`, basic I/O, formatted print/scan, and buffer-less behavior.

Important symbols/configuration: `FILE` as encoded fd pointer, `stdin/stdout/stderr`, `fopen/fdopen/fileno`, byte/block I/O, `printf` family, `snprintf` family, `sscanf`, `perror`, `strerror_r`. Core formatter is `__nolibc_printf()` with callback backends.

Dependencies/integration: depends on nearly all of nolibc (`errno`, `fcntl`, `sys`, `stdarg`, `stdlib`, `string`, `compiler`). Used by higher headers like `err.h` and `getopt.h`.

Risks/study notes: no buffering, no floating-point formatting, limited scanf support, `%X` intentionally behaves like lowercase `%x`, and `FILE*` is not a real object. The internal formatter is one of the largest/most integration-heavy components in this subset.
