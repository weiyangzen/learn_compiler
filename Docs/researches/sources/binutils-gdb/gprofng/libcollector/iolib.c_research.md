# Research: sources/binutils-gdb/gprofng/libcollector/iolib.c

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/iolib.c`
Purpose: Low-level experiment data/log file writer using mmap-backed block/buffer management for binary packets and sequential text output.

Important symbols/configuration:
- I/O modes:
  - `IO_BLK`: concurrent block-based packet files
  - `IO_SEQ`: sequential block-based files
  - `IO_TXT`: sequential text files
- State constants: `ST_INIT`, `ST_FREE`, `ST_BUSY`
- Capacity constants: `NCHUNKS = 64`, `NBUFS = 64`
- Text-position packing macros:
  - `CUR_BUSY`, `CUR_INDX`, `CUR_FOFF`, `CUR_MAKE`
- Core structs:
  - `Buffer` for text mappings
  - `DataHandle` for file metadata, block state, mappings, current position
- Global state:
  - `data_hndls[PROFILE_DATAHNDL_MAX]`
  - `blksz`, `log2blksz`
  - experiment size accounting `size_limit`, `cur_size`
- Public entry points:
  - `__collector_create_handle`, `__collector_delete_handle`
  - `__collector_write_record`, `__collector_write_packet`, `__collector_write_string`
  - `__collector_set_size_limit`

Dependencies:
- Collector globals and helpers such as `__collector_exp_dir_name`, `__collector_log_write`, `__collector_pause_m`, `__collector_terminate_expt`, `__collector_gethrtime`, CAS primitives, memory/string wrappers.
- POSIX file, mmap, pthread cancellation, signal-mask APIs.

Integration role:
- Serves as the common persistence layer for profiler modules: heap data, HWC data, logs, maps, Java class output, etc.
- Handles both packetized binary streams and serialized textual logs without central locks, relying on atomic state and mmap remapping.

Risks:
- Considerable lock-free/shared-state complexity around chunk/buffer ownership, timeouts, and handle deletion.
- Uses `MAP_FIXED` remapping; misuse or corrupted virtual addresses would be catastrophic.
- `deleteHandle()` comments admit unsynchronized access can leave blocks undeleted.
- Text writes temporarily block all signals and disable thread cancellation, which can perturb target runtime behavior.

Study notes:
- `__collector_create_handle()` infers file mode from descriptor strings like `SP_HEAPTRACE_FILE`, `SP_HWCNTR_FILE`, `SP_LOG_FILE`.
- Binary packet writing shards by `tid % nflow` to reduce contention, then uses per-flow chunk/block rotation.
- Text writing is more specialized: it treats file position as a CAS-managed packed 64-bit state and writes through mmapped rotating buffers instead of direct `write()`.
