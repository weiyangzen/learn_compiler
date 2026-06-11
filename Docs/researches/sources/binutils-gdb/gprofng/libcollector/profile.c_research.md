# Research: sources/binutils-gdb/gprofng/libcollector/profile.c

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/profile.c`
- Purpose: collector module for timer-based clock profiling. It registers itself, publishes packet metadata, configures the shared interval timer, and writes a sample packet on each profiling signal.
- Important symbols: `module_interface`, `collector_interface`, `prof_mode`, `prof_hndl`, `prof_key`, and `ClockPacket` with fields for LWP/thread IDs, CPU, timestamp, frame info, microstate, and tick count.
- Dependencies/configuration: constructor `init_module()` finds `__collector_register_module`; `open_experiment()` parses collector params for a `p:` entry, calls `__collector_ext_itimer_set()`, and logs profile schema. Sampling uses `collector_interface->getFrameInfo()` and `writeDataPacket()`.
- Integration role: this is a pluggable collector module, activated by experiment parameters and driven at runtime by `__collector_ext_profile_handler()`.
- Risks: profiling is gated only by `prof_mode` plus a TSD reentrance guard; null `ucontext_t` falls back to `getcontext()` and a synthetic function marker, which keeps sampling alive but may degrade attribution quality; interval rounding is tolerated and only logged.
- Study notes: `CHCK_REENTRANCE` uses module-owned TSD to suppress recursive handler work; the XML packet description in `open_experiment()` is the on-disk contract for consumers of `SP_PROFILE_FILE`.
