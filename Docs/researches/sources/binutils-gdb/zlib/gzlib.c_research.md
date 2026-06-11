# Research: sources/binutils-gdb/zlib/gzlib.c

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/gzlib.c`
- Purpose: shared `gz*` support for open/seek/error/position/buffer management. Key routines are `gz_open()`, `gzopen/gzopen64/gzdopen/gzopen_w`, `gzbuffer`, `gzrewind`, `gzseek64`, `gztell64`, `gzoffset64`, `gzerror`, `gzclearerr`, `gz_error`, and `gz_intmax`.
- Dependencies/integration: built on `gzguts.h`, raw fd syscalls (`open`, `lseek`, `close`), and platform-specific wide-char / large-file paths; it initializes `gz_state` but defers actual inflate/deflate buffer allocation to read/write sides. Risks/study notes: mode parsing is permissive, path/error-string allocation failures short-circuit setup, and seek semantics differ between transparent-copy reads and compressed streams.
