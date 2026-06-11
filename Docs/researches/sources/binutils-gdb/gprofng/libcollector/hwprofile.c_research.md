# Research: sources/binutils-gdb/gprofng/libcollector/hwprofile.c

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/hwprofile.c`
Purpose: Hardware-counter profiling module that configures HWC drivers, installs SIGEMT handling, and records overflow/sampling events.

Important symbols/configuration:
- Module wiring through `module_interface` and constructor-time registration `init_module()`.
- Mode/state machines:
  - `hwc_mode_t`: `HWCMODE_OFF`, `SUSPEND`, `ACTIVE`, `ABORT`
  - detach state `SD_OFF`, `SD_PENDING`, `SD_COMPLETE`
- HWC definition state:
  - `hwcdef_cnt`, `hwcdef_has_memspace`
  - `hwcdef_num_sampling_ctrdefs`, `hwcdef_num_overflow_ctrdefs`
  - `Hwcentry **hwcdef`
  - `cpcN_cpuver`
- Driver/TSD:
  - `hwcdrv_api_t *hwc_driver`
  - `hwprofile_tsd_key`, `hwprofile_tsd_sz`
- Signal handling:
  - `collector_sigemt_handler`
  - `collector_sigemt_sigaction`
  - saved `old_sigemt_handler`
- Dummy contexts:
  - `expr_dummy_uc`, `expr_out_of_range_uc`, `expr_frozen_uc`, `expr_nopc_uc`, `expr_lostcounts_uc`
  - initialized by `init_ucontexts()` for synthetic frame attribution.
- Logging/schema:
  - `hwclogwrite0()` logs packet format for `Hwcntr_packet` and optionally `MHwcntr_packet`.
  - `hwclogwrite()` logs each configured counter’s metadata.

Dependencies:
- HWC driver abstraction from `hwcdrv.h` and helper bindings like `__collector_hwcfuncs_bind_descriptor`.
- Collector signal wrappers from `dispatcher.c` (`__collector_sigaction`, `__collector_SIGDFL_handler`).
- `hwprofile.h` packet structs and arch-specific context macros.
- CollectorInterface for TSD, frame info, data record writes, and settings log.

Integration role:
- Supplies the hardware-counter backend consumed by the SIGPROF dispatcher and by per-thread setup in `dispatcher.c`.
- Records overflow samples and lost-sample events, converting driver reports into experiment packets.
- Handles fork-child detach semantics and async cleanup coordination.

Risks:
- Signal-handler path is complex and concurrency-sensitive; `nthreads_in_sighandler` exists but the visible code does not increment/decrement it here.
- `__collector_ext_hwc_check` is a stub in this file, so periodic integrity checking is presently absent in the visible implementation.
- Detach logic assumes `stop_data_collection()` runs before detach; violations are tolerated but logged as errors.
- Constructor-based registration plus dlsym guard means load ordering matters.

Study notes:
- Param parsing looks for `h:*` or `h:` segments in collector params and copies the definition string with `alloca`.
- The module distinguishes regular HWC packets from extended memory-space packets via `hwcdef_has_memspace`, but visible recording code only emits the base fields through `collector_record_counter_internal`.
- Linux-specific note: forwarded signals from debuggers are accepted when `si_code == SI_TKILL`.
