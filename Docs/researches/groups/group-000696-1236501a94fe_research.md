## `sources/bpf-next/arch/arm/kernel/swp_emulate.c`
Emulates deprecated user-mode `SWP/SWPB` via `ldrex/strex` sequences when ARMv7+ CPUs disable or lack native support. Key pieces are `__user_swpX_asm`, `emulate_swpX()`, `swp_handler()`, `swp_hook`, and the `/proc/cpu/swp_emulation` stats path under `CONFIG_PROC_FS`; it depends on undef-hook dispatch from `traps.c`, user-access helpers, perf software events, and ARM condition decoding. Integration role is compatibility for old binaries; risks include best-effort counters (`swpcounter` etc. are plain globals), retry loops on `-EAGAIN`, alignment rejection for word SWP only, and fault signaling being synthesized via `arm_notify_die()` rather than propagating syscall-like errors.

## `sources/bpf-next/arch/arm/kernel/sys_arm.c`
Defines the ARM-specific syscall wrapper `sys_arm_fadvise64_64()` to present the ARM ABI’s argument ordering for 64-bit `loff_t` values while delegating to `ksys_fadvise64_64(fd, offset, len, advice)`. Dependencies are only generic syscall/MM headers plus `asm/syscalls.h`; this file’s role is ABI glue, with essentially no internal policy beyond preserving the calling convention.

## `sources/bpf-next/arch/arm/kernel/sys_oabi-compat.c`
Implements old-ABI compatibility wrappers for EABI kernels where structure layout or socket length rules differ. Important symbols are conversion structs (`oldabi_stat64`, `oabi_flock64`, `oabi_epoll_event`, `oabi_sembuf`), marshalling helpers (`cp_oldabi_stat64`, `get_oabi_flock`, `put_oabi_flock`, `epoll_put_uevent`), and syscall wrappers for `stat64`, `fcntl64`, epoll, SysV semaphores, AF_UNIX socket lengths, and `socketcall`; behavior is gated by configs like `CONFIG_EPOLL` and `CONFIG_SYSVIPC`. Integration-wise this is pure userspace ABI translation on top of VFS, epoll, IPC, and networking helpers; risks are deliberate hacks (`sys_oabi_sendmsg()` mutates `msg_namelen` in user memory), extensive copy_to/from_user paths, and the fact that only the explicitly handled OABI shape mismatches are corrected.

## `sources/bpf-next/arch/arm/kernel/tcm.c`
Initializes ARM TCM banks, remaps them to fixed `ITCM_OFFSET/DTCM_OFFSET`, copies linker-placed code/data into them, and later exposes remaining space through a `gen_pool` allocator. Core pieces are `setup_tcm_bank()`, the temporary undef-hook `tcm_hook`/`tcm_handler` for inaccessible CP15 TCM register reads, `tcm_init()`, and `setup_tcm_pool()`; it depends on linker symbols, CP15 register access, `iotable_init`, `request_resource`, and `genalloc`. Integration role is early-memory setup plus runtime TCM allocation; risks include hard size caps (`>32k` rejected), reliance on TrustZone/secure-world accessibility, and subtle copy direction/linker placement correctness around `__sdtcm_data`/`__dtcm_start` and `__sitcm_text`/`__itcm_start`.

## `sources/bpf-next/arch/arm/kernel/thumbee.c`
Adds ThumbEE CPU-extension detection and per-thread save/restore of the ThumbEE handler base register. `teehbr_read()`, `teehbr_write()`, `thumbee_notifier()`, and `thumbee_init()` are the main symbols; initialization checks ARMv7 plus `CPUID_EXT_PFR0`, sets `HWCAP_THUMBEE`, and registers a thread notifier. Integration is small but architecture-specific: thread switches preserve `thread_info->thumbee_state`; risk is mostly hardware specificity and the absence of further validation beyond the feature register check.

## `sources/bpf-next/arch/arm/kernel/time.c`
Provides ARM arch glue for persistent clock registration, `profile_pc()` on SMP, and generic time initialization fallback. Key symbols are exported `rtc_lock` under legacy RTC/NVRAM configs, `profile_pc()`, `register_persistent_clock()`, `read_persistent_clock64()`, and `time_init()` which defers to `machine_desc->init_time` or `of_clk_init()+timer_probe()+tick_setup_hrtimer_broadcast()`. Integration role is small but central boot plumbing; risks are mostly registration-order sensitive behavior (`register_persistent_clock()` only accepts the first provider).

## `sources/bpf-next/arch/arm/kernel/topology.c`
Builds CPU topology and scheduler capacity data for ARM, especially heterogeneous systems. `parse_dt_topology()` reads DT CPU nodes, prefers `topology_parse_cpu_capacity()`, otherwise falls back to `table_efficiency` plus `clock-frequency`, computes `middle_capacity`, and `update_cpu_capacity()` programs scheduler scale; `store_cpu_topology()` decodes MPIDR into thread/core/package IDs and updates sibling masks. Dependencies include OF, scheduler topology APIs, MPIDR helpers, and `arch_topology`; risks are heuristic fallback capacity estimation, reliance on DT completeness, and per-CPU capacity being a boot-time derived approximation unless explicit DT capacity data exists.

## `sources/bpf-next/arch/arm/kernel/traps.c`
Central ARM exception/trap handling: backtraces, undefined-instruction dispatch, ARM-private syscall handling, oops serialization, vector-page setup, and bad-stack handling. Important symbols include `dump_*` helpers, `die()/arm_notify_die()`, undef-hook registration plus `call_undef_hook()`, `do_undefinstr()`, `arm_syscall()`, `early_trap_init()`, TLS emulation hook setup, FIQ-as-NMI, and `arch_sync_kernel_mappings()` under `CONFIG_VMAP_STACK`; dependencies span unwind/backtrace code, kprobes/NMI/kexec, cache flushing, kuser helpers, Spectre BHB vector patching, and user-access helpers. Integration role is foundational arch exception plumbing; risks include many config-dependent paths, careful PC adjustment semantics, linear undef-hook last-match behavior in `call_undef_hook()`, and extremely sensitive interaction with vector code layout and vmalloc stack faults.

## `sources/bpf-next/arch/arm/kernel/unwind.c`
Implements ARM EABI unwind-table based stack unwinding for core kernel and modules. Core logic is `search_index()`, `unwind_find_origin()`, `unwind_find_idx()`, unwind bytecode decoding/execution (`unwind_get_byte()`, `unwind_exec_insn()` and helpers), `unwind_frame()`, `unwind_backtrace()`, plus module table registration via `unwind_table_add()/del()`; dummy `__aeabi_unwind_cpp_pr*` symbols satisfy linker/runtime needs. Dependencies are linker-provided `__start/__stop_unwind_idx`, module text bounds, `call_with_stack` special-casing, and raw-spinlock protected unwind table lists; risks are malformed unwind metadata causing failure, support limited to personality routines 0/1 encodings handled here, and subtle stack-bound enforcement to avoid unwinding off-stack.

## `sources/bpf-next/arch/arm/kernel/v7m.c`
Implements `armv7m_restart()` for Cortex-M style ARMv7-M by writing `SYSRESETREQ` with the AIRCR key after `dsb()` barriers. Dependencies are just MMIO, ARM barriers, and `asm/v7m.h`; its role is a minimal platform-independent restart primitive for the v7-M port.

## `sources/bpf-next/arch/arm/kernel/vdso.c`
Boot-time VDSO setup for 32-bit ARM: validates the embedded ELF image, builds the text page list, conditionally null-patches exported clock/time symbols, and installs vvar+vdso mappings into processes. Key pieces are `cntvct_functional()`, ELF helpers `find_section()/find_symbol()`, `patch_vdso()`, `vdso_init()`, `arm_install_vdso()`, and the `vdso_text_mapping`; it depends on DT timer nodes, ARM arch timer config, generic vDSO/vvar helpers, and ELF section/symbol layout. Integration role is userspace fast time access; risk centers on ELF mutation correctness, DT-based timer usability checks being intentionally simple, and symbol suppression being done by zeroing `st_name` rather than rewriting code.

## `sources/bpf-next/arch/arm/kernel/vmcore_info.c`
Adds ARM-specific vmcore metadata at crash time by emitting `VMCOREINFO_CONFIG(ARM_LPAE)` when `CONFIG_ARM_LPAE` is enabled. Its role is kdump introspection support; no other logic is present.

## `sources/bpf-next/arch/arm/kernel/vmlinux-xip.lds.S`
Linker script for XIP ARM kernels, splitting ROM-resident text/rodata from RAM-copied writable/init regions and handling ARM-specific exception, unwind, TCM, and vector sections. Important configuration-sensitive pieces are `RO_AFTER_INIT_DATA`, `ARM_UNWIND_SECTIONS`, `ARM_TCM`, XIP address math (`_xiprom`, `_exiprom`, `__data_loc`, `LOAD_OFFSET`), and multiple `ASSERT()` checks for CPU info presence, BSS size under deflated XIP, and MPU alignment. Integration role is ABI/binary layout definition; risk is high because small script changes affect runtime relocation, exception tables, and MPU/XIP correctness.

## `sources/bpf-next/arch/arm/kernel/vmlinux.lds.S`
Default non-XIP ARM kernel linker script. It lays out `.head.text`, `.text`, rodata, exception tables, unwind sections, init sections, percpu, TCM, RW data, and BSS with different alignments under configs like `CONFIG_STRICT_KERNEL_RWX`, `CONFIG_ARM_MPU`, `CONFIG_SMP_ON_UP`, and `CONFIG_ARM_UNWIND`; it also exports `__start_rodata_section_aligned` when strict RWX is enabled. Integration role is the canonical ARM kernel image layout; risk is similarly high around alignment, init/discard section handling, and the ordering constraints called out in the comments for unwind section discards.

## `sources/bpf-next/arch/arm/kernel/xscale-cp0.c`
Handles XScale CP0/CP1 coprocessor detection and context switching for either the DSP accumulator or iWMMXt. It probes coprocessor access via `xscale_cp_access_read/write()`, distinguishes iWMMXt with `cpu_has_iwmmxt()`, registers either `dsp_notifier_block` or `iwmmxt_notifier_block`, and updates `elf_hwcap`; `CONFIG_IWMMXT` controls whether iWMMXt gets real support or only a warning. Integration role is lazy/non-lazy coprocessor state management on XScale-family CPUs; risks are hardware-specific probing side effects and split behavior depending on kernel config.

## `sources/bpf-next/arch/arm/lib/Makefile`
Declares the ARM lib object set, selecting assembly/string/math/uaccess/IO primitives and switching variants by config (`CONFIG_CC_IS_CLANG`, `CONFIG_MMU`, `CONFIG_CPU_32v3`, `CONFIG_UACCESS_WITH_MEMCPY`, `CONFIG_FUNCTION_ERROR_INJECTION`). The generated dependency lines for `csumpartialcopy*.o` on `csumpartialcopygeneric.S` and the special `uaccess_with_memcpy.o` override are the main build-system details; this file is the integration map for low-level arch runtime helpers.

## `sources/bpf-next/arch/arm/lib/ashldi3.S`
Implements 64-bit left shift helpers `__ashldi3` and `__aeabi_llsl` using register-pair conventions that differ on little vs big endian builds. It handles shifts crossing the 32-bit lane boundary via `subs r3, r2, #32` plus conditional moves/ORs; role is compiler runtime support for 64-bit arithmetic on 32-bit ARM.

## `sources/bpf-next/arch/arm/lib/ashrdi3.S`
Implements arithmetic right shift for 64-bit values in `__ashrdi3` and `__aeabi_lasr`, again with endian-dependent low/high register aliases. It preserves sign in the high word using `asr` and reconstructs the low word from cross-lane bits when shift `< 32`; this is compiler ABI support code.

## `sources/bpf-next/arch/arm/lib/backtrace-clang.S`
Clang-specific frame-pointer backtrace walker used by `c_backtrace` when Clang’s prologue shape differs from GCC’s. It fabricates a “false frame,” infers function starts from caller `bl` instructions where possible, prints frames via `dump_backtrace_entry`, optionally dumps saved registers when the prologue matches `stmfd sp!, {..., fp, lr}`, and uses exception-table fixups around unsafe memory reads. Integration is with trap diagnostics; risk is heuristics failing for indirect calls/function pointers, in which case stack walking continues but register dumps become incomplete.

## `sources/bpf-next/arch/arm/lib/backtrace.S`
GCC/original ARM frame-pointer backtrace implementation for `c_backtrace`. It computes the PC-prefetch offset dynamically, understands the classic APCS frame layout with saved `fp/sp/lr/pc`, dumps frames and saved-register blocks by pattern-matching prologues, and guards frame reads with exception-table entries. Integration is the non-EABI-unwind fallback diagnostic path; risk is tight coupling to compiler-generated prologues and frame-pointer availability.

## `sources/bpf-next/arch/arm/lib/bitops.h`
Macro template file generating atomic/non-atomic bit operation assembly for multiple source files. For ARMv6+ it uses `ldrex/strex` loops and optional SMP barriers (`testop` vs `sync_testop`), with `pldw` prefetch under ARMv7 SMP; for older cores it falls back to IRQ-disable critical sections. Integration role is code generation shared by `_set_bit`, `_clear_bit`, `_change_bit`, and test-and-* variants; the alignment “assert” is a deliberate faulting `strbne` on misaligned word pointers.

## `sources/bpf-next/arch/arm/lib/bswapsdi2.S`
Provides byte-swap helpers `__bswapsi2` and `__bswapdi2`, using `rev` on ARMv6+ and manual rotate/xor sequences on older cores. This is compiler/libgcc-style support code used where the compiler lowers byte swaps into runtime calls.

## `sources/bpf-next/arch/arm/lib/call_with_stack.S`
Implements `call_with_stack(fn, arg, sp)`: switch to a supplied stack, call the function, then restore the original frame/stack. The code has separate unwind/frame-pointer annotations for GCC frame-pointer unwinding versus generic EABI unwinding, and `unwind.c` special-cases this symbol because it intentionally jumps stacks. Integration role is controlled stack pivoting for kernel helpers; risk is inherently high because unwind metadata and frame layout must match exactly.

## `sources/bpf-next/arch/arm/lib/changebit.S`
Instantiates `_change_bit` from `bitops.h` using `eor`. Its only role is wiring the shared macro template into a concrete exported assembly implementation.

## `sources/bpf-next/arch/arm/lib/clear_user.S`
Implements `arm_clear_user`/`__clear_user_std`, zeroing user memory and returning the byte count not cleared on fault. It handles alignment, bulk word stores, tail bytes, unwind annotations, and fault fixup via `.text.fixup` label `9001`; integration is the low-level uaccess primitive used directly or via the memcpy-based wrapper.

## `sources/bpf-next/arch/arm/lib/clearbit.S`
Instantiates `_clear_bit` from `bitops.h` using `bic`. Functionally it is the arch assembly bit-clear primitive.

## `sources/bpf-next/arch/arm/lib/copy_from_user.S`
Builds `arm_copy_from_user()` from the generic `copy_template.S`, defining user-load and kernel-store accessors plus entry/exit/unwind macros. Config-sensitive behavior includes `CONFIG_CPU_USE_DOMAINS`, `CONFIG_THUMB2_KERNEL`, and `CONFIG_CPU_SPECTRE` masking of the source range; fixup code computes the uncopied byte count on fault. Integration role is the core fast path for copying from userspace into kernel memory.

## `sources/bpf-next/arch/arm/lib/copy_page.S`
Highly optimized `copy_page()` for full-page kernel copies using cache-line-sized bursts and optional prefetch (`PLD`). It depends on `PAGE_SZ` and `L1_CACHE_BYTES`; the implementation is throughput-oriented and assumes page-sized aligned buffers.

## `sources/bpf-next/arch/arm/lib/copy_template.S`
Shared forward-copy engine used by `memcpy`, `copy_to_user`, and `copy_from_user`. It is parameterized by load/store byte/word/burst macros, stack save/restore macros, and word-size shift constants; the template handles aligned fast paths, misaligned source reconstruction, tail copies, optional cache-line alignment macros, and defines `copy_abort_preamble/end` for callers’ fault paths. This is a core reuse point: correctness depends on each includer supplying macros with matching fault semantics and unwind annotations.

## `sources/bpf-next/arch/arm/lib/copy_to_user.S`
Builds `arm_copy_to_user`/`__copy_to_user_std` from `copy_template.S` with kernel loads and user stores. Config-sensitive pieces mirror `copy_from_user.S` (`CONFIG_CPU_USE_DOMAINS`, `CONFIG_THUMB2_KERNEL`, `CONFIG_CPU_SPECTRE`), and fault fixups compute remaining bytes not copied. Integration role is the standard low-level user write path.

## `sources/bpf-next/arch/arm/lib/csumipv6.S`
Implements `__csum_ipv6_magic`, summing IPv6 pseudo-header fields and protocol/length into a checksum accumulator with carry propagation. It is a leaf-style assembly helper used by the networking stack for IPv6 transport checksums.

## `sources/bpf-next/arch/arm/lib/csumpartial.S`
Implements `csum_partial()` over an arbitrary buffer, handling odd/even alignment, small tails, and 32-byte bulk loops with carry-aware accumulation. Dependencies are only assembler byte-lane macros; integration role is the core software checksum primitive for networking and related memory checksumming paths.

## `sources/bpf-next/arch/arm/lib/csumpartialcopy.S`
Defines `csum_partial_copy_nocheck()` by supplying load/store/save macros to `csumpartialcopygeneric.S`. Its role is a checksum-and-copy helper for trusted source memory without user fault handling.

## `sources/bpf-next/arch/arm/lib/csumpartialcopygeneric.S`
Shared checksum-and-copy implementation parameterized by macros from its includers. It combines destination alignment handling, source alignment reconstruction, bulk word copying, checksum rotation for odd alignment, and leaf/fixup interfaces; correctness here is critical because both checksum value and copied data depend on the same lane-manipulation logic.

## `sources/bpf-next/arch/arm/lib/csumpartialcopyuser.S`
User-faulting variant `csum_partial_copy_from_user()` built on `csumpartialcopygeneric.S`, with optional PAN/domain save-restore around user accesses. The fixup path returns checksum `0` to signal fault, relying on the impossible normal initial value of `0xffffffff`; this sentinel convention is a key study point.

## `sources/bpf-next/arch/arm/lib/delay-loop.S`
Provides loop-based delay routines `__loop_udelay`, `__loop_const_udelay`, and `__loop_delay`, using `loops_per_jiffy` and `UDELAY_MULT`. Integration is the baseline delay backend before or instead of timer-based registration; risks are the usual calibration sensitivity and busy-wait semantics.

## `sources/bpf-next/arch/arm/lib/delay.c`
Chooses between loop-based and timer-based delay implementations. Important symbols are exported `arm_delay_ops`, `register_current_timer_delay()`, `read_current_timer()`, `calibrate_delay_is_known()`, and `calibration_delay_done()`; the timer path computes resolution with `clocks_calc_mult_shift()` and rejects coarse timers (`>1000ns`). Integration role is arch delay calibration/plumbing; risk is registration order and duplicate timer providers, with the first sufficiently good timer winning unless calibration already finalized.

## `sources/bpf-next/arch/arm/lib/div64.S`
Implements nonstandard helper `__do_div64` for 64-bit dividend / 32-bit divisor, returning quotient in `yh:yl` and remainder in `xh`. It optimizes easy cases (0/1, powers of two), handles upper and lower quotient halves separately, and calls `__div0` on divide-by-zero. Integration role is `do_div()` backend; study the unusual calling convention because it is ABI-internal, not C-call compatible.

## `sources/bpf-next/arch/arm/lib/error-inject.c`
Implements `override_function_with_return()` for function error injection by rewriting the trapped PC to `ARM_lr`. It is marked `NOKPROBE_SYMBOL`; integration is with kernel fault/error-injection infrastructure.

## `sources/bpf-next/arch/arm/lib/findbit.S`
Provides `_find_first_{,zero_}bit_{le,be}` and `_find_next_{,zero_}bit_{le,be}` primitives, with endian-sensitive bit order handling and faster `rbit+clz` on ARMv7. The macro structure separates first/next scanning and set/zero inversion; integration role is bitmap scanning for the generic kernel bitops layer, and the exclusive-size semantics are explicitly preserved.

## `sources/bpf-next/arch/arm/lib/getuser.S`
Defines the low-level `__get_user_{1,2,4,8}` assembly entry points plus some big-endian special forms, returning error in `r0` and data in `r2/r3`. It uses `check_uaccess`, `TUSER` access macros, exception-table fixups to `__get_user_bad{,8}`, and architecture-specific byte assembly on pre-v6. Integration is the core asm uaccess read ABI used by inline `get_user` expansions.

## `sources/bpf-next/arch/arm/lib/io-readsb.S`
Implements `__raw_readsb`, reading byte streams from an MMIO port address into RAM with alignment fixups and 16-byte burst packing into words. Integration role is PIO/MMIO block input support for drivers; the code assumes repeated reads from the same MMIO address.

## `sources/bpf-next/arch/arm/lib/io-readsl.S`
Implements `__raw_readsl`, reading 32-bit MMIO words into memory, with a fast aligned path and byte-rotation reconstruction for unaligned destination buffers. This is the longword block-input helper for drivers.

## `sources/bpf-next/arch/arm/lib/io-readsw-armv3.S`
ARMv3-specific `__raw_readsw`, reading 16-bit stream data when no `ldrh` exists. It panics on odd buffer alignment, manually masks/combines halfwords from 32-bit reads, and provides 8/4/2/1 transfer tails; risk is intentionally fatal handling of bad alignment.

## `sources/bpf-next/arch/arm/lib/io-readsw-armv4.S`
ARMv4+ `__raw_readsw` using `ldrh`, with packed aligned transfers and a separate unaligned-buffer path that stitches halfwords across output words. Endianness-specific byte moves are explicit; this is the preferred halfword block-input helper on newer ARM.

## `sources/bpf-next/arch/arm/lib/io-writesb.S`
Implements `__raw_writesb`, writing a RAM byte stream to a byte-wide MMIO port, with alignment fixups and 16-byte burst expansion via the `outword` macro. Like the read counterpart, it repeatedly stores to the same MMIO address.

## `sources/bpf-next/arch/arm/lib/io-writesl.S`
Implements `__raw_writesl`, writing 32-bit words from memory to an MMIO port, with aligned bulk stores and misaligned-source reconstruction by shifting adjacent words together. Integration is the driver PIO/MMIO longword output helper.

## `sources/bpf-next/arch/arm/lib/io-writesw-armv3.S`
ARMv3-specific `__raw_writesw` for halfword stream output without `strh`. It panics on odd source alignment and expands each 32-bit source word into two duplicated 16-bit writes packed through fullword stores; again, bad alignment is treated as fatal.

## `sources/bpf-next/arch/arm/lib/io-writesw-armv4.S`
ARMv4+ `__raw_writesw` using `strh`, with aligned bulk writes and an unaligned-source path that reconstructs halfwords across word boundaries. Endian-specific shift macros (`pull_hbyte0`, `push_hbyte1`) drive the reconstruction.

## `sources/bpf-next/arch/arm/lib/lib1funcs.S`
Large collection of integer divide/mod runtime helpers: `__udivsi3`, `__umodsi3`, `__divsi3`, `__modsi3`, AEABI aliases, and `{u,i}divmod` wrappers. The key macros are `ARM_DIV_BODY`, `ARM_DIV2_ORDER`, and `ARM_MOD_BODY`; configs like `CONFIG_ARM_PATCH_IDIV` affect alignment. Integration role is compiler-runtime support for software division; divide-by-zero routes to `__div0`.

## `sources/bpf-next/arch/arm/lib/lshrdi3.S`
Implements logical right shift on 64-bit values for `__lshrdi3` and `__aeabi_llsr`. Like the other `di3` helpers, it is endian-aware and handles cross-word shifts around the 32-bit boundary.

## `sources/bpf-next/arch/arm/lib/memchr.S`
Simple byte-by-byte `memchr` implementation returning a pointer to the first match or `NULL`. It is a minimal assembly string primitive with no special alignment logic.

## `sources/bpf-next/arch/arm/lib/memcpy.S`
Defines `memcpy`/`__memcpy`/`mmiocpy` by instantiating `copy_template.S` with plain kernel load/store accessors. Integration role is the base forward copy primitive used widely across the arch and generic kernel.

## `sources/bpf-next/arch/arm/lib/memmove.S`
Implements overlap-safe `memmove`; non-overlapping ranges tail-call into `__memcpy`, otherwise a backward-copy engine mirrors the forward `copy_template.S` logic. Important points are the overlap test `subs ip, r0, r1; cmphi r2, ip`, backward aligned/misaligned bulk loops, and unwind annotations. Risk is the usual complexity of reverse misaligned copy reconstruction.

## `sources/bpf-next/arch/arm/lib/memset.S`
Optimized `memset`/`__memset`/`mmioset`, plus `__memset32` and `__memset64`. It expands the byte value to 32 bits, aligns the destination, then uses either simple or cacheline-aligned burst stores depending on `CALGN`; integration role is the primary fill primitive, including MMIO-oriented aliases.

## `sources/bpf-next/arch/arm/lib/muldi3.S`
Implements 64-bit multiply (`__muldi3`, `__aeabi_lmul`) using partial 16-bit decomposition and `mul`/`mla`. This is compiler-runtime support code for 64-bit arithmetic on 32-bit ARM.

## `sources/bpf-next/arch/arm/lib/putuser.S`
Low-level `__put_user_{1,2,4,8}` assembly helpers mirroring `getuser.S`, returning only an error code in `r0`. It uses `check_uaccess`, `TUSER` stores, pre-v6 byte splitting for 16-bit stores, and exception-table fixups to `__put_user_bad`; it underpins inline `put_user`.

## `sources/bpf-next/arch/arm/lib/setbit.S`
Instantiates `_set_bit` from `bitops.h` using `orr`. This is the concrete assembly set-bit primitive.

## `sources/bpf-next/arch/arm/lib/strchr.S`
Byte-by-byte `strchr` assembly implementation. It masks the search char to 8 bits, scans until match or NUL, and returns the matching pointer or `NULL`.

## `sources/bpf-next/arch/arm/lib/strrchr.S`
Byte-by-byte `strrchr` implementation that tracks the last seen match in `r3` while scanning to the terminating NUL. It returns the last match pointer or `NULL`.

## `sources/bpf-next/arch/arm/lib/testchangebit.S`
Instantiates `_test_and_change_bit` and, on ARMv6+, `_sync_test_and_change_bit` from `bitops.h`. The sync variant uses stronger barrier semantics; these feed the generic atomic bitops API.

## `sources/bpf-next/arch/arm/lib/testclearbit.S`
Instantiates `_test_and_clear_bit` plus `_sync_test_and_clear_bit` on ARMv6+, using conditional `bicne/strne` so the store only happens if the bit was previously set. This conditional-store optimization is the noteworthy detail.

## `sources/bpf-next/arch/arm/lib/testsetbit.S`
Instantiates `_test_and_set_bit` plus `_sync_test_and_set_bit` on ARMv6+, using `orreq/streq` so the word is only rewritten if the bit was previously clear. This is the assembly test-and-set-bit implementation.

## `sources/bpf-next/arch/arm/lib/uaccess_with_memcpy.c`
Alternative large-copy user write/clear implementation that pins writable destination pages and then uses `__memcpy`/`__memset` under `uaccess_save_and_enable()`. Core pieces are `pin_page_for_write()`, `__copy_to_user_memcpy()`, `arm_copy_to_user()`, `__clear_user_memset()`, and `arm_clear_user()`; behavior switches at a hardcoded `64` byte threshold when `CONFIG_UACCESS_WITH_MEMCPY` selects this object. Integration role is a faster path for larger writes; risks are MM/page-table locking complexity, hugepage/THP special cases, and the fact that faults are actively provoked with `__put_user(0, ...)` to establish writable mappings.

## `sources/bpf-next/arch/arm/lib/ucmpdi2.S`
Implements unsigned 64-bit compare helpers `__ucmpdi2` and AEABI `__aeabi_ulcmp`, returning either libgcc-style class values (`0/1/2`) or signed compare results (`-1/0/1`). It is simple compiler-runtime support code.

## `sources/bpf-next/arch/arm/mach-actions/Kconfig`
Introduces `ARCH_ACTIONS` for Actions Semi S500-family SoCs, depending on `ARCH_MULTI_V7` and selecting a specific set of interrupt, timer, clocksource, power-domain, and SMP support symbols. Its role is platform enablement/config wiring rather than runtime logic.

## `sources/bpf-next/arch/arm/mach-actions/Makefile`
Builds `platsmp.o` only when `CONFIG_SMP` is enabled. This reflects that the visible platform code in this subset is purely SMP bring-up logic.

## `sources/bpf-next/arch/arm/mach-actions/platsmp.c`
Implements Actions S500 SMP secondary-CPU bring-up. Key symbols are `s500_wakeup_secondary()`, `s500_smp_boot_secondary()`, `s500_smp_prepare_cpus()`, and `s500_smp_ops`; the code maps timer/SPS/optional SCU DT nodes, powers CPUs 2/3 via `owl_sps_set_pg()`, writes `secondary_startup` to per-CPU timer scratch registers, raises `sev`, and sends a reschedule IPI. Integration role is DT-declared `CPU_METHOD_OF_DECLARE`; risks include early-boot DT/MMIO mapping failures, fixed register offsets (`OWL_CPU1_*`), and only partial core-count validation (`ncores` is read and logged but not enforced in the visible code).

## `sources/bpf-next/arch/arm/mach-alpine/Kconfig`
Defines `ARCH_ALPINE` for Annapurna Labs Alpine v1 boards, selecting MSI, GIC, generic PCI host, arch timer, and related infrastructure on `ARCH_MULTI_V7`. This is the platform configuration entry point.

## `sources/bpf-next/arch/arm/mach-alpine/Makefile`
Builds `alpine_machine.o` always and `platsmp.o alpine_cpu_pm.o` only with `CONFIG_SMP`. That split matches machine description versus SMP/power-management support.

## `sources/bpf-next/arch/arm/mach-alpine/alpine_cpu_pm.c`
Provides low-level CPU wakeup support by programming a resume-address mailbox and clearing a sysfabric power-control register. `alpine_cpu_pm_init()` locates the syscon regmap and `alpine-cpu-resume` MMIO area, validates a watermark against `AL_CPU_RESUME_MAGIC_NUM`, and gates `alpine_cpu_wakeup()` on `wakeup_supported`. Integration role is shared by Alpine SMP bring-up; risks are the 32-bit resume-address truncation contract and dependence on firmware honoring the mailbox semantics.

## `sources/bpf-next/arch/arm/mach-alpine/alpine_cpu_pm.h`
Declares `alpine_cpu_pm_init()` and `alpine_cpu_wakeup()`. It is a small internal interface header for the Alpine platform code.

## `sources/bpf-next/arch/arm/mach-alpine/alpine_cpu_resume.h`
Defines the firmware-shared CPU resume mailbox layout (`struct al_cpu_resume_regs{,_per_cpu}`) and watermark constants. This is ABI-relevant between kernel and boot/secure firmware, so field order and widths matter.

## `sources/bpf-next/arch/arm/mach-alpine/alpine_machine.c`
Minimal DT machine descriptor for `"al,alpine"`. It registers no extra hooks beyond `dt_compat`; integration is purely platform matching.

## `sources/bpf-next/arch/arm/mach-alpine/platsmp.c`
Alpine SMP operations. `alpine_boot_secondary()` computes `__pa_symbol(secondary_startup)`, rejects addresses above 32 bits, and delegates to `alpine_cpu_wakeup(cpu_logical_map(cpu), addr)`; `alpine_smp_prepare_cpus()` just initializes CPU PM support. Integration is via `CPU_METHOD_OF_DECLARE("al,alpine-smp")`; main risk is the explicit 32-bit physical resume-address limitation.

## `sources/bpf-next/arch/arm/mach-artpec/Kconfig`
Adds `ARCH_ARTPEC` and `MACH_ARTPEC6` for Axis ARTPEC-6, selecting AMBA, GIC, timers, PSCI, SCU, L2 cache, syscon, and arch timer support. This is platform config glue.

## `sources/bpf-next/arch/arm/mach-artpec/Makefile`
Builds `board-artpec6.o` when `CONFIG_MACH_ARTPEC6` is enabled. The visible platform support in this subset is contained in that one file.

## `sources/bpf-next/arch/arm/mach-artpec/board-artpec6.c`
Machine setup for ARTPEC-6. `artpec6_init_machine()` writes a syscon DMA config register to enable PL011 UART DMA burst mode; `artpec6_l2c310_write_sec()` uses `arm_smccc_smc()` with `SECURE_OP_L2C_WRITEREG` to update L2C310 registers through secure firmware; the `DT_MACHINE_START` block also sets L2C aux mask/value. Integration role is secure-cache and board init policy; risks are firmware dependency for secure monitor calls and the silent ignore of missing syscon except for skipped DMA tuning.

## `sources/bpf-next/arch/arm/mach-aspeed/Kconfig`
Defines `ARCH_ASPEED` plus generation-specific options for G4/G5/G6 BMC SoCs, selecting watchdog, syscon, pinctrl, timers, GIC, and arch timer support based on CPU generation. This is purely configuration plumbing.

## `sources/bpf-next/arch/arm/mach-aspeed/Makefile`
Builds `platsmp.o` when `CONFIG_SMP` is enabled. The subset only contains SMP bring-up logic.

## `sources/bpf-next/arch/arm/mach-aspeed/platsmp.c`
Implements AST2600/G6 secondary boot using a DT-mapped `"aspeed,ast2600-smpmem"` mailbox. `aspeed_g6_smp_prepare_cpus()` stores a sentinel `0xBADABABA`; `aspeed_g6_boot_secondary()` writes zero then `__pa_symbol(secondary_startup_arm)` to `BOOT_ADDR`, writes a signature with CPU ID to `BOOT_SIG`, does `dsb_sev()`, and unmaps. Integration is via `CPU_METHOD_OF_DECLARE`; risks include per-boot remapping overhead, error message typo (`"secboot device node found!!"` on failure), and reliance on firmware/ROM observing the mailbox protocol.

## `sources/bpf-next/arch/arm/mach-at91/Kconfig`
Large AT91/Microchip platform Kconfig defining SoC families, PM/clocksource options, helper capability symbols, and family aggregation symbols (`SOC_SAM_V4_V5`, `SOC_SAMA5`, `SOC_SAMA7`, etc.). Important integration detail is how it selects PM, SRAM, IRQ, clock, and timer infrastructure across many families; this file is the configuration matrix for the AT91 subtree.

## `sources/bpf-next/arch/arm/mach-at91/Makefile`
Build map for AT91 family objects, selecting SoC-family files plus PM support objects under `CONFIG_ATMEL_PM`. It also generates `pm_data-offsets.h` from assembler output and wires it as a dependency of `pm_suspend.o`; this is notable binary-build plumbing.

## `sources/bpf-next/arch/arm/mach-at91/at91rm9200.c`
Minimal DT machine descriptor for `"atmel,at91rm9200"` with `.init_late = at91rm9200_pm_init`. Integration role is platform matching plus late PM hook registration.

## `sources/bpf-next/arch/arm/mach-at91/at91sam9.c`
Minimal DT machine descriptor for `"atmel,at91sam9"` with `.init_late = at91sam9_pm_init`. Like the RM9200 file, it is declarative glue around platform PM init.

## `sources/bpf-next/arch/arm/mach-at91/generic.h`
Internal AT91 header exposing PM init entry points when `CONFIG_PM` is enabled and stubbed no-op inline versions otherwise. Its role is to let machine descriptor files call family-specific PM setup without scattering `#ifdef CONFIG_PM` logic.
