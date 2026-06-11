# Research: sources/binutils-gdb/gprofng/libcollector/heaptrace.c

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/heaptrace.c`
Purpose: Heap-allocation tracing module that interposes allocation APIs, records events, and registers itself with the collector module framework.

Important symbols/configuration:
- Packet schema:
  - `Heap_packet` with `Common_packet`, `Heap_type`, size, new/old addresses.
- Module wiring:
  - `module_interface` with `open_experiment`, `start/stop_data_collection`, `close_experiment`, `detach_experiment`.
  - registration in `__collector_module_init()`.
- Runtime state:
  - `collector_interface`
  - `heap_mode`
  - `start_range`, `end_range`
  - `heap_hndl`
  - thread-local `reentrance`
- Interposed allocators:
  - `malloc`, `free`, `realloc`, `memalign`, `calloc`, `valloc`
  - Java hook `__collector_heap_record`
- Real function resolution:
  - `init_heap_intf()` via `dlsym(RTLD_NEXT/RTLD_DEFAULT)`
  - `__libc_malloc/free/realloc` Linux startup fallback.

Dependencies:
- Collector interfaces for registration, frame unwinding, packet emission, logging, params parsing.
- `data_pckts.h` for packet/enum definitions.
- Dynamic linker for interposition.

Integration role:
- Emits heap tracing data records into a collector-owned profile data file.
- Writes heap packet schema metadata into the experiment log during `open_experiment`.
- Uses `collector_interface->getFrameInfo()` to tie heap events to call stacks.

Risks:
- Interposing allocators is highly recursion-prone; code relies on `__thread reentrance` and special startup fallbacks.
- Range filter parsing is simplistic and prints directly to `stderr` (`fprintf(stderr, "Range: ...")`), which is notable for a profiling library.
- `realloc` packet populates `vaddr` but not `ovaddr`, despite struct support for previous address.
- `calloc` multiplies `size * esize` without overflow checks.

Study notes:
- Heap tracing is enabled only if params include `H:`; `H:o` means “on” without range parsing.
- Events are recorded after allocation/free with a timestamp captured before the real call for consistency.
- The module chains `__collector_module_init` to the next implementation via `dlsym(RTLD_NEXT, "__collector_module_init")`, implying stacked module initializers.
