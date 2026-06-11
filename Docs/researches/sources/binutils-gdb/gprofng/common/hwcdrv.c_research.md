# Research: sources/binutils-gdb/gprofng/common/hwcdrv.c

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

## `sources/binutils-gdb/gprofng/common/hwcdrv.c`
- Purpose: Linux perf-event hardware-counter driver implementation backing gprofng’s HWC overflow profiling.
- Important symbols/config:
  - CPU-specific plug-in model via `hdrv_pcbe_api_t`, `pcbe_driver`, and included implementation files `cpuid.c`, `opteron_pcbe.c`, `core_pcbe.c`.
  - Attribute encoding tables `perfctr_sparc_attrs` and `perfctr_x64_attrs`; `perfctr_attrs_table` defaults to x86.
  - Core runtime structs: `perf_event_def_t`, `buffer_state_t`, `counter_value_state_t`, `counter_state_t`, `hdrv_pcl_ctx_t`.
  - Global state: `hdrv_pcl_state`, `hdrv_pcl_about`, `global_perf_event_def[MAX_PICS]`.
- Dependencies: system Linux APIs (`perf_event_open`, `mmap`, `fcntl`, `ioctl`, `syscall`, `SIGIO` delivery), plus `hwcdrv.h`/`hwcfuncs.h` contracts and `gethrtime()` from `gp-time.h`.
- Integration role:
  - `hwcdrv_init()` probes kernel support, validates `F_SETOWN_EX`, chooses a CPU-specific event backend, and exposes `hwcdrv_pcl_api`.
  - `hwcdrv_create_counters()` translates `Hwcentry` definitions into `perf_event_attr`.
  - `hwcdrv_start()` creates per-thread perf fds and mmapped ring buffers.
  - `hwcdrv_overflow()` parses `PERF_RECORD_SAMPLE` records on `SIGIO`, estimates multiplexing loss, optionally adapts overflow periods, and restarts counters.
- Risks:
  - Includes `.c` files directly, so compile-unit composition is intentional and tightly coupled.
  - Several comments flag unresolved issues: possible minor leak of `glb_event_def->name`, “figure out what to do on error”, dbx forwarding losing `si_fd`, old-kernel perf bugs, and restart reliability concerns.
  - `hdrv_pcl_state.hwcdef_cnt` is global while `ctr_list` is per-thread; lifecycle mistakes across thread/fork boundaries could misbehave.
  - Buffer parsing is manual and assumes the configured sample layout exactly matches `read_sample()`.
  - `hwcdrv_assign_regnos()` is a stub returning `0`, so register-conflict handling is either deferred elsewhere or absent on Linux.
- Study notes:
  - The overflow path is the key logic: sample decoding, scaling by enabled/running time, error-flag injection, and adaptive `sample_period` doubling.
  - `init_perf_event()` bridges old raw-event encoding with newer `use_perf_event_type/type/config/config1` fields in `Hwcentry`.
  - Linux support appears focused on overflow profiling, not snapshot/sample-read APIs.
