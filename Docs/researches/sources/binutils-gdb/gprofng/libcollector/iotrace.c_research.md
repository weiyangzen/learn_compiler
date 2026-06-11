# Research: sources/binutils-gdb/gprofng/libcollector/iotrace.c

Source group: `group-000461-13243264c652`
Grouped report: `Docs/researches/groups/group-000461-13243264c652_research.md`

## `sources/binutils-gdb/gprofng/libcollector/iotrace.c`
- Purpose: LD-preload/interposition module for gprofng I/O tracing. It registers `module_interface`, initializes libc symbol trampolines via `dlsym`/`dlvsym`, and emits `IOTrace_packet` records for file/socket/open/read/write/seek/metadata operations.
- Important symbols/configuration:
  - `IOTrace_packet` extends `Common_packet` with `iotype`, `fd`, `nbyte`, `requested`, `ofd`, `fstype`, and inline filename storage via trailing `fname`.
  - Reentrancy control is central: `CHCK_REENTRANCE`, `RECHCK_REENTRANCE`, `PUSH_REENTRANCE`, `POP_REENTRANCE` use thread-specific state from `collector_interface->createKey/getKey`.
  - `open_experiment()` enables tracing only if collector params contain `i:` and logs packet schema metadata (`<profpckt kind="...">`).
  - `init_io_intf()` resolves many libc entry points, including versioned GLIBC symbols such as `fopen@GLIBC_2.17`, `pread@GLIBC_2.2`, `open64@GLIBC_2.2`.
  - `write_io_packet()` is a shared helper for some write-side paths; most wrappers still hand-build packets.
- Dependencies:
  - Collector-side APIs from `collector.h`/`gp-experiment.h`: module registration, heap allocation, frame capture, record writing, logging, TSD.
  - Dynamic linker APIs `dlsym`, `dlvsym`, `RTLD_NEXT`, `RTLD_DEFAULT`.
  - Many libc/libio/syscall-level ABI details: symbol versions, `FILE*`/`fileno`, `struct iovec`, `DIR`, `dirent`, `off64_t`.
- Integration role:
  - Produces runtime I/O event streams for experiment files named by `SP_IOTRACE_FILE`.
  - Chains initialization to the next collector module via `dlsym(RTLD_NEXT, "__collector_module_init")`.
  - Annotates records with `getFrameInfo(...)` so later analysis can attribute I/O back to call stacks.
- Risks:
  - `collector_fstype()` is stubbed to `UNKNOWNFS_TYPE`, so filesystem attribution is currently absent.
  - Many wrappers allocate variable-size packets and return error-like values (`-1`, `0`, `NULL`) on allocation failure, which can perturb target behavior.
  - `collector_strncpy(&iopkt->fname, path, sz)` copies `sz` bytes, so explicit NUL termination depends on prior zero-fill rather than copy count.
  - `init_io_intf()` aborts on recursive initialization after a small threshold; this is deliberate but harsh failure behavior.
  - `fcntl()` only meaningfully traces dup-style commands; unsupported commands log an error and return `-1` in some paths.
  - Wrapper coverage is broad but manual and repetitive, so consistency bugs are plausible across variants and symbol-version shims.
- Study notes:
  - Read this as two layers: initialization/symbol binding, then per-function wrappers following a repeatable pattern: guard -> timestamp request -> call real function -> timestamp completion -> emit packet.
  - The GLIBC versioned wrapper macros (`DCL_FUNC_VER`, `SYMVER_ATTRIBUTE`) are ABI-relevant; they preserve interception across multiple exported symbol versions.
