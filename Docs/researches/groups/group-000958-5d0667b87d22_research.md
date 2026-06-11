## `sources/bpf-next/arch/xtensa/kernel/setup.c`
- Purpose: early Xtensa architecture bring-up, boot parameter parsing, memory reservation, CPU topology registration, and reboot/poweroff helpers.
- Key symbols/config: `parse_bootparam()` walks `bp_tag_t` tags via linker-collected `.taglist`; `init_arch()` sequences `early_trap_init()`, `init_mmu()`, `kasan_early_init()`, DT parsing, and `platform_init()`; `setup_arch()` reserves kernel/initrd/vector regions and finishes paging/zones setup. `CONFIG_USE_OF`, `CONFIG_PARSE_BOOTPARAM`, `CONFIG_XIP_KERNEL`, `CONFIG_VECTORS_ADDR`, `CONFIG_SMP`, and KASAN options heavily reshape flow.
- Dependencies/integration: depends on memblock, devicetree scanning, platform hooks, linker symbols for vectors/text ranges, SMP init, and MMU/TLB helpers. `topology_init()` registers per-CPU `struct cpu`, and `/proc/cpuinfo` output is implemented here under `CONFIG_PROC_FS`.
- Risks/study notes: many reserved ranges are architecture/linker-symbol sensitive; wrong `__pa/__va` handling or boot tags can silently corrupt early boot. `cpu_reset()` contains delicate MMU-v3 temporary mapping/inline asm logic and is one of the highest-risk low-level paths in this subset.

## `sources/bpf-next/arch/xtensa/kernel/signal.c`
- Purpose: Xtensa realtime signal delivery/return, including user sigframe layout, register window flushing, and context save/restore.
- Key symbols/config: `struct rt_sigframe` embeds `siginfo`, `ucontext`, optional coprocessor state, generated `retcode`, and a small window save area. `setup_sigcontext()`/`restore_sigcontext()` serialize `pt_regs`, Xtensa optional/user/coproc regs, and preserve only safe PS bits (`PS_CALLINC_MASK`) on restore.
- Dependencies/integration: tied to Xtensa ABI details (`PS_WOE_MASK`, windowed vs call0 ABI), FDPIC handling, `start_thread()`, altstack helpers, lazy coprocessor context management, and syscall restart semantics in `do_signal()`.
- Risks/study notes: windowed-register spilling and handcrafted syscall trampoline bytes in `gen_return_code()` are ABI-fragile. `xtensa_rt_sigreturn()` trusts user frame contents after `access_ok`/copy checks; any mismatch in sigframe layout or endian encoding breaks userspace signal return.

## `sources/bpf-next/arch/xtensa/kernel/smp.c`
- Purpose: SMP CPU bring-up, hotplug, inter-processor interrupts, and global TLB/cache shootdown wrappers.
- Key symbols/config: `ipi_init()`, `boot_secondary()`, `__cpu_up()`, hotplug hooks, and `ipi_interrupt()` implement the control plane. `enum ipi_msg_type` covers reschedule/call-function/CPU-stop; `send_ipi_message()` writes platform message registers.
- Dependencies/integration: requires Xtensa SMP hardware (`S32C1I`, `MPSCORE`, `MIPISET/MIPICAUSE`, `SYSCFGID`), trap/MMU init on secondaries, scheduler APIs, and `on_each_cpu()` for TLB/cache maintenance.
- Risks/study notes: boot/hotplug handshakes rely on shared globals plus explicit barriers and cache maintenance; subtle ordering bugs are plausible. The file also centralizes flush fanout, so correctness of local cache/TLB primitives directly affects system-wide coherency.

## `sources/bpf-next/arch/xtensa/kernel/stacktrace.c`
- Purpose: kernel/user backtrace walking, generic stack walking, stack trace capture, and `return_address()` support.
- Key symbols/config: `xtensa_backtrace_user()` reconstructs call chains from register windows plus spilled stack frames; `xtensa_backtrace_kernel()` crosses from kernel exception return into user backtrace when it sees `common_exception_return`. `walk_stackframe()` is the basic kernel stack walker used by `save_stack_trace*()` and `return_address()`.
- Dependencies/integration: depends on Xtensa spill format macros (`SPILL_SLOT`, `MAKE_PC_FROM_RA`), exception frame conventions, `spill_registers()`, and optional perf/stacktrace configs.
- Risks/study notes: unwinding logic is architecture-specific and assumes stack/register window integrity. User backtrace stops on access faults or ABI mismatches, so partial traces are expected and not necessarily bugs.

## `sources/bpf-next/arch/xtensa/kernel/syscall.c`
- Purpose: syscall table definition plus a few Xtensa-specific syscall wrappers and mmap area selection logic.
- Key symbols/config: `sys_call_table[]` is generated from `asm/syscall_table.h`; `xtensa_shmat()` wraps `do_shmat()` with `SHMLBA`; `xtensa_fadvise64_64()` reorders arguments to `ksys_fadvise64_64()`. `arch_get_unmapped_area()` enforces shared-mapping color alignment under `CONFIG_MMU`.
- Dependencies/integration: generated headers come from `kernel/syscalls/Makefile` and `syscall.tbl`. `arch_get_unmapped_area()` integrates with VMA iteration and Xtensa cache aliasing rules.
- Risks/study notes: shared mapping placement is not generic Linux logic; it exists to avoid cache aliasing violations. Any syscall number/table mismatch between generated headers and assembly trampolines would be ABI-breaking.

## `sources/bpf-next/arch/xtensa/kernel/syscalls/Makefile`
- Purpose: generate Xtensa syscall-number and syscall-table headers from `syscall.tbl`.
- Key symbols/config: emits `arch/.../include/generated/uapi/asm/unistd_32.h` via `syscallhdr.sh --emit-nr` and `arch/.../include/generated/asm/syscall_table.h` via `syscalltbl.sh`.
- Dependencies/integration: `syscall.c` includes the generated kernel table header; userspace ABI headers come from the generated uapi header.
- Risks/study notes: build-time generation means table edits must keep scripts and table format aligned. The file explicitly creates output directories with `$(shell mkdir -p ...)`, so header generation is assumed during normal builds.

## `sources/bpf-next/arch/xtensa/kernel/syscalls/syscall.tbl`
- Purpose: authoritative Xtensa syscall-number mapping and dispatch entry list.
- Key symbols/config: format is `<nr> <abi> <name> <entry point>` with only `common` ABI here. Xtensa-specific entries include `xtensa_shmat`, `xtensa_fadvise64_64`, and `xtensa_rt_sigreturn`; many legacy `time32` and reserved gaps are preserved.
- Dependencies/integration: consumed by the generation scripts to produce both user-visible syscall numbers and the kernel syscall dispatch table.
- Risks/study notes: this is ABI material; renumbering or reusing reserved slots would break binaries. The table mixes historical, time32, and time64 entries, so review of compat behavior must start here.

## `sources/bpf-next/arch/xtensa/kernel/time.c`
- Purpose: clocksource/clockevent initialization around Xtensa `ccount`, timer interrupt hookup, and optional CPU-frequency calibration.
- Key symbols/config: `ccount_freq` is exported global state; `ccount_clocksource` and per-CPU `ccount_timer` implement the clocksource/event devices. `time_init()` calibrates from DT clock or `CONFIG_XTENSA_CPU_CLOCK`, registers clocksource/sched_clock, and installs IRQ handler.
- Dependencies/integration: uses OF clock APIs, platform fallback `platform_calibrate_ccount()`, local timer IRQ mapping, and the generic clocksource/clockevents framework.
- Risks/study notes: frequency setup is foundational for scheduling and delay calibration. `ccount_timer_set_next_event()` detects missed deadlines by rereading `ccount`, so edge timing issues can surface as `-ETIME`.

## `sources/bpf-next/arch/xtensa/kernel/traps.c`
- Purpose: C-side exception/interrupt dispatch setup and default handlers for illegal instruction, page fault forwarding, debug, coprocessor, NMI, and fatal trap reporting.
- Key symbols/config: `dispatch_init_table[]` maps `EXCCAUSE_*` to fast assembly handlers and/or C handlers; `trap_init()` populates per-CPU `exc_table` dispatch arrays. `die()`, `show_regs()`, `show_stack()`, and `show_trace()` are the main fatal diagnostics.
- Dependencies/integration: tightly coupled to `vectors.S`, per-CPU exception/debug tables, hw breakpoint code, coprocessor management, and page fault handler `do_page_fault()`.
- Risks/study notes: correctness depends on consistent cause numbering and fast-handler contracts. `check_div0()` recognizes `"DIV0"` bytes emitted by software division helpers, which is a non-obvious cross-file ABI between libgcc-style assembly and trap handling.

## `sources/bpf-next/arch/xtensa/kernel/vectors.S`
- Purpose: primary assembly exception vectors, double-exception logic, interrupt-level vectors, and window overflow/underflow handlers.
- Key symbols/config: `_UserExceptionVector`, `_KernelExceptionVector`, `_DoubleExceptionVector`, `_DebugInterruptVector`, `_LevelNInterruptVector`, and window handlers define the hardware entrypoints. The code uses two-level dispatch through per-CPU `exc_table`, plus `EXC_TABLE_FIXUP` for critical-section double-exception recovery.
- Dependencies/integration: linked/placed by `vmlinux.lds.S`; handler targets are initialized by `trap_init()`; stack frame layout matches `pt_regs` consumers in C.
- Risks/study notes: this is the most architecture-sensitive file in the set. Double-exception/window-overflow restart paths are especially subtle, and comments explain invariants that later C code silently depends on.

## `sources/bpf-next/arch/xtensa/kernel/vmlinux.lds.S`
- Purpose: Xtensa kernel linker script, especially vector placement/relocation and init/linker symbol definition.
- Key symbols/config: `MERGED_VECTORS` selects whether vectors are linked directly at runtime addresses or copied there using `__boot_reloc_table`. Defines section ordering, `_vecbase`, `_stext/_etext`, init/data boundaries, and optional XIP relocation entries.
- Dependencies/integration: coordinates directly with `vectors.S`, early boot relocation code, memory reservation code in `setup.c`, and many linker symbols consumed throughout the port.
- Risks/study notes: vector layout and relocation entries are ABI-critical for boot and exception handling. The script also collects `.taglist` into `__tagtable_begin/end`, which is how boot-parameter parsers self-register.

## `sources/bpf-next/arch/xtensa/kernel/xtensa_ksyms.c`
- Purpose: export a minimal set of Xtensa-specific symbols to modules.
- Key symbols/config: only `__sync_fetch_and_and_4` and `__sync_fetch_and_or_4` are defined here, and both unconditionally `BUG()`.
- Dependencies/integration: module linkers can resolve these symbols, but runtime use is intentionally fatal.
- Risks/study notes: these stubs indicate unsupported GCC atomic helper fallbacks. If a module ends up calling them, that is a build/configuration problem, not a recoverable runtime path.

## `sources/bpf-next/arch/xtensa/lib/Makefile`
- Purpose: selects Xtensa-specific library objects, mostly compiler helper routines, memcpy/memset/usercopy, checksum, and optional PCI autoconfig.
- Key symbols/config: unconditional helpers include shifts, byte swaps, division/modulus, multiplication, and user memory/string helpers; `CONFIG_ARCH_HAS_STRNCPY_FROM_USER` and `CONFIG_PCI` gate extra objects.
- Dependencies/integration: these objects back compiler-emitted helper calls and architecture hooks used by core kernel code.
- Risks/study notes: many assembly files are effectively ABI support for the toolchain; removing them can break linking even if direct references are not obvious in C.

## `sources/bpf-next/arch/xtensa/lib/ashldi3.S`
- Purpose: 64-bit arithmetic left-shift helper `__ashldi3`.
- Key symbols/config: endian-dependent aliases map high/low 32-bit halves to argument registers; shifts below 32 use `src`/`sll`, shifts >=32 move low into high and clear low.
- Dependencies/integration: compiler runtime helper exported for modules/toolchain-generated code.
- Risks/study notes: correctness hinges on Xtensa register/endianness calling convention for 64-bit values.

## `sources/bpf-next/arch/xtensa/lib/ashrdi3.S`
- Purpose: 64-bit arithmetic right-shift helper `__ashrdi3`.
- Key symbols/config: uses `ssr`, `src`, `sra`, and sign-extension for >=32-bit shifts via `srai`.
- Dependencies/integration: libgcc-style helper used when compiler cannot inline 64-bit arithmetic shifts.
- Risks/study notes: unlike logical shift, this preserves sign in the upper half; endian register mapping again matters.

## `sources/bpf-next/arch/xtensa/lib/bswapdi2.S`
- Purpose: 64-bit byte-swap helper `__bswapdi2`.
- Key symbols/config: uses `ssai 8`, `srli`, and repeated `src` to reverse byte order of each 32-bit half, then swaps halves.
- Dependencies/integration: exported compiler helper.
- Risks/study notes: compact but opaque; reading it alongside `bswapsi2.S` clarifies the repeated `src` pattern.

## `sources/bpf-next/arch/xtensa/lib/bswapsi2.S`
- Purpose: 32-bit byte-swap helper `__bswapsi2`.
- Key symbols/config: same `src`-based byte permutation technique as the 64-bit version, but only for one word.
- Dependencies/integration: emitted by compiler for `__builtin_bswap32`-style needs on unsupported cores/toolchains.
- Risks/study notes: no branches; all semantics live in Xtensa shift/source instructions.

## `sources/bpf-next/arch/xtensa/lib/checksum.S`
- Purpose: optimized IP checksum and checksum-copy routines for Xtensa.
- Key symbols/config: `csum_partial` assumes 2- or 4-byte alignment in the fast path and uses `ONES_ADD` macro for ones-complement accumulation. `csum_partial_copy_generic` combines copying with checksum and uses `.fixup` target `10:` to return zero on access faults.
- Dependencies/integration: network stack checksum hooks plus exception-table style `EX(...)` access wrappers.
- Risks/study notes: alignment assumptions are explicit; odd-byte addresses are handled but intentionally slow. Fault fixup behavior is part of the kernel’s user-access robustness contract.

## `sources/bpf-next/arch/xtensa/lib/divsi3.S`
- Purpose: signed 32-bit division helper `__divsi3`.
- Key symbols/config: uses hardware `quos` when available; otherwise software restoring division with `do_abs`, `do_nsau`, and loop unrolling support. Divide-by-zero emits `ill` followed by `"DIV0"`.
- Dependencies/integration: trap code’s `check_div0()` looks for that literal to convert illegal-instruction traps into divide-by-zero faults.
- Risks/study notes: this file and `traps.c` are tightly coupled. The software path also optimizes trivial divisors and sign handling explicitly.

## `sources/bpf-next/arch/xtensa/lib/lshrdi3.S`
- Purpose: 64-bit logical right-shift helper `__lshrdi3`.
- Key symbols/config: shifts below 32 combine halves with `src` and logical-shift the high half; shifts >=32 move high into low and zero high.
- Dependencies/integration: compiler runtime helper.
- Risks/study notes: compare with `ashrdi3.S` to separate logical vs arithmetic behavior.

## `sources/bpf-next/arch/xtensa/lib/memcopy.S`
- Purpose: architecture-optimized `memcpy` and `memmove`, including aligned, unaligned, and backward-copy overlap cases.
- Key symbols/config: `__memcpy`/`memcpy` align destination, use 16-byte unrolled loops, and exploit `__src_b` for unaligned-source word synthesis; `__memmove` reuses the same structure in reverse. Comments note IRAM/IROM special handling is still a FIXME.
- Dependencies/integration: fundamental libc-like kernel routines exported to modules; relies on Xtensa loop and source-align instructions.
- Risks/study notes: highly performance-tuned and branch-structured for common alignment cases. Overlap correctness lives only in the backward memmove half, so study the split between `.Lcommon` and `.Lmovecommon`.

## `sources/bpf-next/arch/xtensa/lib/memset.S`
- Purpose: optimized `memset`.
- Key symbols/config: expands the fill byte into a full word, aligns destination, then stores 16B/8B/4B/2B/1B chunks. `EX(10f)` guarded stores plus `.fixup` return zero on fault.
- Dependencies/integration: used broadly by the kernel and exported.
- Risks/study notes: unusual for `memset` to have fault fixup semantics; that matters if reused in contexts touching faultable mappings.

## `sources/bpf-next/arch/xtensa/lib/modsi3.S`
- Purpose: signed 32-bit remainder helper `__modsi3`.
- Key symbols/config: hardware `rems` fast path or software division-like remainder loop. Divide-by-zero again uses `ill` + `"DIV0"`.
- Dependencies/integration: same trap coupling as `divsi3.S`; includes `__nsau_data` table fallback when `XCHAL_HAVE_NSA` is absent.
- Risks/study notes: the optional lookup table is part of the no-NSA software implementation surface and should be considered ABI-relevant data.

## `sources/bpf-next/arch/xtensa/lib/mulsi3.S`
- Purpose: signed 32-bit multiply helper `__mulsi3`.
- Key symbols/config: selects among `mull`, `mul16u`, `MAC16`, or fully software multiply using add/shift and optional `addx` macros. Handles sign normalization manually in the software path.
- Dependencies/integration: compiler helper exported to modules/toolchain-generated code.
- Risks/study notes: the file is a good survey of Xtensa multiply feature variability. The software path is optimized around four bits per iteration rather than naïve bit-by-bit multiplication.

## `sources/bpf-next/arch/xtensa/lib/pci-auto.c`
- Purpose: simple PCI bus autoconfiguration library for Xtensa platforms.
- Key symbols/config: `pciauto_bus_scan()` recursively enumerates devices/bridges, sizes BARs by writing all ones, allocates from descending `pciauto_upper_iospc/memspc`, and programs bridge windows. `tuntap` not here; that is ISS networking.
- Dependencies/integration: depends on `struct pci_controller`, platform `map_irq`, and raw config-space ops. Uses static scratch `pci_dev`/`pci_bus` objects rather than the normal full PCI core enumeration path.
- Risks/study notes: allocation arithmetic relies on BAR masks being negative-sized encodings. Bridge window setup is simplistic and assumes 32-bit I/O space and a fixed prefetchable-memory reservation scheme.

## `sources/bpf-next/arch/xtensa/lib/strncpy_user.S`
- Purpose: `__strncpy_user` implementation that copies from user memory and returns copied length or `-EFAULT`.
- Key symbols/config: optimized aligned word-at-a-time copy with zero-byte detection masks; falls back to byte copy for unaligned destination. Separate `.fixup` labels return `-EFAULT` for load/store exceptions.
- Dependencies/integration: user-access helper used by generic kernel string/usercopy paths.
- Risks/study notes: return convention is nonstandard compared with libc `strncpy`; comments are the reliable contract here. Endianness-specific zero-byte masks drive the fast path.

## `sources/bpf-next/arch/xtensa/lib/strnlen_user.S`
- Purpose: `__strnlen_user` returning length including NUL terminator, or zero on fault.
- Key symbols/config: aligned 32-bit scanning with byte masks, plus odd/halfword-aligned entry handling. `.fixup` returns `0` on access error.
- Dependencies/integration: user string probing primitive for syscall argument handling and copy checks.
- Risks/study notes: the “include terminating zero” contract differs from plain `strlen`. The pointer math uses an overincrement trick (`a4 = a2 - 4`) that is easy to misread.

## `sources/bpf-next/arch/xtensa/lib/udivsi3.S`
- Purpose: unsigned 32-bit division helper `__udivsi3`.
- Key symbols/config: hardware `quou` path or software restoring division; divide-by-zero again emits illegal instruction plus `"DIV0"`.
- Dependencies/integration: toolchain helper; traps convert divide-by-zero signature to the right exception semantics.
- Risks/study notes: special-case divisor `0` and `1` early. Software path structure mirrors `divsi3.S` without sign handling.

## `sources/bpf-next/arch/xtensa/lib/umodsi3.S`
- Purpose: unsigned 32-bit remainder helper `__umodsi3`.
- Key symbols/config: hardware `remu` fast path or software subtract/shift remainder loop; divide-by-zero marker matches the rest of the arithmetic helpers.
- Dependencies/integration: compiler runtime support.
- Risks/study notes: same cross-file `DIV0` convention applies.

## `sources/bpf-next/arch/xtensa/lib/umulsidi3.S`
- Purpose: unsigned 32x32->64 multiply helper `__umulsidi3`.
- Key symbols/config: supports `muluh`, mixed `mul16/mull`, `MAC16`, or a custom helper-based software path. The no-multiply-hardware case defines an internal simplified multiply subroutine with different calling details under CALL0 ABI.
- Dependencies/integration: compiler helper for 64-bit arithmetic; extremely dependent on Xtensa ABI and feature macros.
- Risks/study notes: this is one of the more complex libgcc-replacement files because it must synthesize a 64-bit product across many hardware profiles. CALL0 vs windowed ABI differences are explicit and worth tracing carefully.

## `sources/bpf-next/arch/xtensa/lib/usercopy.S`
- Purpose: `__xtensa_copy_user`, the low-level copy-to/from-user primitive returning bytes not copied.
- Key symbols/config: mirrors `memcpy` structure but every access is wrapped with `EX(10f)` and a `.fixup` computes `original_len - bytes_copied`. Preserves original length in `a11` for error accounting.
- Dependencies/integration: core usercopy infrastructure; alignment logic and unaligned-source reconstruction match the generic Xtensa copy strategy.
- Risks/study notes: error-return semantics are crucial and differ from many libc-like helpers. The function is intentionally separate from `memcopy.S` because Xtensa HAL patching must not overwrite user-access-specific behavior.

## `sources/bpf-next/arch/xtensa/mm/Makefile`
- Purpose: builds Xtensa MM implementation pieces, gating MMU/highmem/KASAN/page-fault support.
- Key symbols/config: unconditional `init.o misc.o`; optional `fault.o`, `cache.o`, `ioremap.o`, `mmu.o`, `tlb.o`, `highmem.o`, `kasan_init.o`. KASAN sanitization is explicitly disabled on some low-level objects.
- Dependencies/integration: reflects which files are meaningful in MMU vs noMMU configurations.
- Risks/study notes: `KASAN_SANITIZE_* := n` flags show which files cannot tolerate instrumentation during early/low-level MM work.

## `sources/bpf-next/arch/xtensa/mm/cache.c`
- Purpose: Xtensa cache coherency and aliasing management for user pages, executable mappings, and MMU updates.
- Key symbols/config: `PG_arch_1` is repurposed as a cache-clean/dirty/coherency marker depending on aliasing mode. High-aliasing builds use temporary alias mappings and special helpers like `clear_page_alias`, `copy_page_alias`, and per-page icache/dcache synchronization.
- Dependencies/integration: called from page-fault/MMU update paths, highmem helpers, and copy-to/from-user page hooks; relies on `TLBTEMP_BASE_*`, dcache alias macros, and low-level cache asm.
- Risks/study notes: semantics of `PG_arch_1` are architecture-specific and non-obvious. The code mixes pagecache coherency, aliasing avoidance, and executable-page icache sync, so study branches under `DCACHE_WAY_SIZE > PAGE_SIZE` separately.

## `sources/bpf-next/arch/xtensa/mm/fault.c`
- Purpose: Xtensa page fault handler and kernel bad-fault escalation logic.
- Key symbols/config: `do_page_fault()` classifies write/exec faults from `EXCCAUSE`, supports vmalloc faults by syncing top-level kernel mappings into the current `mm`, and forwards to `handle_mm_fault()`. `bad_page_fault()` first consults exception tables before oopsing.
- Dependencies/integration: trap handlers call into this on MMU exceptions; uses generic Linux fault helpers, perf fault accounting, and Xtensa exception-table fixups.
- Risks/study notes: `vmalloc_fault()` is kernel-only and copies only upper-level entries, assuming reference mappings live in `init_mm`. Fault classification is architecture-specific, especially mapping store/fetch cache-attribute causes onto Linux write/exec access types.

## `sources/bpf-next/arch/xtensa/mm/highmem.c`
- Purpose: highmem kmap bookkeeping, especially cache-color-aware fixmap index selection.
- Key symbols/config: when aliasing exists, per-color `last_pkmap_nr_arr` and waitqueues are defined; `kmap_idx()` folds CPU-local kmap slot and color into a `fixed_addresses` index. `kmap_init()` sanity-checks layout and initializes waitqueues.
- Dependencies/integration: depends on fixmap/highmem infrastructure and Xtensa dcache color macros.
- Risks/study notes: color reversal is intentional because fixmap grows downward. Small file, but it encodes the key design choice that highmem mappings are color-aware.

## `sources/bpf-next/arch/xtensa/mm/init.c`
- Purpose: boot-time memory discovery/accounting, memmap command-line parsing, VM layout printing, and `protection_map` definition.
- Key symbols/config: `bootmem_init()` reserves low memory/zero page, scans FDT reserved memory, sets `min_low_pfn/max_pfn/max_low_pfn`, runs `early_memtest()`, and sets DMA contiguous limits. `parse_memmap_opt()` handles `memmap=` syntaxes `size@start`, `size$start`, and bare reserve-at-top. `protection_map[]` defines Xtensa VM permission-to-PTE mapping.
- Dependencies/integration: memblock, DMA reservation, zones setup, DT reserved-memory scan, and generic VM macros.
- Risks/study notes: `memmap` parsing here changes memblock state directly, so command-line mistakes can radically alter boot memory. `print_vm_layout()` is useful orientation because many other files assume these address-region relationships.

## `sources/bpf-next/arch/xtensa/mm/ioremap.c`
- Purpose: Xtensa-specific `ioremap_prot()`/`iounmap()` wrappers.
- Key symbols/config: warns if asked to ioremap valid RAM PFNs, then delegates to `generic_ioremap_prot()`. `iounmap()` is a no-op for the statically mapped Xtensa KIO cached/bypass windows.
- Dependencies/integration: depends on Xtensa KIO virtual address layout from MMU setup.
- Risks/study notes: the no-op unmap behavior is intentional for built-in I/O windows and would surprise generic code readers.

## `sources/bpf-next/arch/xtensa/mm/kasan_init.c`
- Purpose: early and full KASAN shadow population for Xtensa.
- Key symbols/config: `kasan_early_init()` points all shadow PMDs to `kasan_early_shadow_pte/page`; `populate()` allocates real PTE pages and shadow backing pages with memblock; `kasan_init()` replaces VMALLOC-to-KSEG coverage with writable shadow, then write-protects the early shadow page.
- Dependencies/integration: runs around MMU initialization, uses memblock allocators, page-table helpers, and generic KASAN init.
- Risks/study notes: this code must run before normal allocators and before full KASAN is enabled, hence the manual page table population and TLB flushes. The `BUILD_BUG_ON` checks document required shadow-address invariants.

## `sources/bpf-next/arch/xtensa/mm/misc.S`
- Purpose: low-level page clear/copy and cache/TLB temporary-mapping primitives.
- Key symbols/config: `clear_page` and `copy_page` are straightforward unrolled page routines. Under MMU+aliasing, helpers like `clear_page_alias`, `copy_page_alias`, `__flush_invalidate_dcache_page_alias`, and `__invalidate_icache_page_alias` create temporary TLB mappings around cache operations.
- Dependencies/integration: used by higher-level cache/highmem code and page-management paths; macros come from `cacheasm.h`.
- Risks/study notes: the region between `__tlbtemp_mapping_start` and `_end` is specially treated by TLB miss handling, so symbol boundaries are meaningful. These helpers assume temporary DTLB/ITLB entries and exception handler conventions are kept in sync.

## `sources/bpf-next/arch/xtensa/mm/mmu.c`
- Purpose: MMU initialization, fixed-range page table setup for highmem/fixmap, and static KIO mapping refresh.
- Key symbols/config: per-CPU `asid_cache` is defined here. `init_pmd()` allocates and clears PTE tables for fixed regions; `paging_init()` wires fixmap/pkmap and calls `kmap_init()`. `init_mmu()` resets TLBCFG, KIO mappings, flushes TLBs, seeds RASID, and initializes `PTEVADDR`.
- Dependencies/integration: central bridge between boot memory allocation and runtime TLB/page-table code. `init_kio()` uses DT-selected `xtensa_kio_paddr` when supported.
- Risks/study notes: ASID and special-register initialization is core architectural state. `init_kio()` only rewrites mappings for specific MMU-v3-style configurations, so that feature matrix matters.

## `sources/bpf-next/arch/xtensa/mm/tlb.c`
- Purpose: local TLB flush/manipulation routines and optional TLB sanity checking.
- Key symbols/config: `local_flush_tlb_all/mm/range/page/kernel_range()` implement ASID-aware invalidation; range/page flushes temporarily switch `RASID` to the target ASID. Under `CONFIG_DEBUG_TLB_SANITY`, `check_tlb_sanity()` reads raw TLB entries and compares them against page tables and ASID expectations.
- Dependencies/integration: invoked locally and via SMP shootdown wrappers from `kernel/smp.c`; relies on Xtensa raw TLB read/write/invalidate primitives.
- Risks/study notes: flushing `mm == current->active_mm` by forcing ASID rollover instead of line-by-line invalidation is an important design choice. The debug checker is valuable because it encodes invariants around kernel vs user ASIDs and stale mappings.

## `sources/bpf-next/arch/xtensa/platforms/Makefile`
- Purpose: selects Xtensa platform subdirectories.
- Key symbols/config: supports `xt2000`, `iss`, and `xtfpga` via Kconfig platform options.
- Dependencies/integration: platform hooks used from generic arch code are provided by one selected subplatform.
- Risks/study notes: this repository subset only exposes the ISS platform implementation details.

## `sources/bpf-next/arch/xtensa/platforms/iss/Makefile`
- Purpose: builds Xtensa ISS platform support objects.
- Key symbols/config: always builds `setup.o`; optionally `console.o`, `network.o`, and `simdisk.o` based on `CONFIG_TTY`, `CONFIG_NET`, and `CONFIG_BLK_DEV_SIMDISK`.
- Dependencies/integration: ties simulator host I/O/device models into the Xtensa platform layer.
- Risks/study notes: useful for scoping what simulator services are available in a given build.

## `sources/bpf-next/arch/xtensa/platforms/iss/console.c`
- Purpose: simulator-backed serial TTY driver and optional serial console.
- Key symbols/config: `rs_open/close/write/poll` implement a polled TTY around `simc_*` calls; a timer drives receive polling every `HZ/10`. `rs_init()` allocates/registers a one-line `ttyS` driver, and `iss_console_init()` registers a console on top.
- Dependencies/integration: depends on ISS `simcall` I/O, Linux TTY core, and timer infrastructure.
- Risks/study notes: this is not an interrupt-driven UART; periodic polling means latency and throughput characteristics are simulator-driven. The init ordering comment explains why `late_initcall` is used instead of the usual driver init path.

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/serial.h`
- Purpose: minimal serial header shim for ISS.
- Key symbols/config: defines `BASE_BAUD 0` only, to satisfy generic early-serial code expectations.
- Dependencies/integration: included where 8250-style serial constants are required even though ISS has no real UART.
- Risks/study notes: purely compatibility glue.

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall-gdbio.h`
- Purpose: low-level simulator host-call ABI for the GDBIO backend.
- Key symbols/config: syscall numbers are negative; `__simc()` marshals arguments into specific Xtensa registers and triggers `break 1, 14`, returning result in `a2` and `errno` from `a3`.
- Dependencies/integration: selected via `CONFIG_XTENSA_SIMCALL_GDBIO`, then wrapped by `simcall.h`.
- Risks/study notes: `static int errno;` here is a header-level global per translation unit, not libc `errno`. Register assignment is backend-specific and ABI-critical.

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall-iss.h`
- Purpose: low-level simulator host-call ABI for the ISS-native backend.
- Key symbols/config: defines simulator service numbers including special argv/argc setup calls; `__simc()` issues the `simcall` instruction with arguments in `a2`-`a5` and returns `errno` from `a3`.
- Dependencies/integration: selected via `CONFIG_XTENSA_SIMCALL_ISS` and wrapped by `simcall.h`.
- Risks/study notes: host API is simulator-specific and not Linux-syscall compatible beyond rough naming. Like GDBIO, `errno` is a translation-unit static, not process-global libc state.

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall.h`
- Purpose: common high-level ISS/GDBIO simulator-call wrapper API.
- Key symbols/config: exposes `simc_exit/open/close/ioctl/read/write/poll/lseek/argc/argv_size/argv`, conditionally warning when a backend does not implement a given call.
- Dependencies/integration: console, network, and platform setup code call only this wrapper layer, not backend-specific headers.
- Risks/study notes: behavior depends materially on which backend header was included. Some helpers return fallback `-1`/`0` after `WARN_ONCE`, so missing backend support can degrade at runtime rather than build time.

## `sources/bpf-next/arch/xtensa/platforms/iss/network.c`
- Purpose: simulator-backed Ethernet device support, currently via tuntap transport.
- Key symbols/config: `struct iss_net_private` stores transport state, netdev, timers, and stats; `tuntap_*` functions implement host TAP integration via `simc_open/ioctl/read/write/poll`. `iss_net_setup()` parses `ethX=...` early-boot arguments into a memblock-backed list, and `iss_net_init()` instantiates devices later.
- Dependencies/integration: Linux netdevice core, timers, platform devices, ISS simcalls, and host `/dev/net/tun`.
- Risks/study notes: RX is timer-polled, not interrupt-driven. Command-line parsing is permissive but fragile; invalid transport specs silently skip device setup after logging.

## `sources/bpf-next/arch/xtensa/platforms/iss/setup.c`
- Purpose: ISS platform setup, command-line import from simulator host, and reboot/poweroff/panic exit behavior.
- Key symbols/config: `platform_setup()` fetches `argc/argv` through simcalls, rebuilds the kernel command line, registers panic notifier, and installs sys-off handlers. `iss_restart()` delegates to `cpu_reset()`, while poweroff/panic exit via `simc_exit()`.
- Dependencies/integration: called from generic Xtensa `setup.c` platform hook path; depends on `simcall.h`, sys-off API, and panic notifier chain.
- Risks/study notes: command-line reconstruction trusts simulator-provided argv sizing. This file is the main bridge from Linux lifecycle events back into the simulator environment.
