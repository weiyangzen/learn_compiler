## `sources/bpf-next/kernel/debug/kdb/kdb_debugger.c`
- Purpose: bridge KDB’s command loop to KGDB’s trap/exception machinery. It exports `kdb_poll_funcs` and `kdb_poll_idx` so console input backends can be shared with the debugger core.
- Important symbols: `kdb_common_init_state()`/`kdb_common_deinit_state()` sync `kdb_initial_cpu`, `kdb_current_task`, and `kdb_current_regs` from `kgdb_info`; `kdb_stub()` is the main entrypoint that classifies the stop reason, strips/reinstalls breakpoints, runs `kdb_main_loop()`, and returns KGDB resume codes via `gdbstub_state()`.
- Dependencies/integration: tightly coupled to `kgdb_state`, `kgdb_info`, `kdb_breakpoints`, `dbg_io_get_char`, and KDB global state flags from `kdb_private.h`; also consults NMI state, `instruction_pointer()`, and arch PC helpers.
- Risks/study notes: heavily stateful and flag-driven (`REENTRY`, `SSBPT`, `DOING_SS`, `CATASTROPHIC`); behavior changes on oops/NMI/CPU-switch paths, so this file is the best place to trace debugger session lifecycle and KDB<->KGDB handoff.

## `sources/bpf-next/kernel/debug/kdb/kdb_io.c`
- Purpose: architecture-independent KDB console input/output, including line editing, pager behavior, grep-style filtering, and the transition from KDB text mode into KGDB remote protocol mode.
- Important symbols: `kdb_getchar()` polls `kdb_poll_funcs[]` and decodes VT100 escape sequences; `kdb_read()` implements the command-line editor plus kallsyms tab completion; `vkdb_printf()` serializes output via `kdb_printf_cpu`, writes to debugger I/O plus registered consoles, handles pager prompts, and emulates `| grep`.
- Dependencies/integration: uses `dbg_io_ops`, `kdb_gdb_state_pass()`, `kallsyms_symbol_complete()`/`kallsyms_symbol_next()`, console SRCU iteration, nbcon atomic writes, and many KDB globals such as `kdb_prompt_str`, `kdb_nextline`, `kdb_grepping_flag`, and `KDB_STATE(KGDB_TRANS)`.
- Risks/study notes: static shared buffers (`kdb_buffer`, `tmpbuffer`) and global grep/pager state make this non-reentrant by design; output assumes other CPUs are stopped and console drivers tolerate reentrancy under `oops_in_progress`; input is polling/busy-wait based because interrupts/timers may be unavailable.

## `sources/bpf-next/kernel/debug/kdb/kdb_keyboard.c`
- Purpose: low-level i8042 keyboard polling backend for KDB on PC-style hardware.
- Important symbols: `kdb_get_kbd_char()` reads scan codes from `0x64/0x60`, tracks shift/caps/ctrl state, maps arrow/home/end/tab/delete to control characters expected by KDB, and translates via `plain_map`/`key_maps`; `kdb_kbd_cleanup_state()` swallows deferred ENTER break codes before leaving KDB.
- Dependencies/integration: depends on raw port I/O (`inb`), VT keyboard tables, KDB flags `NO_I8042`/`NO_VT_CONSOLE`, and `kdb_printf()` for unexpected state reporting.
- Risks/study notes: very hardware-specific; cleanup path spins until expected break code arrives, so it is a best-effort escape hatch for leaked ENTER events rather than a generic input layer.

## `sources/bpf-next/kernel/debug/kdb/kdb_main.c`
- Purpose: main KDB command processor and session loop. It owns command registration, environment variables, command parsing, session prompts/history, CPU/task switching, and most built-in debugger commands.
- Important symbols/configuration: `kdb_cmd_enabled` is a module parameter filtered by `kdb_check_for_lockdown()`; `__env[]` seeds runtime vars like `PROMPT`, `MOREPROMPT`, `RADIX`, `MDCOUNT`, `DTABCOUNT`, `BYTESPERWORD`; `kdb_parse()` tokenizes and dispatches commands; `kdb_local()` runs the REPL; `kdb_main_loop()` arbitrates multi-CPU debugger control.
- Dependencies/integration: uses `kgdb_info`, task/process iteration, kallsyms lookups, security lockdown APIs, sysrq, kmsg dump, proc/task metadata, and exports registration helpers `kdb_register()` / `kdb_unregister()` for other modules.
- Risks/study notes: command parsing is in-place and buffer-limited (`CMD_BUFLEN`, `MAXARGC`); many static globals make behavior session-stateful; built-ins like `md/mm/go/rm/cpu/pid/kill/per_cpu` are useful entry points for understanding permission flags (`KDB_ENABLE_*`) and how read/write/flow-control operations are gated.

## `sources/bpf-next/kernel/debug/kdb/kdb_private.h`
- Purpose: private KDB interface shared by the implementation files. It defines command return codes, debug flags, platform formatting macros, symbol-table structs, state bits, breakpoint structs, and key helper prototypes.
- Important symbols/configuration: `KDB_CMD_*` return values, `KDB_STATE_*` bitmask/macros, `kdb_symtab_t`, `kdb_bp_t`, `KDB_SP_*` printing flags, `KDB_WORD_SIZE`, and config-gated declarations under `CONFIG_KGDB_KDB` / `CONFIG_KDB_KEYBOARD`.
- Dependencies/integration: includes `linux/kgdb.h` and `../debug_core.h`; centralizes access to `kgdb_info` through `KDB_TSK()`/`KDB_TSKREGS()` and to debugger global state through `KDB_STATE_SET/CLEAR`.
- Risks/study notes: this header is effectively the internal ABI of KDB; understanding its flag layout is necessary before reading control flow in `kdb_debugger.c`, `kdb_io.c`, and `kdb_main.c`.

## `sources/bpf-next/kernel/debug/kdb/kdb_support.c`
- Purpose: shared support helpers for symbol lookup, address-safe memory access, physical memory reads, string duplication, symbol formatting, and task-state classification.
- Important symbols: `kdbgetsymval()` and `kdbnearsym()` wrap kallsyms; `kallsyms_symbol_complete()` / `kallsyms_symbol_next()` implement tab completion; `kdb_getarea_size()` / `kdb_putarea_size()` and `kdb_getword()` / `kdb_putword()` are the safe memory primitives; `kdb_task_state_char()` and `kdb_task_state()` drive `ps`/`bta` filtering.
- Dependencies/integration: relies on kallsyms walkers, `copy_from_kernel_nofault`, `copy_to_kernel_nofault`, `kmap_local_page`, and KDB suppression/state flags.
- Risks/study notes: `kdbnearsym()` and completion helpers use static name buffers, acceptable only because KDB assumes single-threaded debugger execution; bad-address reporting is intentionally suppressed after the first failure until a later successful access clears `SUPPRESS`.

## `sources/bpf-next/kernel/delayacct.c`
- Purpose: per-task delay accounting infrastructure feeding taskstats and runtime introspection.
- Important symbols/configuration: `DEFINE_STATIC_KEY_FALSE(delayacct_key)` and `delayacct_on` control fast-path enablement; `delayacct_init()` creates the `task_delay_info` slab and initializes `init_task`; `delayacct_end()` updates totals/counts/min/max/timestamps; start/end wrappers cover `blkio`, `swapin`, `freepages`, `thrashing`, `compact`, `wpcopy`, and `irq`.
- Dependencies/integration: ties into `taskstats`, `sched_info`, `task_cputime`, `local_clock()`, `ktime_get_real_ts64()`, sysctl (`kernel.task_delayacct`), and boot parameter `delayacct`.
- Risks/study notes: overflow is handled by zeroing saturated totals; `delayacct_add_tsk()` intentionally snapshots some scheduler fields without locking; callers must ensure `tsk->delays` exists before using per-task delay fields.

## `sources/bpf-next/kernel/dma.c`
- Purpose: legacy global DMA channel allocator for PC/ISA-style DMA channels plus `/proc/dma` reporting.
- Important symbols: `request_dma()` claims a channel with `xchg()` on `dma_chan_busy[].lock`; `free_dma()` releases it; channel 4 is pre-reserved as `"cascade"`; `dma_spin_lock` is exported.
- Dependencies/integration: only compiled meaningfully when `MAX_DMA_CHANNELS` exists in arch headers; `/proc/dma` is added under `CONFIG_PROC_FS`.
- Risks/study notes: extremely small state model (`lock` + `device_id`), no owner verification on free, and mainly relevant as compatibility plumbing rather than modern DMA-mapping infrastructure.

## `sources/bpf-next/kernel/dma/Kconfig`
- Purpose: configuration surface for the generic DMA subsystem.
- Important symbols/configuration: capability toggles (`HAS_DMA`, `DMA_OPS_HELPERS`, `DMA_OPS_BYPASS`, `ARCH_HAS_DMA_*`), bounce/sync features (`SWIOTLB`, `DMA_NEED_SYNC`), allocator paths (`DMA_DIRECT_REMAP`, `DMA_GLOBAL_POOL`, `ARCH_HAS_DMA_ALLOC`), contiguous allocation (`DMA_CMA`, `DMA_NUMA_CMA`, CMA sizing/alignment), safety/debugging (`DMA_API_DEBUG`, `DMA_MAP_BENCHMARK`), and restricted pools.
- Dependencies/integration: this file explains which C objects in `kernel/dma/` even exist and which arch hooks are expected.
- Risks/study notes: several paths are mutually exclusive by dependency rather than code checks; when reading `direct.c`, `coherent.c`, or `contiguous.c`, this file is the authoritative map for why certain branches are compiled in.

## `sources/bpf-next/kernel/dma/Makefile`
- Purpose: compile-time composition of DMA subsystem objects.
- Important symbols/configuration: `mapping.o` and `direct.o` come from `CONFIG_HAS_DMA`; `coherent.o`, `contiguous.o`, `debug.o`, `swiotlb.o`, `pool.o`, `remap.o`, and `map_benchmark.o` are independently gated by their feature configs.
- Dependencies/integration: links the Kconfig feature matrix to actual object inclusion.
- Study notes: useful for quickly identifying which source files can participate in a given kernel build and which code paths are generic versus optional.

## `sources/bpf-next/kernel/dma/coherent.c`
- Purpose: manage reserved coherent DMA memory pools for devices and, optionally, a global default pool.
- Important symbols: `struct dma_coherent_mem` stores remapped base, PFN/device address base, allocation bitmap, and lock; `dma_declare_coherent_memory()` / `dma_release_coherent_memory()` bind per-device pools; `dma_alloc_from_dev_coherent()`, `dma_release_from_dev_coherent()`, and `dma_mmap_from_dev_coherent()` are the allocation/free/mmap helpers; DT reserved-memory support wires `"shared-dma-pool"` into device setup.
- Dependencies/integration: uses `memremap(..., MEMREMAP_WC)`, bitmap region allocators, `phys_to_dma()`, `remap_pfn_range()`, and `struct device::dma_mem`.
- Risks/study notes: allocation is page-order based and can fragment; only one coherent pool may be attached per device; reserved-memory setup shares one `rmem->priv` pool object across devices and only detaches `dev->dma_mem` on release.

## `sources/bpf-next/kernel/dma/contiguous.c`
- Purpose: generic DMA-facing wrapper around the Contiguous Memory Allocator (CMA), including early reservation, default/NUMA/device areas, and DT-backed CMA pools.
- Important symbols/configuration: parses `cma=`, `numa_cma=`, and `cma_pernuma=` boot params; `dma_contiguous_reserve()` creates the default area; `dev_get_cma_area()`, `dma_alloc_from_contiguous()`, `dma_release_from_contiguous()`, `dma_alloc_contiguous()`, and `dma_free_contiguous()` are the runtime interfaces.
- Dependencies/integration: depends on CMA core APIs (`cma_alloc`, `cma_release`, `cma_declare_contiguous*`), memblock, NUMA, DT reserved memory, and DMA mapping code that wants large physically contiguous backing.
- Risks/study notes: allocation policy is layered and config-sensitive; single-page allocations intentionally bypass shared CMA pools; the file also maintains an area list (`dma_contiguous_areas[]`) used beyond the default-area pointer.

## `sources/bpf-next/kernel/dma/debug.c`
- Purpose: DMA-API debugging engine that tracks active mappings, validates lifecycle correctness, and exposes diagnostics through warnings and debugfs.
- Important symbols/configuration: `struct dma_debug_entry` records mapping metadata and optional stack trace; hash buckets index active mappings by DMA address; radix-tree cacheline tracking detects overlapping mappings; debugfs exports `disabled`, `error_count`, filter controls, and `dump`; boot params `dma_debug=`, `dma_debug_entries=`, and `dma_debug_driver=` alter behavior.
- Dependencies/integration: hooks into device/bus core notifiers, debugfs, stacktrace, scatterlist helpers, SWIOTLB, and low-level DMA map/unmap call sites via functions declared in `debug.h`.
- Risks/study notes: some counters/controls are deliberately racy; the subsystem can globally disable itself on allocation failure or cacheline tracker ENOMEM; overlap detection is best-effort and explicitly compensates for repeated identical mappings without IOMMU isolation.

## `sources/bpf-next/kernel/dma/debug.h`
- Purpose: internal header exposing DMA debug hook entry points and providing no-op stubs when debugging is disabled.
- Important symbols/configuration: declarations for map/unmap/sync/allocation hooks over physical, scatter-gather, coherent, and page-based DMA paths under `CONFIG_DMA_API_DEBUG`; inline empty fallbacks otherwise.
- Dependencies/integration: lets the rest of the DMA subsystem call instrumentation uniformly without local ifdefs.
- Study notes: this header is the quickest summary of which DMA events the debug layer observes.

## `sources/bpf-next/kernel/dma/direct.c`
- Purpose: core “direct DMA” backend for devices that map RAM without an IOMMU.
- Important symbols/configuration: `zone_dma_limit` defines default low-DMA reachability; `dma_direct_alloc()` / `dma_direct_free()` implement coherent allocations with SWIOTLB, CMA, global coherent pools, uncached remapping, and memory-encryption handling; `dma_direct_map_sg()` / `dma_direct_unmap_sg()` cover SG mapping including PCI P2PDMA; `dma_direct_supported()`, `dma_direct_all_ram_mapped()`, and `dma_direct_set_offset()` are capability/topology helpers.
- Dependencies/integration: deep coupling to SWIOTLB, CMA, arch cache-maintenance hooks, memory encryption, vmalloc/remap helpers, PCI P2PDMA, DMA masks, and device DMA range maps.
- Risks/study notes: behavior is highly config- and arch-dependent; several paths intentionally fall back between CMA, buddy, pools, and bounce buffers; encryption/remap failure paths deserve careful tracing because some failures leak memory rather than risk re-encryption corruption.

## `sources/bpf-next/kernel/dma/direct.h`
- Purpose: inline fast-path helpers and prototypes for the direct DMA backend.
- Important symbols: `dma_direct_map_phys()` is the central addressability/bounce/sync helper; `dma_direct_unmap_phys()` mirrors it; inline single-buffer sync helpers call SWIOTLB and arch cache ops; SG sync/unmap helpers are conditionally declared based on config.
- Dependencies/integration: includes `linux/dma-direct.h`, `linux/memremap.h`, and SWIOTLB/arch DMA hooks indirectly; consumed by direct-DMA callers and the mapping core.
- Study notes: good file to study first if the goal is understanding the semantics of “direct map/unmap” before reading the larger control flow in `direct.c`.

## `sources/bpf-next/kernel/dma/dummy.c`
- Purpose: sentinel `dma_map_ops` implementation that always fails DMA operations.
- Important symbols: `dma_dummy_ops` returns `DMA_MAPPING_ERROR`, `-EINVAL`, or `-ENXIO`; unmap functions `WARN_ON_ONCE(true)` because a successful map should never have happened.
- Dependencies/integration: plugged in by platforms that need a non-NULL ops table but do not support usable DMA mappings.
- Risks/study notes: runtime failures are expected behavior here; WARNing unmap paths help identify logic bugs where callers assume mappings could succeed.

## `sources/bpf-next/kernel/dma/map_benchmark.c`
- Purpose: debugfs/ioctl microbenchmark driver for measuring DMA map/unmap latency on a bound device.
- Important symbols/configuration: `struct map_benchmark_data` stores parameters and aggregate stats; two mode backends implement single-buffer and scatter-gather tests; `do_map_benchmark()` spawns per-run kthreads, aggregates mean and standard deviation, and temporarily changes the device DMA mask; results are exchanged through the `DMA_MAP_BENCHMARK` ioctl defined in `uapi/linux/map_benchmark.h`.
- Dependencies/integration: uses debugfs, kthreads, PCI and platform driver registration, generic DMA API calls (`dma_map_single`, `dma_map_sg`, matching unmaps), and per-device lifetime management via `get_device()` / `put_device()`.
- Risks/study notes: benchmark results are synthetic and sensitive to scheduling/load; only one device/file instance is intended by the debugfs creation pattern; the code carefully restores the original DMA mask after a run, which is important because many drivers expect firmware/arch-provided masks.
