# Research: sources/binutils-gdb/zlib/examples/gzlog.c

Source group: `group-000671-fd87fca09634`
Grouped report: `Docs/researches/groups/group-000671-fd87fca09634_research.md`

## `sources/binutils-gdb/zlib/examples/gzlog.c`
- Purpose: crash-recoverable append-only gzip log implementation that stores short writes uncompressed in deflate stored blocks and periodically recompresses them, while keeping the `.gz` file valid after every successful operation.
- Important symbols/configuration: operational constants `PATIENCE`, `MAX_STORE`, `TRIGGER`, `DICT`, and op codes `NO_OP`/`APPEND_OP`/`COMPRESS_OP`/`REPLACE_OP`; on-disk format constants `log_gzhead`, `log_gzext`, `log_gzbody`; state carrier `struct log`; main workflows are `log_open`, `log_append`, `log_compress`, `log_replace`, `log_recover`, `gzlog_write`, `gzlog_compress`, and `gzlog_close`.
- Dependencies: POSIX file/time APIs (`open/lseek/read/write/ftruncate/fsync/rename/stat/utimes/unlink/sleep`), libc allocation/string/time, public zlib CRC and deflate APIs, and the public wrapper declarations in `gzlog.h`.
- Integration role: this is the most system-level example in the subset, combining gzip framing knowledge, raw deflate stored-block manipulation, dictionary management, auxiliary side files, and a recovery protocol encoded in the gzip extra field.
- Risks: correctness depends on filesystem behavior assumptions explicitly stated in comments, especially “atomic” extra-field rewrites and lock-file staleness heuristics; interrupted-operation recovery is intricate; bit-offset math in `log_last()` and state reconstruction in `log_recover()` are subtle and easy to break.
- Study notes: read the large design comment first. Then map each recovery state to the code paths: `APPEND_OP -> log_append`, `COMPRESS_OP -> log_compress`, `REPLACE_OP -> log_replace`. The extra-field packing (`PULL*`/`PUT*`, `log_mark()`, `log_head()`) is the key durable-state mechanism.
