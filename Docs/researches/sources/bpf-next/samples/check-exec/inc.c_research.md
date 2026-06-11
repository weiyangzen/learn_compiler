# Research: sources/bpf-next/samples/check-exec/inc.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/check-exec/inc.c`
- Purpose: toy script interpreter used to demonstrate `SECBIT_EXEC_RESTRICT_FILE` and `SECBIT_EXEC_DENY_INTERACTIVE`.
- Key pieces: the mini-language supports `?` to read a number from stdin and `+` to increment/print it; `interpret_stream()` first invokes `execveat(..., AT_EMPTY_PATH | AT_EXECVE_CHECK)` on the script fd to ask the kernel whether execution would be allowed, then reads and interprets the script; `main()` decides whether the source is a file, stdin, or inline `-c` text and checks securebits with `prctl(PR_GET_SECUREBITS)`.
- Integration/risk/study notes: used by the `.inc` scripts and `set-exec.c`; it intentionally distinguishes file-based execution from interactive interpretation according to different securebits; it only reads 127 bytes into a fixed buffer and ignores `buffer_size` inside `interpret_buffer()`, so it is clearly a demonstrator, not a general interpreter.
