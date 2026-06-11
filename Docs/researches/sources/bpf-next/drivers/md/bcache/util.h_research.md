# Research: sources/bpf-next/drivers/md/bcache/util.h

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/bcache/util.h`
- Purpose: Shared utility header exposing debug helpers, generic heap/FIFO/array-allocator macros, parse/format helpers, time-stat and rate-limit helpers, RB-tree helpers, CRC helper, and writeback-related inline utilities.
- Important symbols/configuration: `DECLARE_HEAP` / `DECLARE_FIFO` macros implement non-locking in-memory data structures; `strtoi_h()` dispatches to sized parsers; `sysfs_print_time_stats` and related macros define time-stat sysfs ABI patterns; `struct bch_ratelimit` plus `bch_ratelimit_reset()` support pacing; `bch_crc64()` wraps `crc64_be`; `fract_exp_two()` is a pseudo-exponential helper.
- Dependencies/integration: This is a broad dependency hub for the rest of bcache, particularly sysfs, allocator/cache bookkeeping, and rate-control code.
- Risks: Macro-heavy code hides types and side effects; several helpers assume power-of-two sizes or caller discipline. The generic containers are deliberately non-locking and easy to misuse outside the intended synchronization context.
- Study notes: For understanding bcache internals, this header explains many local idioms that would otherwise look bespoke in the .c files.
