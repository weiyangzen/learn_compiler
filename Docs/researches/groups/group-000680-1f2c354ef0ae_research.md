## `sources/bpf-next/arch/alpha/kernel/sys_takara.c`
- Purpose: Alpha machine-vector support for the Takara platform; wires IRQ controller behavior, PCI IRQ routing/swizzling, SRM-vs-native interrupt paths, and late PCI/Super-IO init into `takara_mv`.
- Important symbols/config: `cached_irq_mask[2]` stores disabled IRQ bits; `takara_update_irq_hw()` programs IRQ mask registers at `0x500/0x510`; `takara_irq_type` provides level-triggered IRQ ops for IRQs `16..127`; `takara_map_irq[_srm]()` and `takara_swizzle()` implement platform-specific PCI line mapping; `alpha_using_srm` switches between firmware and native behavior.
- Dependencies/integration/risk: depends on Alpha machvec/pci/irq glue (`irq_impl.h`, `pci_impl.h`, `machvec_impl.h`), CIA core init, and `pc873xx_*`; risk areas are hard-coded IO-port semantics, warning-only unsupported bridge swizzles, and split SRM/native routing tables that can diverge.

## `sources/bpf-next/arch/alpha/kernel/sys_titan.c`
- Purpose: Machine support for TITAN-family systems (`titan_mv`, `privateer_mv`), covering interrupt masking/affinity, PCI setup, and platform late error IRQ registration.
- Important symbols/config: `titan_cached_irq_mask` uses set-bit == enabled semantics; `titan_cpu_irq_affinity[4]` and `titan_set_irq_affinity()` distribute device IRQs across CPUs; `titan_update_irq_hw()` writes TITAN CChip DIM CSRs with SMP-aware routing; `titan_dispatch_irqs()` converts bitmasks to SRM-style vectors.
- Dependencies/integration/risk: integrates with `core_titan`, error handling (`titan_register_error_handlers`, `cdl_check_console_data_log`), PCI probe-only mode, and legacy i8259/DMA init; `titan_device_interrupt()` is explicitly unimplemented, so non-SRM/non-overridden interrupt entry is a visible functional risk.

## `sources/bpf-next/arch/alpha/kernel/sys_wildfire.c`
- Purpose: Wildfire platform support for IRQ setup and PCI IRQ mapping, installed through `wildfire_mv`.
- Important symbols/config: `cached_irq_mask[]` tracks enabled IRQs per PCA/QBB block; `wildfire_update_irq_hw()` computes QBB/PCA from encoded IRQ numbers and writes PCA enable registers; `wildfire_init_irq_per_pca()` registers per-PCA IRQ ranges; `wildfire_map_irq()` uses `COMMON_TABLE_LOOKUP` plus hose-derived QBB/PCA biasing.
- Dependencies/integration/risk: depends on `core_wildfire` topology macros like `WILDFIRE_PCA_EXISTS`; legacy ISA init is mixed into a much larger encoded IRQ space; risks include many hard-coded slot/line assumptions, partial/disabled code paths under `#if 0`, and visible comment drift in the IRQ summary block.

## `sources/bpf-next/arch/alpha/kernel/syscalls/Makefile`
- Purpose: build-time generator for Alpha syscall UAPI/kernel headers from `syscall.tbl`.
- Important symbols/config: creates generated output under `arch/$(SRCARCH)/include/generated/{uapi,}/asm`; runs `scripts/syscallhdr.sh` to emit `unistd_32.h` and `scripts/syscalltbl.sh` to emit `syscall_table.h`.
- Dependencies/integration/risk: tightly coupled to Kbuild `if_changed` and the shell scripts; the `$(shell mkdir -p ...)` side effect happens at parse time, so build reproducibility/debugging depends on standard Kbuild expectations.

## `sources/bpf-next/arch/alpha/kernel/syscalls/syscall.tbl`
- Purpose: canonical Alpha syscall number table used to generate both numeric UAPI constants and the assembly syscall dispatch table.
- Important symbols/config: four-column format `<nr> <abi> <name> <entry>`; `abi` is always `common` here; includes Alpha-specific entries like `alpha_clone`, `alpha_vfork`, `alpha_clone3`, OSF compatibility syscalls, and many `sys_ni_syscall` gaps/reservations.
- Dependencies/integration/risk: consumed by the Makefile’s generator scripts; numbering stability is ABI-critical, and Alpha diverges from other arches for newer syscall numbers as noted near `pidfd_send_signal`.

## `sources/bpf-next/arch/alpha/kernel/systbls.S`
- Purpose: materializes `sys_call_table` in assembly from the generated `asm/syscall_table.h`.
- Important symbols/config: defines `__SYSCALL(nr, entry)` as `.quad entry`, exports `sys_call_table`, and includes `<asm/unistd.h>` plus the generated table header.
- Dependencies/integration/risk: completely build-generated; correctness depends on `syscall.tbl` and generated header shape matching the expected `__SYSCALL` macro contract.

## `sources/bpf-next/arch/alpha/kernel/termios.c`
- Purpose: converts between legacy user `struct termio` and kernel `struct ktermios`.
- Important symbols/config: `user_termio_to_kernel_termios()` preserves upper 16 bits of existing flags and copies legacy control chars with ICANON-dependent `VEOF/VMIN` and `VEOL/VTIME` remapping; `kernel_termios_to_user_termio()` performs the inverse.
- Dependencies/integration/risk: depends on `copy_from_user`, `copy_to_user`, and termios index constants; visible risk is `termios->c_line = (0xffff0000 & termios->c_lflag) | v.c_line`, which mixes `c_lflag` into `c_line` and looks unlike the surrounding field-preserve pattern.

## `sources/bpf-next/arch/alpha/kernel/time.c`
- Purpose: Alpha timekeeping glue for RTC-based periodic events, QEMU paravirtual clock/alarm support, and optional RPCC clocksource registration.
- Important symbols/config: `cpu_ce` per-CPU `clock_event_device`; `rtc_timer_interrupt()` and `qemu_timer_interrupt()` drive event handlers and `irq_work`; `qemu_cs`/`clocksource_rpcc` expose clocksources; `time_init()` calibrates `est_cycle_freq` via PIT or RTC UIP transitions, validates against CPU-type bounds, and chooses the clocksource path.
- Dependencies/integration/risk: relies on Alpha HWRPB, CMOS RTC, PIT ports, `alpha_using_qemu`, `alpha_mv.init_rtc`, and `CONFIG_ALPHA_WTINT`; risks are calibration fragility on unusual firmware/hardware, RPCC restrictions in SMP/WTINT modes, and platform-specific assumptions baked into `common_init_rtc()`.

## `sources/bpf-next/arch/alpha/kernel/traps.c`
- Purpose: main Alpha trap/exception handling code for arithmetic faults, instruction faults, kernel/user unaligned accesses, debug entry, and PAL trap-vector setup.
- Important symbols/config: diagnostics via `dik_show_regs/code/trace`; `die_if_kernel()` taints and kills on kernel faults; `do_entArith`, `do_entIF`, `do_entDbg`, `do_entUna`, `do_entUnaUser` implement major trap classes; `trap_init()` registers PAL entrypoints with `wrent`.
- Dependencies/integration/risk: deeply tied to Alpha PAL/ISA details, exception tables, FPU emulation hooks, and signal delivery; risks are complexity of handwritten unaligned emulation, special-case WTINT/FEN handling, and fragile register-layout knowledge (`allregs`, `unauser_reg_offsets`) that must match entry stubs.

## `sources/bpf-next/arch/alpha/kernel/vmlinux.lds.S`
- Purpose: Alpha linker script defining kernel load address, segment layout, init/discard sections, debug sections, and ELF output metadata.
- Important symbols/config: `OUTPUT_FORMAT("elf64-alpha")`, `OUTPUT_ARCH(alpha)`, `ENTRY(__start)`; start address depends on `CONFIG_ALPHA_LEGACY_START_ADDRESS`; aligns init end to `THREAD_SIZE`; emits `swapper_pg_dir = SWAPPER_PGD`.
- Dependencies/integration/risk: includes generic linker-script helpers plus Alpha page/thread/cache headers; binary layout is ABI/tooling sensitive, especially load base, note/PT_LOAD headers, and init-data alignment semantics.

## `sources/bpf-next/arch/alpha/lib/Makefile`
- Purpose: selects and builds Alpha-specific lib routines, including EV6/EV67 optimized variants.
- Important symbols/config: `ev6-$(CONFIG_ALPHA_EV6)` and `ev67-$(CONFIG_ALPHA_EV67)` prefix selection; `lib-y` lists core arithmetic/memory/string/FP/SRM helpers; division objects reuse one source with `AFLAGS___div*.o`.
- Dependencies/integration/risk: build-time CPU tuning is filename-based, so symbol compatibility between generic and optimized objects matters; `divide.S` is assembled multiple ways from one source, making flag correctness critical.

## `sources/bpf-next/arch/alpha/lib/callback_srm.S`
- Purpose: assembly wrappers for SRM firmware callbacks plus `srm_fixup`, exporting console/environment entrypoints when SRM is enabled.
- Important symbols/config: `srm_dispatch` reads callback metadata embedded after each wrapper, loads HWRPB CRB dispatch descriptors, and jumps using VMS calling conventions; `CALLBACK(...)` macro emits wrappers like `callback_puts`, `callback_getenv`; weak globals `alpha_using_srm` and `callback_init_done` are provided for boot/header code.
- Dependencies/integration/risk: conditioned by `CONFIG_ALPHA_SRM`/`CONFIG_ALPHA_GENERIC`; firmware ABI details are hard-coded (CRB offsets, wrapper word packing), so any mismatch is catastrophic and hard to debug.

## `sources/bpf-next/arch/alpha/lib/checksum.c`
- Purpose: C implementations of IPv4/TCP/UDP checksum primitives optimized around Alpha word size.
- Important symbols/config: `from64to16()` folds a 64-bit accumulator; exports `csum_tcpudp_magic`, `csum_tcpudp_nofold`, `ip_fast_csum`, `csum_partial`, and `ip_compute_csum`; `do_csum()` handles odd alignment and accumulates in 64-bit chunks.
- Dependencies/integration/risk: integrates with the networking stack via exported checksum symbols; heavy use of unaligned casts and manual carry folding means behavior assumes Alpha memory access properties and compiler cooperation.

## `sources/bpf-next/arch/alpha/lib/clear_page.S`
- Purpose: generic assembly `clear_page` that zeros one page in 64-byte chunks.
- Important symbols/config: simple loop of eight `stq $31` stores per iteration, 128 iterations total, and `EXPORT_SYMBOL(clear_page)`.
- Dependencies/integration/risk: page-size assumption is implicit in the fixed 128-iteration loop (8192 bytes), so it is tightly coupled to Alpha kernel page configuration.

## `sources/bpf-next/arch/alpha/lib/clear_user.S`
- Purpose: generic `__clear_user` that zeroes user memory while recovering from faults via `__ex_table`.
- Important symbols/config: `EX(...)` macro records exception fixups to `$exception`; handles misaligned head, aligned quad loop, and tail masking; return register `$0` tracks bytes left uncleared.
- Dependencies/integration/risk: ABI-sensitive usercopy primitive; correctness depends on exception-table encoding and the invariant that `$0` is decremented only after successful stores.

## `sources/bpf-next/arch/alpha/lib/copy_page.S`
- Purpose: generic assembly `copy_page` for whole-page copies.
- Important symbols/config: loads/stores eight quadwords per iteration, 128 iterations, returns via `EXPORT_SYMBOL(copy_page)`.
- Dependencies/integration/risk: same fixed-page-size coupling as `clear_page.S`; optimized for aligned page copies only.

## `sources/bpf-next/arch/alpha/lib/copy_user.S`
- Purpose: generic `__copy_user` assembly routine for copying between kernel/user memory with per-access fault recovery.
- Important symbols/config: `EXI` and `EXO` distinguish source-fault vs destination-fault fixup labels; supports misaligned destination alignment, aligned/misaligned quad loops, and byte tails; returns remaining byte count in `$0`.
- Dependencies/integration/risk: core usercopy ABI path; readable but intricate control flow means fixup correctness and partial-copy accounting are the main study points.

## `sources/bpf-next/arch/alpha/lib/csum_ipv6_magic.S`
- Purpose: assembly implementation of IPv6 pseudo-header checksum folding.
- Important symbols/config: handles potentially misaligned source/destination IPv6 addresses with `ldq_u`/`extq*`, builds byte-swapped `len`/`proto`, accumulates carries, then folds/complements to 16 bits.
- Dependencies/integration/risk: networking checksum export; highly scheduled hand assembly is compact but difficult to verify, especially around endianness and misalignment handling.

## `sources/bpf-next/arch/alpha/lib/csum_partial_copy.c`
- Purpose: combined copy-and-checksum helper used for copying from user while computing Internet checksums.
- Important symbols/config: inline asm macros wrap Alpha unaligned load/store/extract instructions; four specialized helpers cover aligned, dest-aligned, src-aligned, and fully unaligned cases; public entrypoints are `csum_and_copy_from_user()` and `csum_partial_copy_nocheck()`.
- Dependencies/integration/risk: depends on `access_ok`, exception-table-aware `__get_word`, and network checksum conventions; code is performance-driven and branchy, so tail-length/misalignment cases are the obvious audit hotspots.

## `sources/bpf-next/arch/alpha/lib/dbg_current.S`
- Purpose: debugging `_mcount` that traps if `current`/stack range assumptions look wrong.
- Important symbols/config: compares `$30` against a stack window derived from `$8`; calls `PAL_bugchk` on failure.
- Dependencies/integration/risk: only meaningful in profiling/debug builds that route `_mcount` here; intentionally disruptive and architecture-specific.

## `sources/bpf-next/arch/alpha/lib/dbg_stackcheck.S`
- Purpose: `_mcount` variant that detects kernel stack overflow.
- Important symbols/config: compares stack pointer with `TASK_SIZE($8)` and intentionally faults on violation.
- Dependencies/integration/risk: debugging aid only; behavior is deliberately fatal and assumes `asm-offsets.h` constants match runtime layout.

## `sources/bpf-next/arch/alpha/lib/dbg_stackkill.S`
- Purpose: `_mcount` variant that poisons unused kernel stack with `0xdeadbeefdeadbeef`.
- Important symbols/config: computes current stack base via `STACK_SIZE`, then stores the poison pattern up to the current SP.
- Dependencies/integration/risk: used to expose uninitialized stack use; destructive by design and must not be confused with production-safe instrumentation.

## `sources/bpf-next/arch/alpha/lib/divide.S`
- Purpose: software integer division/remainder backend for Alpha, which lacks hardware divide.
- Important symbols/config: one source emits `__div*`/`__rem*`, signed/unsigned, 32/64-bit variants via `DIV` and `INTSIZE` defines; custom ABI uses `$24/$25` as inputs and `$27` as output; bit-at-a-time shift/subtract algorithm.
- Dependencies/integration/risk: compiler/runtime ABI-critical helper; division-by-zero falls through returning zeroed quotient/remainder state, so callers rely on compiler-generated semantics rather than explicit trapping here.

## `sources/bpf-next/arch/alpha/lib/ev6-clear_page.S`
- Purpose: EV6-optimized `clear_page` using `wh64` write hints and more aggressive scheduling.
- Important symbols/config: pre-issues write hints for future cache lines and clears the page in 64-byte blocks.
- Dependencies/integration/risk: selected only with `CONFIG_ALPHA_EV6`; optimized for 21264 memory behavior, so maintainability is lower than the generic version.

## `sources/bpf-next/arch/alpha/lib/ev6-clear_user.S`
- Purpose: EV6-tuned `__clear_user` with detailed pipeline-aware scheduling and `wh64` for large ranges.
- Important symbols/config: keeps exception fixups via `EX`, aligns destination, uses a large unrolled 64-byte clear loop, and carefully updates remaining count after completed stores.
- Dependencies/integration/risk: same semantic role as generic `clear_user`, but much more scheduling-sensitive; comments make the invariants explicit and are part of the implementation’s safety story.

## `sources/bpf-next/arch/alpha/lib/ev6-copy_page.S`
- Purpose: EV6-optimized full-page copy routine with prefetch and write-hinting.
- Important symbols/config: heavy use of `wh64`, read prefetches, and “aeration” nops to avoid EV6 store-queue overflow and cache-index conflict pathologies.
- Dependencies/integration/risk: tightly tuned to 21264 behavior; the comments are essential for understanding why the loop is intentionally slower in instruction density than a naive copy.

## `sources/bpf-next/arch/alpha/lib/ev6-copy_user.S`
- Purpose: EV6-tuned `__copy_user`.
- Important symbols/config: preserves generic semantics (exception-aware source/dest access, byte count in `$0`) but uses different loop shapes for small copies, aligned quad copies, misaligned streams, and byte tails.
- Dependencies/integration/risk: selected by config through the Makefile; semantics must remain identical to the generic usercopy path, so the main study point is matching fault/partial-copy behavior despite extensive scheduling changes.

## `sources/bpf-next/arch/alpha/lib/ev6-csum_ipv6_magic.S`
- Purpose: EV6-scheduled IPv6 pseudo-header checksum implementation.
- Important symbols/config: same logical job as the generic assembly version, but with explicit pipeline notes and an alternate fold strategy mirroring `checksum.c:from64to16()`.
- Dependencies/integration/risk: correctness hinges on matching the generic checksum despite extensive rescheduling; comments document the byte-swap/fold derivation and should be treated as part of the spec.

## `sources/bpf-next/arch/alpha/lib/ev6-divide.S`
- Purpose: EV6-optimized software divide/remainder routines.
- Important symbols/config: same macro-generated symbol set and calling convention as `divide.S`, but with fetch alignment and instruction grouping for 21264.
- Dependencies/integration/risk: must remain ABI-identical to generic division helpers; tuning complexity raises maintenance cost without changing externally visible behavior.

## `sources/bpf-next/arch/alpha/lib/ev6-memchr.S`
- Purpose: EV6/EV67-optimized `memchr`.
- Important symbols/config: bounds length to avoid overflow, replicates the search byte across a quadword, uses `cmpbge` for eight-way compare, and uses `cttz` when `CONFIG_ALPHA_EV67` is available.
- Dependencies/integration/risk: exported libc-style kernel helper; correctness depends on not overreading past the allowed final quadword.

## `sources/bpf-next/arch/alpha/lib/ev6-memcpy.S`
- Purpose: EV6-optimized `memcpy` for aligned and misaligned streams.
- Important symbols/config: fast path requires co-alignment; aligned large copies use an unrolled `wh64` loop; misaligned path aligns destination then assembles aligned stores from unaligned source loads.
- Dependencies/integration/risk: optimized for non-overlapping copies only; overlap is delegated to `memmove`, and the comments note important assumptions about source/destination spacing in the unrolled path.

## `sources/bpf-next/arch/alpha/lib/ev6-memset.S`
- Purpose: EV6-optimized `memset` family (`memset`, `__memset`, `___memset`, `__memset16`, `__constant_c_memset`).
- Important symbols/config: materializes repeated byte/word fill patterns, handles partial-head/partial-tail masking, and uses `wh64` for large aligned runs; duplicated code exists to improve scheduling for constant-byte vs 16-bit patterns.
- Dependencies/integration/risk: multiple near-duplicate entrypoints improve speed but raise maintenance risk; symbol aliases matter for external callers and old module expectations.

## `sources/bpf-next/arch/alpha/lib/ev6-stxcpy.S`
- Purpose: EV6 internal string-copy core used by `strcpy`, `stpcpy`, and `strcat`.
- Important symbols/config: nonstandard internal ABI: input `a0/a1`, return address in `t9`, outputs final-byte bitmask in `t12` and final written-word address in `a0`; separate aligned and unaligned paths avoid overreading source.
- Dependencies/integration/risk: correctness is shared by several public string routines; partial-word termination and unaligned-source safety are the critical study areas.

## `sources/bpf-next/arch/alpha/lib/ev6-stxncpy.S`
- Purpose: EV6 internal bounded string-copy core for `strncpy`, `stpncpy`, and `strncat`.
- Important symbols/config: extends `stxcpy`’s internal ABI with count in `a2`, end-of-count bitmask in `t10`, and remaining word count in `a2`; merges end-of-string and end-of-count handling.
- Dependencies/integration/risk: tricky because it must stop on either count or NUL without overreading and still report enough state for callers to finish padding/termination.

## `sources/bpf-next/arch/alpha/lib/ev67-strcat.S`
- Purpose: EV67 `strcat` that first finds the destination terminator, then jumps into `__stxcpy`.
- Important symbols/config: uses quadword zero-byte search with `cmpbge` and `cttz`; preserves original destination in `$0` for return.
- Dependencies/integration/risk: depends on `__stxcpy` internal ABI; comment explicitly notes the double traversal cost of reading source separately during append.

## `sources/bpf-next/arch/alpha/lib/ev67-strchr.S`
- Purpose: EV67 `strchr` using eight-byte parallel comparisons.
- Important symbols/config: replicates search char across a quadword, masks garbage bytes in the first misaligned word, and uses `cttz` to locate the first matching or terminating byte.
- Dependencies/integration/risk: exported string primitive; correctness hinges on distinguishing “matched char” from “hit NUL first” after the combined compare mask is formed.

## `sources/bpf-next/arch/alpha/lib/ev67-strlen.S`
- Purpose: EV67 `strlen`.
- Important symbols/config: aligned quadword scan with `cmpbge` for zero detection and `cttz` to locate the first zero byte.
- Dependencies/integration/risk: minimal but ABI-visible helper; assumes aligned overreads are acceptable only up to the containing quadword.

## `sources/bpf-next/arch/alpha/lib/ev67-strncat.S`
- Purpose: EV67 `strncat` with bounded append and explicit post-copy NUL handling.
- Important symbols/config: finds destination end, calls `__stxncpy`, then uses returned masks/state to decide whether and where to place a terminator.
- Dependencies/integration/risk: depends heavily on internal return conventions from `__stxncpy`; the semantics intentionally differ from some libc implementations by not writing past `count`.

## `sources/bpf-next/arch/alpha/lib/ev67-strrchr.S`
- Purpose: EV67 `strrchr`.
- Important symbols/config: maintains last seen match address/mask while scanning quadwords; on end-of-string it masks matches after the first NUL and uses `ctlz`/bit arithmetic to recover the final byte offset.
- Dependencies/integration/risk: last-match tracking across blocks is more complex than `strchr`; edge cases are “no match” and matches in the same quadword as the terminator.

## `sources/bpf-next/arch/alpha/lib/fls.c`
- Purpose: exports a 256-byte lookup table used for fast find-last-set style operations.
- Important symbols/config: `__flsm1_tab` stores `fls(x)-1` with `0 -> 0`.
- Dependencies/integration/risk: pure data dependency for bitops; note the deliberate nonstandard zero encoding documented in the comment.

## `sources/bpf-next/arch/alpha/lib/fpreg.c`
- Purpose: runtime helpers to read/write Alpha FP registers in full (`t`) and single (`s`) formats.
- Important symbols/config: exports `alpha_read_fp_reg`, `alpha_write_fp_reg`, `alpha_read_fp_reg_s`, `alpha_write_fp_reg_s`; uses `TS_SAVED_FP`/`TS_RESTORE_FP` to decide between live-register access and saved thread state; EV6/EV67 use integer-FP move instructions instead of memory loads/stores.
- Dependencies/integration/risk: depends on preemption being disabled around live register access; giant switch statements are repetitive but explicit, and any mismatch in saved/live format conversion would be subtle.

## `sources/bpf-next/arch/alpha/lib/memchr.S`
- Purpose: generic assembly `memchr`, originally from glibc, adapted/exported for the kernel.
- Important symbols/config: same broad algorithm as EV6 version: replicate byte, aligned quadword scan with `cmpbge`, binary-search final-byte index from the match mask.
- Dependencies/integration/risk: exported helper with looser scheduling than EV6 code; correctness constraint about not touching beyond the minimum necessary quadwords is explicitly documented.

## `sources/bpf-next/arch/alpha/lib/memcpy.c`
- Purpose: C fallback `memcpy`, optimized via inline asm for aligned/unaligned forward copies.
- Important symbols/config: `__memcpy_aligned_up()` and `__memcpy_unaligned_up()` are the real fast paths; backward helpers exist but public `memcpy()` only uses forward copy; alignment/head/tail work is abstracted through macros.
- Dependencies/integration/risk: overlap-safe behavior is not provided here; the explicit note says the code is written to coax good Alpha codegen, so compiler behavior is part of the design surface.

## `sources/bpf-next/arch/alpha/lib/memmove.S`
- Purpose: overlap-safe move primitive, delegating to `memcpy` when ranges do not overlap.
- Important symbols/config: checks overlap, direction, and co-alignment; forward and backward loops separately handle aligned and misaligned copies; preserves `dest` in `$0` for return.
- Dependencies/integration/risk: depends on `memcpy` sharing GP state (`!samegp` branch comment); backward misaligned paths are byte-oriented and simpler, trading speed for correctness.

## `sources/bpf-next/arch/alpha/lib/memset.S`
- Purpose: generic assembly `memset` family.
- Important symbols/config: builds repeated fill pattern from byte or 16-bit input, handles single-quad partial case, aligned quad loop, and final masked tail; aliases `memset = ___memset`, `__memset = ___memset`.
- Dependencies/integration/risk: small and straightforward compared with EV6 version; symbol aliasing is ABI-relevant for callers/modules.

## `sources/bpf-next/arch/alpha/lib/srm_printk.c`
- Purpose: firmware-console printf helper.
- Important symbols/config: formats into a static `buf[1024]`, counts `\n`, expands them to `\r\n` in-place backward, then calls `srm_puts`.
- Dependencies/integration/risk: depends on SRM console callbacks; buffer is static and fixed-size, so concurrency and overflow behavior rely on the kernel’s historical `vsprintf` expectations rather than local safeguards.

## `sources/bpf-next/arch/alpha/lib/srm_puts.c`
- Purpose: low-level SRM console write helper.
- Important symbols/config: returns early if `callback_init_done` is false; otherwise loops on `callback_puts()` until all bytes are written, masking the firmware return to 32 bits.
- Dependencies/integration/risk: assumes forward progress from firmware writes; if firmware returns zero repeatedly, this loop would not terminate.

## `sources/bpf-next/arch/alpha/lib/stacktrace.c`
- Purpose: crude Alpha stacktrace helper that walks prologues and saved register slots by decoding instructions.
- Important symbols/config: instruction-pattern macros identify stack allocation and saved-register stores; `seek_prologue()`, `stack_increment()`, and `display_stored_regs()` derive the next return PC and frame size from code bytes.
- Dependencies/integration/risk: tightly coupled to compiler-emitted prologue shapes and kernel text layout; fragile on unusual code generation, inline asm, or nonstandard prologues.

## `sources/bpf-next/arch/alpha/lib/strcat.S`
- Purpose: generic `strcat`.
- Important symbols/config: scans for destination NUL using quadword compares and a small bit-search, then branches to `__stxcpy`.
- Dependencies/integration/risk: shares correctness with `__stxcpy`; unlike EV67 version, the final-byte search avoids `cttz` and uses conditional moves for broader CPU support.

## `sources/bpf-next/arch/alpha/lib/strchr.S`
- Purpose: generic `strchr`.
- Important symbols/config: replicates the target byte, masks garbage bytes in the first word, combines target-match and NUL-match masks, then binary-searches the first relevant byte.
- Dependencies/integration/risk: exported helper; main edge case is returning `NULL` when the first relevant byte is NUL rather than the target.

## `sources/bpf-next/arch/alpha/lib/strcpy.S`
- Purpose: thin public wrapper around `__stxcpy`.
- Important symbols/config: saves original destination in `$0`, moves return address to `$23`, and branches to the shared internal string-copy engine.
- Dependencies/integration/risk: almost all behavior lives in `__stxcpy`; this file is mainly ABI glue.

## `sources/bpf-next/arch/alpha/lib/strlen.S`
- Purpose: generic `strlen`.
- Important symbols/config: aligned quadword scan with `cmpbge` for zero detection and a binary-search fallback to locate the byte offset.
- Dependencies/integration/risk: simpler than the EV67 variant but functionally similar; exported helper relied on by many string paths.

## `sources/bpf-next/arch/alpha/lib/strncat.S`
- Purpose: generic bounded append with explicit NUL termination policy.
- Important symbols/config: finds destination end, calls `__stxncpy`, then inspects returned masks/state to decide whether extra termination is needed in the current or next word.
- Dependencies/integration/risk: semantics intentionally avoid libc’s possible `count+1` write; correctness depends on caller-visible state returned from `__stxncpy`.

## `sources/bpf-next/arch/alpha/lib/strncpy.S`
- Purpose: generic bounded copy wrapper around `__stxncpy`, with optional zero-padding of the remaining range.
- Important symbols/config: after `__stxncpy`, it either clears within the last written word or zeroes whole remaining words then a final partial word; returns original destination in `$0`.
- Dependencies/integration/risk: the comment notes it intentionally trims some ANSI weirdness, but the visible implementation still does tail zeroing; the caller-visible behavior should be studied against generic kernel `strncpy` expectations, not libc folklore.

## `sources/bpf-next/arch/alpha/lib/strrchr.S`
- Purpose: generic `strrchr`.
- Important symbols/config: tracks last matched quadword/mask across the scan, masks matches after the terminating NUL, and binary-searches the highest remaining set bit.
- Dependencies/integration/risk: more control-flow-heavy than `strchr`; correctness depends on preserving the last pre-terminator match only.

## `sources/bpf-next/arch/alpha/lib/stxcpy.S`
- Purpose: generic internal NUL-terminated string-copy core shared by several public string routines.
- Important symbols/config: same internal ABI pattern as the EV6 version: `a0/a1` input, `t9` return, `t12` final-byte bitmask, `a0` final word address; separate aligned and unaligned implementations avoid unsafe overreads and preserve enough state for callers.
- Dependencies/integration/risk: central integration point for `strcpy`, `strcat`, and related helpers; partial-word masking and “don’t read too far on unaligned source” logic are the main things to study.
