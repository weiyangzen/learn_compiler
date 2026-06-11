# Research: sources/binutils-gdb/gas/input-file.c

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/input-file.c`
Purpose: OS-facing raw input reader for source files, handling file open/close, buffer reads, include-state push/pop, optional preprocessing, and multibyte warnings.

Important symbols/configuration: global `preprocess`, fixed `BUFFER_SIZE` (`32*1024`), module state `f_in`/`file_name`, saved include state struct, `input_file_open`, `input_file_give_next_buffer`, `input_file_push/pop`. Leading `#NO_APP`/`#APP` comment markers can override preprocessing.

Dependencies/integration: depends on `as.h`, `input-file.h`, `safe-ctype.h`, app preprocessor hooks (`app_push/pop`, `do_scrub_chars`), multibyte scan helpers, line-comment configuration, and assembler diagnostics.

Risks: module uses static state, so it is not reentrant/thread-safe. `input_file_open` peeks at the first line to infer APP/NO_APP behavior, which subtly depends on `line_comment_chars` and newline availability.

Study notes: this layer deliberately only reads raw bytes/chunks; line assembly, include nesting behavior, and logical file/line tracking live in `input-scrub.c`.
