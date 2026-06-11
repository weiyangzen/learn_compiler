## `sources/bpf-next/arch/sh/kernel/traps.c`
- Purpose: common SH fatal-trap/oops path plus generic trap handlers for debug, BUG, and NMI vectors.
- Important symbols: `die()` serializes oops reporting with `die_lock`, prints regs/modules/stack, taints kernel, optionally `crash_kexec()`/`panic()`, then kills the task; `die_if_kernel()` and `die_if_no_fixup()` gate fatal handling on `user_mode()` and exception-table fixups.
- Dependencies/integration: relies on `search_exception_tables()`, notifier chain `notify_die()`, SH trap macros like `BUILD_TRAP_HANDLER`, `instruction_size()`, and unwinder state via `unwinder_faulted`.
- Risks/study notes: BUG handling rewinds `pc` and inspects instruction memory directly; unwind fallback is triggered by `BUGFLAG_UNWINDER`; NMI path deliberately tolerates unhandled NMIs with a warning instead of always panicking.

## `sources/bpf-next/arch/sh/kernel/traps_32.c`
- Purpose: 32-bit SH exception-side implementation for unaligned accesses, reserved/illegal instructions, FPU emulation hooks, and trap-vector installation.
- Important symbols: `handle_unaligned_ins()` emulates many SH load/store forms; `handle_unaligned_access()` also handles branch-delay-slot cases and updates `pc`/`pr`; `do_address_error()` chooses user SIGBUS/fixup vs kernel emulation/death; `trap_init()` installs per-vector handlers.
- Dependencies/integration: uses `mem_access` wrappers to switch between user and nofault-kernel copies, perf events for alignment faults, `do_fpu_inst()` from math emulation, DSP enable-on-demand, kprobe illegal-slot handling, and exception-vector helpers.
- Risks/study notes: branch/delay-slot logic is architecture-specific and easy to regress; comments note 16/32-bit mixed instruction streams are unsupported; user/kernel behavior is policy-driven through unaligned-fixup infrastructure.

## `sources/bpf-next/arch/sh/kernel/unwinder.c`
- Purpose: runtime arbitration among registered SH stack unwinders.
- Important symbols: built-in fallback unwinder `stack_reader`; `unwinder_register()` inserts unwinders by rating; `unwind_stack()` downgrades to a lower-rated unwinder if `unwinder_faulted` was set.
- Dependencies/integration: depends on `struct unwinder`/`stacktrace_ops` ABI from `asm/unwinder.h`; `traps.c` sets `unwinder_faulted` on BUGs marked with `BUGFLAG_UNWINDER`.
- Risks/study notes: `select_unwinder()` returns `NULL` if best equals `curr_unwinder`, but `unwinder_register()` assigns that result directly, so the visible code suggests a possible `curr_unwinder = NULL` bug on no-op registrations.

## `sources/bpf-next/arch/sh/kernel/vmcore_info.c`
- Purpose: exports SH-specific crash-dump metadata into vmcoreinfo.
- Important symbols/config: under `CONFIG_NUMA` it records `node_data` symbol/length; under `CONFIG_X2TLB` it emits config presence.
- Dependencies/integration: consumed by kdump/crash analysis tooling through generic `VMCOREINFO_*` macros.
- Risks/study notes: intentionally minimal; usefulness depends on matching crash tools understanding these exported fields.

## `sources/bpf-next/arch/sh/kernel/vmlinux.lds.S`
- Purpose: main SH kernel linker script controlling virtual layout, special sections, and discard rules.
- Important symbols/config: start address derives from `PAGE_OFFSET`, `MEMORY_OFFSET`, `PHYSICAL_OFFSET`, `CONFIG_ZERO_PAGE_OFFSET`; exports `_text`, `_etext`, `_sdata`, `_edata`, `__init_begin/end`, `__bss_start/stop`, `_end`.
- Dependencies/integration: pulls in common SH linker macros (`HEAD_TEXT`, `EXCEPTION_TABLE`, `RO_DATA`, `RW_DATA`, `PERCPU_SECTION`, `DISCARDS`) and preserves `.exit.text` at link time because `__bug_table` may reference it.
- Risks/study notes: layout directly affects trap tables, fixmap assumptions, and boot mappings; `MEMORY_OFFSET` changes with `CONFIG_PMB`, so boot-time physical/virtual assumptions are split by config.

## `sources/bpf-next/arch/sh/kernel/vsyscall/Makefile`
- Purpose: builds the SH vDSO/vsyscall image, symbol mirror object, and embedded binary blobs.
- Important symbols/config: `vsyscall-trapa.so` is linked with a special linker script; `vsyscall-dummy.o` is a relocatable mirror of DSO layout; `vsyscall-syms.o` uses `ld -R` to expose DSO symbols to kernel code.
- Dependencies/integration: feeds `vsyscall-syscall.S` `.incbin` and `vsyscall.c` symbol boundaries; uses Kbuild target registration and exported `CPPFLAGS_vsyscall.lds`.
- Risks/study notes: build is highly layout-sensitive; symbol parity between `.so` and dummy relocatable object is essential for kernel-side references.

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-note.S`
- Purpose: emits ELF note metadata into the vDSO image.
- Important symbols: macro pair `ASM_ELF_NOTE_BEGIN/END`; exports a `.note.kernel-version` note with `UTS_SYSNAME` and `LINUX_VERSION_CODE`.
- Dependencies/integration: linked into the one-page shared object via `vsyscall.lds.S`.
- Risks/study notes: strictly ABI-facing metadata; padding/alignment must remain ELF-note compliant.

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-sigreturn.S`
- Purpose: implements vDSO signal trampoline entry points and unwind metadata.
- Important symbols: `__kernel_sigreturn` and `__kernel_rt_sigreturn` load syscall number into `r3`, execute `trapa #0x10`, and include `.eh_frame` FDEs/CIE for unwinding.
- Dependencies/integration: included into `vsyscall-trapa.S`; syscall numbers come from `asm/unistd.h`; these symbols are exported by the vDSO version script.
- Risks/study notes: exact instruction sequence and alignment are ABI-visible to libc/signal restoration; unwind data must stay synchronized with text labels.

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-syscall.S`
- Purpose: embeds the linked vDSO binary into the kernel image as init data.
- Important symbols: `vsyscall_trapa_start`/`vsyscall_trapa_end` bracket the `.incbin` of `vsyscall-trapa.so`.
- Dependencies/integration: `vsyscall.c` copies this byte range into an allocated page at boot.
- Risks/study notes: path and binary naming are hardwired; mismatch with Makefile outputs breaks runtime vDSO setup.

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-trapa.S`
- Purpose: assembly source for the actual SH vDSO syscall gateway plus inclusion of signal trampolines.
- Important symbols: `__kernel_vsyscall` is just `trapa #0x10` plus `nop`; also defines `.eh_frame` unwind info and includes `vsyscall-sigreturn.S`.
- Dependencies/integration: linked by `vsyscall.lds.S`; exported symbols become user ABI.
- Risks/study notes: deliberately tiny ABI stub; any instruction reordering changes user-visible entrypoint semantics.

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall.c`
- Purpose: boot/runtime support for mapping one-page SH vDSO into processes and exposing a sysctl/bootparam toggle.
- Important symbols/config: `vdso_enabled` bootparam/sysctl; `vsyscall_init()` allocates a page and copies embedded image; `arch_setup_additional_pages()` installs `[vdso]` special mapping and stores `mm->context.vdso`.
- Dependencies/integration: consumes `vsyscall_trapa_start/end`; uses `_install_special_mapping()`, `get_unmapped_area()`, and `arch_vma_name()` to label the VMA.
- Risks/study notes: visible code does not check `vdso_enabled` in `arch_setup_additional_pages()`, so the knob may only be informational unless used elsewhere; mapping permissions include `VM_MAYWRITE` even though actual VMA is read/exec.

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall.lds.S`
- Purpose: linker script for the one-page SH vDSO shared object.
- Important symbols/config: entrypoint `__kernel_vsyscall`; forces dynamic sections, text, notes, unwind data, and useless writable sections into one read/exec PT_LOAD; version script exports only `__kernel_vsyscall`, `__kernel_sigreturn`, and `__kernel_rt_sigreturn`.
- Dependencies/integration: used both for `-shared` and `-r` links, hence the fixed `. = 0x400` gap for dynamic symbol tables.
- Risks/study notes: page-size/layout budget is tight; PHDR choices are explicit to keep a single read-only load segment.

## `sources/bpf-next/arch/sh/lib/Makefile`
- Purpose: selects SH-specific low-level library objects and CPU-specific overrides.
- Important symbols/config: chooses SH4-specialized `memcpy`/`memset`, multiple division implementations, optional `copy_page.o`, `__clear_user.o`, and `mcount.o`.
- Dependencies/integration: feeds arch runtime helpers and libgcc replacement routines into the kernel build based on CPU/config choices.
- Risks/study notes: build-time selection is performance-critical and ABI-sensitive for compiler-emitted helper names like `__udivsi3`.

## `sources/bpf-next/arch/sh/lib/__clear_user.S`
- Purpose: optimized user-memory zeroing with exception-table recovery.
- Important symbols: `__clear_user` clears unaligned head, aligned 32-byte body, and tail; `.Lbad_clear_user` returns uncopied byte count on fault; `__ex_table` maps each store site to the recovery label.
- Dependencies/integration: used by uaccess paths; SH4 uses `movca.l` for first cacheline store.
- Risks/study notes: return value semantics are “bytes remaining”, not errno; correctness depends on exception table entries matching every faultable store.

## `sources/bpf-next/arch/sh/lib/ashiftrt.S`
- Purpose: fixed-count arithmetic right-shift helper entry table for `r4`.
- Important symbols: exports `__ashiftrt_r4_0` through `_32`, with fall-through instruction sharing.
- Dependencies/integration: compiler/libgcc-style helper used by generated code on SH.
- Risks/study notes: label chaining is dense but intentional; `_31/_32` use `rotcl/subc` to synthesize full-sign-fill results.

## `sources/bpf-next/arch/sh/lib/ashlsi3.S`
- Purpose: variable-count 32-bit left-shift helper.
- Important symbols: `__ashlsi3`/`__ashlsi3_r0` mask count to 0..31, index a byte jump table, then execute an optimized shift sequence.
- Dependencies/integration: replaces libgcc runtime helper expected by compiler output.
- Risks/study notes: shift count modulo 32 is explicit; dispatch relies on `mova`/relative byte offsets, so code placement must preserve range.

## `sources/bpf-next/arch/sh/lib/ashrsi3.S`
- Purpose: variable-count 32-bit arithmetic right-shift helper.
- Important symbols: `__ashrsi3`/`__ashrsi3_r0` use a jump table and specialized fall-through sequences including sign-extension shortcuts for 16/24-bit cases.
- Dependencies/integration: compiler-emitted signed shift helper.
- Risks/study notes: same layout sensitivity as other jump-table helpers; `_31` returns all-sign bits via `rotcl/subc`.

## `sources/bpf-next/arch/sh/lib/checksum.S`
- Purpose: hand-optimized IP checksum and checksum-copy primitives for SH.
- Important symbols: `csum_partial` handles alignment and large unrolled loops; `csum_partial_copy_generic` copies and checksums with exception recovery via `EXC` macro and `.fixup` returning zero on fault.
- Dependencies/integration: networking stack checksum fast paths and fault-tolerant copy/checksum helper.
- Risks/study notes: endianness branches affect byte packing; exception path returns `0` rather than partial checksum, so callers must know helper semantics.

## `sources/bpf-next/arch/sh/lib/copy_page.S`
- Purpose: optimized page copy and fault-tolerant `__copy_user` implementation.
- Important symbols: `copy_page` copies `PAGE_SIZE` in 32-byte bursts; `__copy_user` has alignment-specialized paths (`.L_dest00`, `.L_dest10`, `.L_dest01/.L_dest11`) plus exception-table based remaining-byte returns.
- Dependencies/integration: core page copy/uaccess hot paths; SH4 uses `movca.l` for cache-friendly stores.
- Risks/study notes: alignment-specialized code is intricate and endian-dependent; exception unwinding restores saved registers and returns “bytes not copied”.

## `sources/bpf-next/arch/sh/lib/delay.c`
- Purpose: busy-wait delay loop calibration helpers.
- Important symbols: `__delay()` contains an 8-byte alignment workaround for ST40-300 timing; `__const_udelay()` scales by `loops_per_jiffy`; `__udelay()` and `__ndelay()` provide public time-unit wrappers.
- Dependencies/integration: generic delay API, per-CPU `cpu_data[].loops_per_jiffy`.
- Risks/study notes: timing depends on inline asm and CPU quirks; the alignment comment is hardware-specific and easy to lose in refactors.

## `sources/bpf-next/arch/sh/lib/div64-generic.c`
- Purpose: generic wrapper implementing `__div64_32()` in terms of assembly quotient helper `__xdiv64_32()`.
- Important symbols: computes quotient, derives remainder as `*xp - q * y`, stores quotient back through pointer.
- Dependencies/integration: used when generic 64/32 division helper is needed by kernel C code.
- Risks/study notes: assumes `__xdiv64_32()` exact quotient semantics; multiplication-based remainder avoids duplicating divide logic.

## `sources/bpf-next/arch/sh/lib/div64.S`
- Purpose: assembly implementation of 64-bit by 32-bit unsigned division quotient helper.
- Important symbols: `__xdiv64_32` splits high/low words by endianness, conditionally pre-divides high half, then runs 32 `div1` iterations for each stage.
- Dependencies/integration: backing routine for `__div64_32()` wrapper.
- Risks/study notes: endian register packing matters; quotient is returned across `r0/r1` layout depending on build endianness.

## `sources/bpf-next/arch/sh/lib/io.c`
- Purpose: concrete SH implementations of longword raw I/O string helpers.
- Important symbols: `__raw_readsl()` aligns destination then performs an unrolled 32-byte read burst; `__raw_writesl()` streams longword writes in a tight loop.
- Dependencies/integration: exports symbols for generic I/O APIs/macros from `linux/io.h`.
- Risks/study notes: assembly assumes repeated reads from one MMIO address; destination alignment affects fast-path entry.

## `sources/bpf-next/arch/sh/lib/libgcc.h`
- Purpose: local type definitions supporting bundled libgcc-style arithmetic helpers.
- Important symbols: `word_type`, endian-specific `struct DWstruct`, and `DWunion` for split 64-bit access.
- Dependencies/integration: included by arithmetic helper sources that mimic libgcc internals.
- Risks/study notes: endian branch is mandatory; wrong packing breaks multiword arithmetic routines.

## `sources/bpf-next/arch/sh/lib/lshrsi3.S`
- Purpose: variable-count 32-bit logical right-shift helper.
- Important symbols: `__lshrsi3`/`__lshrsi3_r0` dispatch via a byte jump table to optimized shift sequences.
- Dependencies/integration: compiler runtime helper for unsigned shifts.
- Risks/study notes: structurally mirrors `ashlsi3.S`; semantics differ only in zero-fill behavior.

## `sources/bpf-next/arch/sh/lib/mcount.S`
- Purpose: SH function tracing entry code for `mcount`, dynamic ftrace, graph tracing, and optional stack-debug checks.
- Important symbols: `MCOUNT_ENTER/LEAVE`, `_mcount`/`mcount`, `ftrace_caller`, `ftrace_stub`, `ftrace_graph_caller`, `return_to_handler`, and optional `stack_panic`.
- Dependencies/integration: tied tightly to `asm/ftrace.h`, function tracer configs, stack layout, and dynamic patching expectations.
- Risks/study notes: comments explicitly warn that label placement near `.Lftrace_stub` is fixed for block replacement; stack-debug checks can panic on low/invalid SP.

## `sources/bpf-next/arch/sh/lib/memchr.S`
- Purpose: bytewise `memchr()` for SH.
- Important symbols: returns pointer in `r0`, or null if count expires.
- Dependencies/integration: standard libc-style kernel helper.
- Risks/study notes: simple loop with signed-byte normalization of search char via `exts.b`.

## `sources/bpf-next/arch/sh/lib/memcpy-sh4.S`
- Purpose: heavily optimized SH4 `memcpy()` with many alignment-specific fast paths and cacheline-aware bulk copies.
- Important symbols: cases `.Lcase00`, `.Lcase0/.Lcase0b`, `.Lcase1`, `.Lcase2/.Lcase2b`, `.Lcase3`; uses `movca.l` and large-register bursts for aligned/cacheline cases.
- Dependencies/integration: selected by `arch/sh/lib/Makefile` for `CONFIG_CPU_SH4`.
- Risks/study notes: performance code is complex and endian-specific; assumes non-overlap; many backward-copy style invariants are encoded in pointer math and comments.

## `sources/bpf-next/arch/sh/lib/memcpy.S`
- Purpose: generic SH `memcpy()` using backward-copying alignment strategies.
- Important symbols: jump table selects `case0..case3` based on source/dest alignment modulo 4; small copies fall back to byte loop.
- Dependencies/integration: default `memcpy` when SH4 specialization is not selected.
- Risks/study notes: still assumes non-overlap; code copies from the end toward the beginning to simplify misalignment handling.

## `sources/bpf-next/arch/sh/lib/memmove.S`
- Purpose: overlap-safe memory move.
- Important symbols: if `dst > src`, jumps to `memcpy` because that implementation copies in decreasing order; otherwise performs forward-copy logic with alignment jump table.
- Dependencies/integration: depends on the chosen `memcpy` semantics being backward-copying.
- Risks/study notes: the `memcpy` delegation is only safe because of that implementation detail; changing `memcpy` direction would silently break overlap handling.

## `sources/bpf-next/arch/sh/lib/memset-sh4.S`
- Purpose: SH4-optimized `memset()`.
- Important symbols: aligns destination, splats byte value to 32 bits, uses cacheline-sized `movca.l` bursts for large fills, then 8-byte and byte tails.
- Dependencies/integration: selected for SH4 builds.
- Risks/study notes: end pointer/backward-store style means reading flow is less obvious; large-loop threshold and alignment are tuned for cache behavior.

## `sources/bpf-next/arch/sh/lib/memset.S`
- Purpose: generic SH `memset()`.
- Important symbols: builds repeated word pattern in `r5`, performs 8-byte loop then byte tail.
- Dependencies/integration: default non-SH4 implementation.
- Risks/study notes: much simpler than SH4 variant; still uses end-pointer decrement style.

## `sources/bpf-next/arch/sh/lib/movmem.S`
- Purpose: libgcc-compatible block move routines for fixed-size/multiple-of-word copies.
- Important symbols: `__movmem`, aliases `__movstr*`, numerous entrypoints like `__movmemSI64`, `__movmemSI12_i4`, and even/odd alignment helpers.
- Dependencies/integration: compiler helper support for structure copies/string ops.
- Risks/study notes: many entrypoints intentionally fall through; size/count conventions are non-obvious from call ABI alone.

## `sources/bpf-next/arch/sh/lib/strlen.S`
- Purpose: optimized `strlen()` with initial byte alignment fixup and 32-bit zero-byte detection.
- Important symbols: uses `cmp/str` against zero longwords, then pinpoints the exact terminating byte.
- Dependencies/integration: common kernel string helper.
- Risks/study notes: big-endian path byte-swaps the matching longword before final byte checks.

## `sources/bpf-next/arch/sh/lib/udiv_qrnnd.S`
- Purpose: 16-bit subroutine used by multiword unsigned division logic.
- Important symbols: `__udiv_qrnnd_16` computes quotient/remainder fragments with fast path and `.Lots` fallback when high word exceeds divisor high part.
- Dependencies/integration: supports libgcc-style long division macros/helpers.
- Risks/study notes: register contract is entirely implicit in comments; not a general public API.

## `sources/bpf-next/arch/sh/lib/udivsi3.S`
- Purpose: unsigned 32-bit division helper using `div1` sequences and separate small/large divisor strategies.
- Important symbols: `__udivsi3`, local routines `div8`, `div7`, `divx4`.
- Dependencies/integration: compiler runtime helper for division on SH without relying on hardware FPU.
- Risks/study notes: algorithm branches on divisor fitting in 16 bits; calling convention saves/restores `pr` manually.

## `sources/bpf-next/arch/sh/lib/udivsi3_i4i-Os.S`
- Purpose: moderately size-optimized SH4 division helpers, jointly covering unsigned and signed division.
- Important symbols: `__udivsi3_i4i`, `__sdivsi3_i4i`, small/large divisor paths, `negate_result` trampoline.
- Dependencies/integration: selected under `CONFIG_CC_OPTIMIZE_FOR_SIZE`; exports aliases `__udivsi3_i4`, `__sdivsi3_i4`, `__sdivsi3`.
- Risks/study notes: compactness comes from shared control flow and saved-return-address tricks; comments note lingering latency when restoring `r2`.

## `sources/bpf-next/arch/sh/lib/udivsi3_i4i.S`
- Purpose: faster SH4 signed/unsigned division implementation using lookup tables for small divisors and specialized larger-divisor paths.
- Important symbols: `__udivsi3_i4i`, `__sdivsi3_i4i`, `div_table_clz`, `div_table_ix`, `div_table_inv`, and paths like `udiv_le128`, `udiv_ge64k`, `div_r8`.
- Dependencies/integration: preferred SH3/SH4 division helper when not optimizing for size.
- Risks/study notes: table-driven approximations and endian byte-slot constants make this easy to break; division-by-zero intentionally routes into an unaligned/bad access via table comment, so behavior is non-graceful.

## `sources/bpf-next/arch/sh/math-emu/Makefile`
- Purpose: builds the SH software floating-point emulator.
- Important symbols/config: only `math.o` is produced.
- Dependencies/integration: enabled when trap handlers route reserved instructions to `do_fpu_inst()`.
- Risks/study notes: very small build surface, but the single object is a large ISA interpreter.

## `sources/bpf-next/arch/sh/math-emu/math.c`
- Purpose: software emulation for SH FPU instructions, operating on saved per-thread soft-FPU state.
- Important symbols: extensive register/FPSCR access macros; arithmetic/comparison helpers like `fadd`, `fsub`, `fmul`, `fdiv`, `fcmp_*`; move/conversion ops; decoder tables `fnxd[]` and `fnmx[]`; public `do_fpu_inst()`.
- Dependencies/integration: called from reserved/illegal-slot trap handling; uses soft-fp headers, `task->thread.xstate->softfpu`, perf emulation-fault accounting, and user memory accessors for FMOV/sysreg transfer forms.
- Risks/study notes: several instructions are stubs (`ftrv`, `fsqrt`, `fipr`, `fsca`, `fsrra`) that print and return success-like `0`; emulation correctness depends heavily on `FPSCR_PR/SZ/FR` bank-selection macros and endian packing helpers.

## `sources/bpf-next/arch/sh/math-emu/sfp-util.h`
- Purpose: soft-fp support macros adapted from glibc `longlong.h`.
- Important symbols: multiword add/subtract macros, `umul_ppmm`, `udiv_qrnnd`, low/high-part helpers, and a local `abort()` macro that just `return 0`.
- Dependencies/integration: included by the SH math emulator and soft-fp internals.
- Risks/study notes: the `abort()` override is nonstandard and suppresses hard failure paths, which can hide unsupported cases in emulation code.

## `sources/bpf-next/arch/sh/mm/Kconfig`
- Purpose: SH memory-management configuration surface for MMU/NOMMU, addressing modes, vDSO, NUMA, page sizes, hugepages, and cache modes.
- Important symbols/config: `MMU`, `NOMMU`, `PAGE_OFFSET`, `MEMORY_START/SIZE`, `PMB`, `X2TLB`, `VSYSCALL`, `NUMA`, hugepage-size choice, cache mode choice, `SH7705_CACHE_32KB`.
- Dependencies/integration: drives large parts of arch/mm build selection and runtime layout, including linker-script offsets, cache implementation choice, and ioremap/PMB availability.
- Risks/study notes: several defaults are hardware-family-specific; `PMB` selects 32-bit physical addressing; `VSYSCALL` is limited to MMU+SH3/SH4.

## `sources/bpf-next/arch/sh/mm/Makefile`
- Purpose: selects SH MM objects by CPU family and config.
- Important symbols/config: core objects plus cache implementations, MMU/NOMMU split, debugfs features, TLB backends, hugepage/PMB/NUMA/ioremap_fixed/uncached/sram support.
- Dependencies/integration: build-time dispatch layer for the entire arch/sh MM subsystem.
- Risks/study notes: `mmu-y` starts with `nommu.o extable_32.o`, then `CONFIG_MMU` overrides with a different set; debugfs/TLB objects are family-gated.

## `sources/bpf-next/arch/sh/mm/alignment.c`
- Purpose: tracks unaligned-access statistics and exposes policy/control interfaces.
- Important symbols: counters `se_user/se_sys/...`; policy flags `se_usermode`, `se_kernmode_warn`; `unaligned_user_action()`, `get_unalign_ctl()`, `set_unalign_ctl()`, and `/proc/cpu/alignment` handlers.
- Dependencies/integration: trap code increments counters and consults action policy; task thread flags can override global behavior.
- Risks/study notes: comments define valid/invalid bit combinations, but writes accept raw `'0'..'5'`; procfs error handling leaks created `/proc/cpu` directory if second file creation fails.

## `sources/bpf-next/arch/sh/mm/asids-debugfs.c`
- Purpose: debugfs dump of process PID to ASID mappings.
- Important symbols: `asids_debugfs_show()` iterates task list and prints `cpu_asid()` for each mm-bearing process.
- Dependencies/integration: tied to `arch_debugfs_dir`, tasklist lock, and MMU context helpers.
- Risks/study notes: reports ASIDs for the current CPU only; intended as debugging aid, not a stable ABI.

## `sources/bpf-next/arch/sh/mm/cache-debugfs.c`
- Purpose: debugfs introspection of L1 cache tags/validity.
- Important symbols: `cache_debugfs_show()` switches to uncached mode, inspects CCR, dumps way/line tags for I-cache or D-cache.
- Dependencies/integration: depends on CPU cache geometry in `current_cpu_data` and direct reads of cache address arrays.
- Risks/study notes: intentionally perturbs execution mode; only valid/dirty-ish tag bits are shown, not data contents.

## `sources/bpf-next/arch/sh/mm/cache-j2.c`
- Purpose: cache flush backend for J2 CPUs using per-CPU CCR MMIO registers.
- Important symbols: `j2_ccr_base`; flush helpers write `CACHE_ENABLE` with `ICACHE_FLUSH`/`DCACHE_FLUSH`; `j2_cache_init()` installs all local flush hooks.
- Dependencies/integration: selected by `boot_cpu_data.type == CPU_J2`.
- Risks/study notes: flush helpers iterate `for_each_possible_cpu`, not online CPUs, assuming mapped CCR space for all possible CPUs.

## `sources/bpf-next/arch/sh/mm/cache-sh2.c`
- Purpose: SH-2 cache maintenance backend.
- Important symbols: `sh2__flush_wback_region`, `sh2__flush_purge_region`, `sh2__flush_invalidate_region`; `sh2_cache_init()` wires global function pointers.
- Dependencies/integration: uses cache address array/tag matching and CCR invalidate for writeback-cache builds.
- Risks/study notes: writeback invalidation falls back to global invalidate because SH-2 lacks per-line invalidation; correctness depends on tag compare against physical-address mask.

## `sources/bpf-next/arch/sh/mm/cache-sh2a.c`
- Purpose: SH-2A cache maintenance backend with ranged D/I flushes and full-cache thresholds.
- Important symbols: `MAX_OCACHE_PAGES/MAX_ICACHE_PAGES`, `sh2a_flush_oc_line()`, `sh2a_invalidate_line()`, and installed flush hooks.
- Dependencies/integration: uses uncached mode, direct array access, and optional writeback handling.
- Risks/study notes: large ranges fall back to whole-cache operations; D-cache and I-cache thresholds are separate and tuned constants.

## `sources/bpf-next/arch/sh/mm/cache-sh3.c`
- Purpose: SH-3 cache maintenance backend.
- Important symbols: `sh3__flush_wback_region`, `sh3__flush_purge_region`; invalidate is aliased to purge.
- Dependencies/integration: relies on `__pa(v)` plus way-by-way tag matching for writeback.
- Risks/study notes: comments question whether writeback-only is worthwhile; invalidate cannot avoid writeback in this implementation.

## `sources/bpf-next/arch/sh/mm/cache-sh4.c`
- Purpose: main SH-4 cache backend, handling aliasing, page/range flushes, icache invalidation, and per-page coherency work.
- Important symbols: `sh4_flush_icache_range`, `sh4_flush_dcache_folio`, `sh4_flush_cache_mm/page/range`, `flush_cache_one()`, `__flush_cache_one()`, `flush_dcache_all()`, `flush_icache_all()`, `sh4_cache_init()`.
- Dependencies/integration: depends on cache geometry, `kmap_coherent`/`kmap_atomic`, folio flags like `PG_dcache_clean`, and low-level cache instructions from `asm/cache_insns.h`.
- Risks/study notes: alias handling is central; `flush_cache_page()` conditionally uses coherent mappings for foreign ASIDs; uncached execution is required for some cache-array operations.

## `sources/bpf-next/arch/sh/mm/cache-sh7705.c`
- Purpose: specialized cache backend for SH7705 parts with 32KB synonym-prone cache.
- Important symbols: `cache_wback_all()`, `__flush_dcache_page()`, installed hooks for icache range, dcache folio, cache page/all/range, and icache folio.
- Dependencies/integration: selected when SH3 family plus `CPU_SH7705` and 512 dcache sets.
- Risks/study notes: scans whole cache for matching physical page when invalidating aliases; comments note odd user-visible failures without extra icache flush support.

## `sources/bpf-next/arch/sh/mm/cache-shx3.c`
- Purpose: SH-X3 cache feature enablement.
- Important symbols: `CCR_CACHE_SNM` hardware synonym avoidance and `CCR_CACHE_IBE` I-cache invalidation broadcast; `shx3_cache_init()` toggles these in CCR.
- Dependencies/integration: invoked after SH4 cache init for SH7786/SHX3 types.
- Risks/study notes: enabling hardware synonym avoidance rewrites `boot_cpu_data.*cache.n_aliases` to zero, changing later software cache-coherency behavior.

## `sources/bpf-next/arch/sh/mm/cache.c`
- Purpose: common cache API glue, per-CPU dispatch, alias accounting, and high-level copy/flush helpers.
- Important symbols: function-pointer hooks `local_flush_*` and `__flush_*`; `cacheop_on_each_cpu()`; user-page copy helpers; `cpu_cache_init()` chooses backend and computes alias masks.
- Dependencies/integration: central integration point for all cache backends, MM page-copy helpers, coherent kmap, SMP flush dispatch, and folio alias tracking.
- Risks/study notes: SHX3 cross-core IPI flushing is conditional; alias-clean bit handling (`PG_dcache_clean`) is subtle and shared across copy/update paths; disabled-cache case leaves no-op hooks installed.

## `sources/bpf-next/arch/sh/mm/consistent.c`
- Purpose: allocates coherent DMA memory chunks and exposes them as platform resources, with command-line overrides.
- Important symbols: `platform_resource_setup_memory()`, `memchunk_cmdline_override()`, early `memchunk.` bootarg accepter.
- Dependencies/integration: used by platform code to append memory resources backed by `dma_alloc_coherent()`.
- Risks/study notes: assumes the last resource slot is free; command-line parsing is ad hoc string scanning of `boot_command_line`.

## `sources/bpf-next/arch/sh/mm/extable_32.c`
- Purpose: SH exception-table fixup helper.
- Important symbols: `fixup_exception()` searches exception tables by `regs->pc` and rewrites `pc` to fixup target.
- Dependencies/integration: used by fault/trap code for recoverable kernel access faults.
- Risks/study notes: minimal glue; behavior assumes faulting PC is the lookup key.

## `sources/bpf-next/arch/sh/mm/fault.c`
- Purpose: MMU page-fault handler for SH, including vmalloc faults, signal conversion, and kernel oops path.
- Important symbols: `show_pte()`, `vmalloc_fault()`, `no_context()`, `mm_fault_error()`, `access_error()`, and `do_page_fault()`.
- Dependencies/integration: uses kprobes, trapped-I/O recovery, exception-table fixups, `handle_mm_fault()`, `lookup_exception_vector()`, and SH fault-code bits like `FAULT_CODE_WRITE/ITLB`.
- Risks/study notes: kernel-space vmalloc faults are handled locklessly against `init_mm`; `show_pte()` avoids highmem PTE dereference; fault retry and lock-release handling tracks modern `VM_FAULT_*` semantics carefully.

## `sources/bpf-next/arch/sh/mm/flush-sh4.c`
- Purpose: SH4 fast implementations for region writeback/purge/invalidate using cache instructions.
- Important symbols: `sh4__flush_wback_region`, `sh4__flush_purge_region`, `sh4__flush_invalidate_region`, `sh4__flush_region_init()`.
- Dependencies/integration: installed by `sh4_cache_init()` into common `__flush_*` hooks.
- Risks/study notes: loops are unrolled eight lines at a time; uses `register_align(start)` and cache-line rounding, so callers must pass byte sizes.

## `sources/bpf-next/arch/sh/mm/hugetlbpage.c`
- Purpose: HugeTLB page-table traversal/allocation helpers.
- Important symbols: `huge_pte_alloc()` and `huge_pte_offset()` walk pgd→p4d→pud→pmd→pte_huge.
- Dependencies/integration: hooks into generic hugetlb code for SH.
- Risks/study notes: logic is straightforward; no architecture-specific hugepage encoding appears here beyond using huge PTE allocators.

## `sources/bpf-next/arch/sh/mm/init.c`
- Purpose: SH memory initialization from memblock setup through paging/fixmap/kmap bootstrapping and final memory-layout reporting.
- Important symbols: `generic_mem_init()`, weak `plat_mem_setup()`, fixmap helpers `__set_fixmap/__clear_fixmap`, `page_table_range_init()`, `paging_init()`, `mem_init()`, `swapper_pg_dir`.
- Dependencies/integration: coordinates memblock, NUMA/node setup, PMB/uncached/ioremap_fixed init, cache init, zero page flush, and `vsyscall_init()`.
- Risks/study notes: early reservations depend on linker symbols and `CONFIG_ZERO_PAGE_OFFSET`; kernel itself is not TLB-mapped because P1 permanently maps it; fixmap population is done before normal allocators.

## `sources/bpf-next/arch/sh/mm/ioremap.c`
- Purpose: SH `ioremap_prot()`/`iounmap()` front-end with 29-bit direct-segment shortcuts, early fixmap fallback, PMB remapping, and generic page-table fallback.
- Important symbols: `__ioremap_29bit()`, `ioremap_prot()`, `iomapping_nontranslatable()`, `iounmap()`.
- Dependencies/integration: integrates trapped-I/O remaps, fixed mappings before `mem_init_done`, PMB mappings, and generic ioremap.
- Risks/study notes: whether an address needs page tables depends heavily on `CONFIG_29BIT`, segment class, and PTEA attributes; `iounmap()` must distinguish fixed, PMB, and generic mappings.

## `sources/bpf-next/arch/sh/mm/ioremap.h`
- Purpose: local interface for early fixed ioremap support.
- Important symbols: `ioremap_fixed()`, `iounmap_fixed()`, `ioremap_fixed_init()`, or BUG/`-EINVAL` stubs when `CONFIG_IOREMAP_FIXED` is off.
- Dependencies/integration: used by `ioremap.c` and early MM init.
- Risks/study notes: header guard has a typo-like name `_IORMEMAP`; functionality is intentionally compile-time gated.

## `sources/bpf-next/arch/sh/mm/ioremap_fixed.c`
- Purpose: early-boot fixed-slot IO remapping before regular ioremap/page-table infrastructure is available.
- Important symbols: `struct ioremap_map`, `ioremap_maps[]`, `ioremap_fixed_init()`, `ioremap_fixed()`, `iounmap_fixed()`.
- Dependencies/integration: uses fixmap slots `FIX_IOREMAP_BEGIN...`, wired PTEs via `__set_fixmap()`, and page rounding/alignment.
- Risks/study notes: capacity is bounded by `FIX_N_IOREMAPS`; slot allocation is linear and stateful, with no locking because it is early-boot oriented.

## `sources/bpf-next/arch/sh/mm/kmap.c`
- Purpose: coherent colored kmap support for alias-sensitive caches.
- Important symbols: cached `kmap_coherent_pte`, `kmap_coherent()`, `kunmap_coherent()`.
- Dependencies/integration: fixmap-based mapping indexed by page color and CPU, used by cache/user-page copy paths when alias cleanliness matters.
- Risks/study notes: requires `PG_dcache_clean` invariant from caller; `kunmap_coherent()` always purges the region before clearing PTE, which is expensive but keeps coherence simple.

## `sources/bpf-next/arch/sh/mm/mmap.c`
- Purpose: SH mmap layout policy, especially cache-color alignment for shared/file mappings, plus phys-range validation helpers.
- Important symbols: `shm_align_mask`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `COLOUR_ALIGN()`, `protection_map`.
- Dependencies/integration: used by generic mmap code on MMU builds; color alignment depends on cache alias mask and `pgoff`.
- Risks/study notes: `MAP_FIXED|MAP_SHARED` can be rejected if color constraints are violated; top-down allocator falls back bottom-up on failure.

## `sources/bpf-next/arch/sh/mm/nommu.c`
- Purpose: NOMMU stubs and simple memcpy/memset-backed page helpers.
- Important symbols: trivial `copy_page`, `__copy_user`, `__clear_user`; many MMU/TLB/fixmap/kmap functions `BUG()`.
- Dependencies/integration: linked for MMU-less SH builds.
- Risks/study notes: many APIs exist only to satisfy common call sites and will crash if used unexpectedly; reflects a hard split between MMU and NOMMU codepaths.

## `sources/bpf-next/arch/sh/mm/numa.c`
- Purpose: NUMA node boot-memory setup for extra SH memory blocks.
- Important symbols: `setup_bootmem_node()` bolts PMB mapping, adds memblock range, allocates node-local `pglist_data`, and marks node online.
- Dependencies/integration: used by platform/arch code to register additional nodes beyond node 0.
- Risks/study notes: explicitly rejects `nid <= 0`; assumes node-local `pgdat` can be memblock-allocated from the node itself.

## `sources/bpf-next/arch/sh/mm/pgtable.c`
- Purpose: page-table slab cache setup and alloc/free helpers.
- Important symbols: `pgd_cachep`, optional `pmd_cachep`, `pgd_ctor()`, `pgtable_cache_init()`, `pgd_alloc/free()`, optional `pud_populate()` and `pmd_alloc_one/free()`.
- Dependencies/integration: constructor copies kernel half of `swapper_pg_dir` into new PGDs.
- Risks/study notes: kernel/user split is encoded by `USER_PTRS_PER_PGD`; ctor zeroes only user portion then clones kernel mappings.

## `sources/bpf-next/arch/sh/mm/pmb.c`
- Purpose: full PMB management layer for large privileged mappings, PMB-backed ioremap, synchronization with bootloader state, coalescing, debugfs, and resume restore.
- Important symbols: `struct pmb_entry`, size table `pmb_sizes[]`, mapping helpers `pmb_bolt_mapping()`, `pmb_remap_caller()`, `pmb_unmap()`, init pipeline `pmb_synchronize()/pmb_coalesce()/pmb_init()`, and debug/syscore support.
- Dependencies/integration: tied to cache policy conversion, uncached execution for PMB register writes, mem layout (`memory_start/end`), vmalloc space allocation, and early param `pmb=iomap`.
- Risks/study notes: compound mappings are linked then optionally merged into larger PMB sizes; validity is limited to kernel-space, non-user mappings; bootloader-established PMB entries are rewritten/sanitized, so init ordering matters.

## `sources/bpf-next/arch/sh/mm/sram.c`
- Purpose: creates a global SRAM `gen_pool` for tiny SRAM regions.
- Important symbols: global `sram_pool`; `sram_pool_init()` uses `gen_pool_create(1, -1)`.
- Dependencies/integration: enabled by `CONFIG_HAVE_SRAM_POOL`; other code can add SRAM chunks later.
- Risks/study notes: pool is global and ignores NUMA locality by design.

## `sources/bpf-next/arch/sh/mm/tlb-debugfs.c`
- Purpose: debugfs dump of SH-4 ITLB/UTLB contents.
- Important symbols: `tlb_sizes[]`, `tlb_seq_show()`, `itlb`/`utlb` debugfs files.
- Dependencies/integration: reads memory-mapped TLB arrays and `MMUCR`, switching to uncached mode while inspecting.
- Risks/study notes: wired-entry marking uses URB interpretation; only meaningful when address translation is enabled.

## `sources/bpf-next/arch/sh/mm/tlb-pteaex.c`
- Purpose: TLB load/flush backend for SH-X3 with PTE ASID extension register.
- Important symbols: `__update_tlb()` writes `MMU_PTEH`, `MMU_PTEAEX`, optional `MMU_PTEA`, then `MMU_PTEL`; `local_flush_tlb_one/all()` target split address arrays.
- Dependencies/integration: selected by `CONFIG_CPU_HAS_PTEAEX`; integrates with extended TLB mode.
- Risks/study notes: ASID handling differs materially from SH3/SH4 backends; code assumes direct register programming is done uncached for flush paths.

## `sources/bpf-next/arch/sh/mm/tlb-sh3.c`
- Purpose: SH-3 TLB backend.
- Important symbols: `__update_tlb()` combines VPN and ASID in `PTEH`; `local_flush_tlb_one()` can use page-associative mode if supported; `local_flush_tlb_all()` toggles flush bit in `MMUCR`.
- Dependencies/integration: selected for SH3 MMU builds.
- Risks/study notes: `local_flush_tlb_one()` depends on current ASID also being in `PTEH`; hardware variation around page-associative lookup is handled by CPU flag.

## `sources/bpf-next/arch/sh/mm/tlb-sh4.c`
- Purpose: SH-4 TLB backend.
- Important symbols: `__update_tlb()` writes `PTEH`, optional `PTEA`, `PTEL`, then `ldtlb`; `local_flush_tlb_one()` uses UTLB associative write; `local_flush_tlb_all()` clears UTLB/ITLB arrays.
- Dependencies/integration: supports both legacy `CPU_HAS_PTEA` and `CONFIG_X2TLB` extended-mode `pte_high`.
- Risks/study notes: cache writethrough config forces `_PAGE_WT` in hardware flags; direct MMU array programming must run uncached.

## `sources/bpf-next/arch/sh/mm/tlb-urb.c`
- Purpose: helpers for wiring and unwiring TLB entries using URB/URC fields.
- Important symbols: `tlb_wire_entry()` loads a translation into the highest non-wired slot and then advances URB; `tlb_unwire_entry()` pops the most recently wired entry.
- Dependencies/integration: used by wired fixmap/ioremap paths through TLB helpers.
- Risks/study notes: semantics are strictly LIFO; misuse of wiring order triggers `BUG_ON()` or leaves stale wired entries.
