# Research: sources/bpf-next/tools/perf/jvmti/jvmti_agent.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/jvmti/jvmti_agent.c`
Purpose: low-level writer for Java JIT metadata in perf jitdump format.

Important symbols/configuration:
- `jvmti_open()` creates a dated cache directory under `JITDUMPDIR`/`HOME`, creates `jit-<pid>.dump`, mmaps it as an executable marker, writes `struct jitheader`, and sets timestamp mode.
- `jvmti_write_code()` appends `JIT_CODE_LOAD` records with symbol name and optional code bytes; uses `flockfile` for thread-safe writes and monotonically increasing `code_generation`.
- `jvmti_write_debug_info()` writes `JIT_CODE_DEBUG_INFO` records with `(addr, line, discrim, filename)` tuples.
- `jvmti_close()` emits `JIT_CODE_CLOSE` and unmaps the marker.
- Timestamp source is selectable via `JITDUMP_USE_ARCH_TIMESTAMP`; x86 uses `rdtsc`, else `clock_gettime(perf_clk_id)`.

Dependencies:
- `../util/jitdump.h` record/layout definitions.
- `/proc/self/exe` ELF header read for `elf_mach`.
- Filesystem and mmap APIs.

Integration role:
- Utility layer called by the higher-level JVMTI agent in `libjvmti.c` to produce perf-consumable JIT metadata.

Risks:
- Error paths around `perf_open_marker_file()` / `fdopen()` do not visibly close every resource before returning.
- `code_generation` is process-global and not persisted.
- Timestamp semantics depend on env/config and architecture support.
- Filename/path generation is sensitive to environment and `PATH_MAX`.

Study notes:
- The executable mmap marker is the key perf integration trick; comments explain why `PROT_EXEC` matters.
