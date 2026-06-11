## `sources/bpf-next/tools/include/linux/rbtree.h`
Purpose: userspace copy of the kernel rbtree API for `tools/`, exposing node/root types, traversal, insertion helpers, and cached-leftmost variants.

Important symbols/configuration: `struct rb_node`, `struct rb_root`, `struct rb_root_cached`, `rb_parent()`, `RB_EMPTY_*`, `rb_link_node()`, `rb_add*()`, `rb_find*()`, `rb_for_each`. Parent pointer and color share `__rb_parent_color` low bits, so alignment is ABI-relevant.

Dependencies/integration: relies on `linux/kernel.h`/`linux/stddef.h` for `container_of`, `READ_ONCE`, `bool`; core balancing/traversal is external (`rb_insert_color`, `rb_erase`, `rb_next`, etc.), so this header is only the inline/public side.

Risks/study notes: ordering semantics depend on caller-supplied comparators; duplicate handling differs between `rb_add`, `rb_find_add`, `rb_find_first`. Postorder safe iteration explicitly does not tolerate tree reordering like `rb_erase()` on the current node.

## `sources/bpf-next/tools/include/linux/rbtree_augmented.h`
Purpose: augmented-rbtree layer for maintaining subtree-derived metadata during rotations/erase/insert.

Important symbols/configuration: `struct rb_augment_callbacks`, `rb_insert_augmented*()`, `rb_erase_augmented*()`, macros `RB_DECLARE_CALLBACKS` and `RB_DECLARE_CALLBACKS_MAX`. Internal color helpers (`RB_RED`, `rb_set_parent_color`, `__rb_change_child`) expose the packed parent/color representation.

Dependencies/integration: builds directly on `linux/rbtree.h`; balancing internals are external (`__rb_insert_augmented`, `__rb_erase_color`). Callers must compute/update augmentation before insert and provide rotate/copy/propagate callbacks.

Risks/study notes: most of the file is explicitly “implementation details”; consumers should only depend on callbacks and public wrappers. Erase logic is intricate and mutates tree links with `WRITE_ONCE`, so augmentation bugs typically come from incorrect callback semantics, not this wrapper API.

## `sources/bpf-next/tools/include/linux/rcu.h`
Purpose: minimal stub RCU/lockdep header for `tools/` userspace builds.

Important symbols/configuration: global `rcu_scheduler_active`; always-true `rcu_lockdep_current_cpu_online()` / `rcu_is_cpu_idle()`, always-false `rcu_is_watching()`, and pointer assignment macros `rcu_assign_pointer` / `RCU_INIT_POINTER`.

Dependencies/integration: no includes here; intended to satisfy kernel-style code compiled in userspace without full RCU machinery.

Risks/study notes: semantics are deliberately fake. Code that depends on real grace periods, watcher state, or ordering guarantees beyond plain assignment will not be modeled accurately.

## `sources/bpf-next/tools/include/linux/refcount.h`
Purpose: userspace `refcount_t` wrapper mirroring kernel saturating refcount semantics on top of `atomic_t`.

Important symbols/configuration: `refcount_t`, `REFCOUNT_INIT`, `refcount_inc_not_zero`, `refcount_inc`, `refcount_sub_and_test`, `refcount_dec_and_test`. `REFCOUNT_WARN` becomes `BUG_ON` unless `NDEBUG` is set; `__refcount_check` maps to `__must_check` only in debug builds.

Dependencies/integration: requires `linux/atomic.h` and `linux/kernel.h`; uses relaxed/release cmpxchg variants to approximate kernel memory-order contracts.

Risks/study notes: saturation to `UINT_MAX` prevents wraparound but can leak objects; under debug, misuse becomes process-fatal via `BUG_ON`. `refcount_set_release()` is just `atomic_set()` here, so the name suggests stronger semantics than this tools copy visibly enforces.

## `sources/bpf-next/tools/include/linux/ring_buffer.h`
Purpose: helpers for userspace walking of perf mmap ring buffers with the expected kernel/user barrier pairing.

Important symbols/configuration: `ring_buffer_read_head()` and `ring_buffer_write_tail()`. `ring_buffer_read_head()` uses arch-specific `smp_load_acquire()` on selected architectures, otherwise `READ_ONCE + smp_rmb`; `write_tail` always uses `smp_store_release`.

Dependencies/integration: depends on `asm/barrier.h` and `linux/perf_event.h`; intended for perf/BPF tooling consuming `struct perf_event_mmap_page`.

Risks/study notes: correctness is mostly memory-ordering correctness. The arch ifdef list is ABI-sensitive; unsupported or misclassified architectures fall back to a more conservative path.

## `sources/bpf-next/tools/include/linux/rwsem.h`
Purpose: pthread-backed userspace emulation of kernel `rw_semaphore`.

Important symbols/configuration: `struct rw_semaphore { pthread_rwlock_t lock; }`, lifecycle wrappers `init_rwsem`/`exit_rwsem`, lock/unlock wrappers, and nested macros mapped to plain calls.

Dependencies/integration: built entirely on `pthread_rwlock_*`; lets kernel-style code compile in tools without rewriting lock sites.

Risks/study notes: semantics are only approximately kernel-like. No lockdep, owner tracking, or irq-context behavior is modeled.

## `sources/bpf-next/tools/include/linux/sched/clock.h`
Purpose: placeholder header.

Important symbols/configuration: only include guard.

Dependencies/integration: satisfies include paths for code that expects `linux/sched/clock.h`.

Risks/study notes: any code needing actual scheduler clock helpers must get them elsewhere.

## `sources/bpf-next/tools/include/linux/sched/mm.h`
Purpose: tiny scheduler/mm stub.

Important symbols/configuration: `might_alloc(gfp)` as a no-op macro.

Dependencies/integration: used to compile code that carries allocator-annotation hooks in kernel builds.

Risks/study notes: debugging/allocation-context checking is intentionally absent.

## `sources/bpf-next/tools/include/linux/sched/task.h`
Purpose: placeholder task-scheduler header.

Important symbols/configuration: only include guard.

Dependencies/integration: compile-time compatibility shim.

Risks/study notes: no task helpers are provided.

## `sources/bpf-next/tools/include/linux/seq_file.h`
Purpose: forward declaration shim for seq_file users.

Important symbols/configuration: `struct seq_file;`

Dependencies/integration: avoids dragging kernel seq_file implementation into `tools/`.

Risks/study notes: only enough for pointer/reference declarations.

## `sources/bpf-next/tools/include/linux/sizes.h`
Purpose: canonical size macros for powers of two from bytes through gigabytes.

Important symbols/configuration: `SZ_1`..`SZ_4G`; `SZ_4G` uses `_AC(..., ULL)` from `linux/const.h` to preserve width.

Dependencies/integration: shared constant vocabulary for buffer/page/device sizing.

Risks/study notes: pure macro header; width correctness matters when used in 32-bit code.

## `sources/bpf-next/tools/include/linux/slab.h`
Purpose: userspace slab/kmalloc API surface for tools, including cache metadata and sheaf batching interfaces.

Important symbols/configuration: `kmalloc/kfree/kmalloc_array`, `kzalloc`, `struct kmem_cache`, `struct kmem_cache_args`, `kmem_cache_create` `_Generic` wrapper, bulk/sheaf helpers, slab flags (`SLAB_HWCACHE_ALIGN`, `SLAB_TYPESAFE_BY_RCU`, etc.). `kzalloc_node` aliases to `kmalloc`.

Dependencies/integration: depends on `linux/types.h`, `linux/gfp.h`, `pthread.h`; integrates kernel-style allocators with a userspace backing implementation elsewhere.

Risks/study notes: ABI of `struct kmem_cache` is local to tools implementation, not kernel ABI. `_Generic` overloading for `kmem_cache_create` is subtle; callers pass either args pointer, `NULL`, or legacy align/flags/ctor signature.

## `sources/bpf-next/tools/include/linux/spinlock.h`
Purpose: pthread-mutex-backed spinlock shim.

Important symbols/configuration: `spinlock_t` and `arch_spinlock_t` both map to `pthread_mutex_t`; lock/unlock/irq/bh variants all collapse to mutex ops; `arch_spin_is_locked()` always returns `true`.

Dependencies/integration: allows reuse of kernel locking APIs in single-process tools.

Risks/study notes: this is behaviorally lossy. `arch_spin_is_locked()` is unusable as a state query, and irq/bh distinctions are erased.

## `sources/bpf-next/tools/include/linux/static_call_types.h`
Purpose: shared type/macro definitions for static call metadata and trampoline naming.

Important symbols/configuration: symbol-prefix macros (`STATIC_CALL_KEY*`, `STATIC_CALL_TRAMP*`), `struct static_call_site`, `struct static_call_key`, `DECLARE_STATIC_CALL`, `static_call()`, `static_call_mod()`. Layout changes under `CONFIG_HAVE_STATIC_CALL` and `CONFIG_HAVE_STATIC_CALL_INLINE`.

Dependencies/integration: depends on `linux/types.h`, `stringify.h`, `compiler.h`; designed to cooperate with external tooling like objtool/compiler plugins that emit `.static_call_sites`.

Risks/study notes: low-bit flags in `static_call_site::key` are ABI/signature-sensitive. Behavior differs sharply between configs and module vs built-in builds; consumers must not assume one `struct static_call_key` layout.

## `sources/bpf-next/tools/include/linux/string.h`
Purpose: tools-side string utility declarations plus a few inline helpers.

Important symbols/configuration: declarations for `memdup`, `argv_split`, `strtobool`, `str_error_r`, `strreplace`, `skip_spaces`, `strim`, `remove_spaces`, `memchr_inv`, `memparse`; `strscpy` is aliased to `strcpy`; inline `strstarts` and `str_ends_with`.

Dependencies/integration: wraps libc `<string.h>` while exposing kernel-style utility names.

Risks/study notes: `#define strscpy strcpy` drops kernel `strscpy` truncation semantics and error signaling; that is the main semantic trap here.

## `sources/bpf-next/tools/include/linux/stringify.h`
Purpose: standard two-level macro stringification helper.

Important symbols/configuration: `__stringify_1`, `__stringify`.

Dependencies/integration: used by metadata-heavy headers like `static_call_types.h`.

Risks/study notes: variadic macro form matches kernel style and supports macro-expanded arguments.

## `sources/bpf-next/tools/include/linux/time64.h`
Purpose: time unit constants.

Important symbols/configuration: `MSEC_PER_SEC`, `NSEC_PER_SEC`, `FSEC_PER_SEC`, etc.

Dependencies/integration: lightweight replacement for kernel time constants in tools.

Risks/study notes: plain macros only; suffix choice (`L` vs `LL`) matters for overflow behavior.

## `sources/bpf-next/tools/include/linux/types.h`
Purpose: central userspace kernel-type shim used by the `tools/include/linux` tree.

Important symbols/configuration: integer aliases (`u64`, `s32`, etc.), `gfp_t` enum, endian-tagged types, `atomic_t`, `atomic_long_t`, alignment helpers, `struct list_head` / hlist definitions. Defines `__force`, `__must_check`, `__cold` as mostly empty markers.

Dependencies/integration: pulls in `<asm/types.h>` and `<asm/posix_types.h>`; many other tool headers depend on it for ABI-sized types and container structs.

Risks/study notes: `gfp_t` is an enum here, unlike kernel bitmask typing; sparse/checker annotations are largely inert in userspace.

## `sources/bpf-next/tools/include/linux/unaligned.h`
Purpose: generic unaligned load/store helpers with endian-specific wrappers and 24/48-bit helpers.

Important symbols/configuration: `get_unaligned`, `put_unaligned`, `{get,put}_unaligned_{le,be}{16,24,32,48,64}`.

Dependencies/integration: depends on `<vdso/unaligned.h>` plus endian conversion macros from surrounding headers.

Risks/study notes: 24/48-bit helpers are hand-rolled and byte-order explicit; useful when reviewing wire-format parsing in BPF/perf tools.

## `sources/bpf-next/tools/include/linux/unaligned/packed_struct.h`
Purpose: packed-struct backend for unaligned native-endian accesses.

Important symbols/configuration: packed wrappers `__una_u16/u32/u64` and `__get/__put_unaligned_cpu*`.

Dependencies/integration: depends on `linux/kernel.h` for `__packed` and integer types; likely selected indirectly by vdso/unaligned infrastructure.

Risks/study notes: relies on compiler support for packed accesses; performance/UB characteristics are target-dependent.

## `sources/bpf-next/tools/include/linux/zalloc.h`
Purpose: small allocation API for zero-initialized heap blocks and pointer-clearing free.

Important symbols/configuration: `zalloc(size_t)`, `__zfree(void **)`, `zfree(ptr)` macro casting to double-pointer.

Dependencies/integration: standalone declaration header used by tools sources.

Risks/study notes: `zfree` expects an lvalue pointer variable, not an arbitrary expression.

## `sources/bpf-next/tools/include/nolibc/Makefile`
Purpose: installs and validates the standalone nolibc header sysroot for multiple architectures.

Important symbols/configuration: `architectures`, `arch_files`, `all_files`, `headers`, `headers_standalone`, `headers_check`, `clean`; `ARCH` defaults from `scripts/subarch.include`, `OUTPUT` defaults to current directory.

Dependencies/integration: includes `../../scripts/Makefile.include`; `headers_check` compiles each header twice with `-nostdinc` and installed kernel headers to catch self-inclusion/idempotence issues.

Risks/study notes: header packaging is multi-arch by copy, not generation. `stdio.h` is explicitly included in `all_files`; `headers_check` excludes only `crt.h` and `std.h`.

## `sources/bpf-next/tools/include/nolibc/arch-arm.h`
Purpose: ARM/Thumb syscall ABI glue and startup entrypoint for nolibc.

Important symbols/configuration: `__nolibc_syscall0..6`, Thumb-mode `r6/r7` swap macros, `__ARCH_WANT_SYS_OLD_SELECT`, `_start()` runtime stub.

Dependencies/integration: includes `compiler.h` and `crt.h`; selected via `arch.h`.

Risks/study notes: Thumb frame-pointer handling is the key complexity. Register constraints and syscall-number-in-`r7` behavior are architecture ABI-critical.

## `sources/bpf-next/tools/include/nolibc/arch-arm64.h`
Purpose: ARM64 syscall ABI glue and startup entrypoint.

Important symbols/configuration: `__nolibc_syscall0..6` using `x8` for syscall number and `x0..x5` for args; `_start()` passes `sp` to `_start_c`.

Dependencies/integration: selected through `arch.h`, feeds all higher-level nolibc syscall wrappers.

Risks/study notes: comparatively simple because Linux AArch64 syscall ABI is uniform; no explicit errno fixup at this layer.

## `sources/bpf-next/tools/include/nolibc/arch-loongarch.h`
Purpose: LoongArch syscall ABI glue and runtime entrypoint.

Important symbols/configuration: `_NOLIBC_SYSCALL_CLOBBERLIST`, `__nolibc_syscall0..6` using `a7/a0..a5`, `_start()`.

Dependencies/integration: included by `arch.h`.

Risks/study notes: explicit temp-register clobber list matters for correctness with inline asm; all syscall wrappers use `"+r"(_arg1)` style return capture.

## `sources/bpf-next/tools/include/nolibc/arch-m68k.h`
Purpose: m68k syscall ABI glue and startup code.

Important symbols/configuration: `trap #0` based `__nolibc_syscall0..6`, `_NOLIBC_SYSCALL_CLOBBERLIST`, `_start()` pushing `sp` then calling `_start_c`.

Dependencies/integration: architecture-selected low-level backend.

Risks/study notes: new/2025 port; comments say it is roughly based on other arch files. Good candidate for extra scrutiny if portability bugs appear.

## `sources/bpf-next/tools/include/nolibc/arch-mips.h`
Purpose: MIPS O32/N32/64 syscall glue with ABI-specific stack/register handling and runtime entrypoint.

Important symbols/configuration: ABI checks, delayed-slot-aware inline asm, stack reserve macros for O32, `__nolibc_syscall0..6`, `__start()` startup.

Dependencies/integration: selected by `arch.h`; higher-level wrappers rely on its negative errno return convention.

Risks/study notes: this is one of the trickiest arch backends: delayed slots, split O32 vs N32/64 argument passing, `_ABIO32` extra stack slots, and special `_ABI64` `t9` setup.

## `sources/bpf-next/tools/include/nolibc/arch-powerpc.h`
Purpose: PowerPC syscall glue and runtime setup, including ppc64 TOC handling.

Important symbols/configuration: `sc`-based `__nolibc_syscall0..6`, overflow-bit error negation pattern, `_start()` variants for 32/64-bit, compiler workaround redefining `__no_stack_protector` on 32-bit GCC.

Dependencies/integration: selected through `arch.h`.

Risks/study notes: error handling is done inside the asm sequence by negating return on summary overflow. The TOC/GOT setup for ELFv2 ppc64 is the main ABI-sensitive part.

## `sources/bpf-next/tools/include/nolibc/arch-riscv.h`
Purpose: RISC-V syscall ABI glue and startup stub.

Important symbols/configuration: `ecall`-based `__nolibc_syscall0..6`, `_start()` initializes `gp` with `lla __global_pointer$` under `.option norelax`.

Dependencies/integration: feeds all generic nolibc wrappers on RISC-V.

Risks/study notes: `gp` initialization is essential for position-independent small-data accesses; omission would break runtime in subtle ways.

## `sources/bpf-next/tools/include/nolibc/arch-s390.h`
Purpose: s390 low-level syscall backend plus a few arch-specific syscall wrapper overrides.

Important symbols/configuration: `__nolibc_syscall0..6`, `_start()`, `struct s390_mmap_arg_struct`, custom `_sys_mmap`, `_sys_fork`, `_sys_vfork`.

Dependencies/integration: includes Linux sched/signal/unistd headers directly because the arch overrides need syscall numbers and flags.

Risks/study notes: `mmap` uses packed-argument calling convention unique to s390; fork/vfork are implemented with `clone`. This file overrides generic wrappers later gated by `#ifndef _sys_*`.

## `sources/bpf-next/tools/include/nolibc/arch-sh.h`
Purpose: SuperH syscall backend and entry wrapper.

Important symbols/configuration: `trapa #31` based `__nolibc_syscall0..6`, `_start_wrapper()` that emits a global `_start` label manually to avoid C prologue corrupting `sp`.

Dependencies/integration: selected by `arch.h`.

Risks/study notes: the manually emitted `_start` symbol inside inline asm is unusual and ABI-sensitive; delay-slot handling around `bsr` is explicit.

## `sources/bpf-next/tools/include/nolibc/arch-sparc.h`
Purpose: SPARC 32/64 syscall backend, startup stub, and arch-specific fork/vfork normalization.

Important symbols/configuration: `_NOLIBC_SYSCALL` trap sequence differs for v8/v9, `__nolibc_syscall0..6`, `_start()`, `_sys_fork`, `_sys_vfork`.

Dependencies/integration: includes `<linux/unistd.h>` for syscall numbers; selected via `arch.h`.

Risks/study notes: SPARC child return value normalization is notable: kernel returns parent pid in child, so wrappers translate that to `0`.

## `sources/bpf-next/tools/include/nolibc/arch-x86.h`
Purpose: combined i386 and x86_64 syscall backends, startup code, and optimized x86_64 memory primitives.

Important symbols/configuration: `__nolibc_syscall0..6` for both ABIs, `__ARCH_WANT_SYS_OLD_SELECT` on i386, `_start()` implementations, x86_64-provided `memmove/memcpy/memset` asm with `NOLIBC_ARCH_HAS_*`.

Dependencies/integration: main low-level backend for x86 builds; higher string code conditionally skips generic implementations when `NOLIBC_ARCH_HAS_*` is defined.

Risks/study notes: i386 six-arg syscall path is special because `ebp` must be staged via stack. x86_64 inline asm memory routines are performance-critical and effectively part of ABI-visible runtime behavior.

## `sources/bpf-next/tools/include/nolibc/arch.h`
Purpose: architecture dispatcher selecting the correct `arch-*.h` backend from compiler predefined macros.

Important symbols/configuration: `#if defined(__x86_64__) ... #elif ... #error Unsupported Architecture`.

Dependencies/integration: nearly every nolibc header includes this directly or indirectly.

Risks/study notes: selection is compiler-macro driven, so cross-toolchain macro mismatches would pick the wrong ABI backend.

## `sources/bpf-next/tools/include/nolibc/byteswap.h`
Purpose: expose libc-style byte-swap names in nolibc.

Important symbols/configuration: `bswap_16/32/64` macros mapped to kernel `__swab*`.

Dependencies/integration: includes `nolibc.h` first to pull global symbols, then `<linux/swab.h>`.

Risks/study notes: this is a thin API-translation shim, not an implementation file.

## `sources/bpf-next/tools/include/nolibc/compiler.h`
Purpose: compiler feature/attribute abstraction layer for nolibc.

Important symbols/configuration: `__nolibc_has_attribute/feature`, alignment macros, `__nolibc_entrypoint`, `__no_stack_protector`, `__nolibc_fallthrough`, version helpers, `__nolibc_static_assert`, `_NOLIBC_OPTIMIZER_HIDE_VAR`, `__nolibc_no_sanitize_undefined`.

Dependencies/integration: foundational for arch entrypoints, stack protector code, and formatting/runtime tricks.

Risks/study notes: many later headers assume these attributes exist or degrade cleanly. `__nolibc_entrypoint` switches between naked and optimized-function fallback depending on compiler capability.

## `sources/bpf-next/tools/include/nolibc/crt.h`
Purpose: minimal C runtime bootstrap from `_start` to `main`, including constructor/destructor arrays and environment/auxv discovery.

Important symbols/configuration: weak globals `environ`, `_auxv`, `_start_c()`, init/fini array symbols, program-invocation-name setup.

Dependencies/integration: included by arch entrypoint headers; relies on `compiler.h`, `strrchr`, `exit`, and `__stack_chk_init`.

Risks/study notes: stack layout parsing is explicit and central. Constructor ordering matches usual preinit/init/fini semantics; if runtime is disabled (`NOLIBC_NO_RUNTIME`), all of this disappears.

## `sources/bpf-next/tools/include/nolibc/ctype.h`
Purpose: small inline ctype implementation.

Important symbols/configuration: `isascii`, `isblank`, `iscntrl`, `isdigit`, `isgraph`, `islower`, `isprint`, `isspace`, `isupper`, `isxdigit`, `isalpha`, `isalnum`, `ispunct`.

Dependencies/integration: uses only `std.h`; included through `nolibc.h`.

Risks/study notes: ASCII-only behavior, no locale support.

## `sources/bpf-next/tools/include/nolibc/dirent.h`
Purpose: minimal directory traversal API on top of `open/getdents64/lseek/close`.

Important symbols/configuration: `struct dirent`, opaque fake `DIR`, `fdopendir`, `opendir`, `closedir`, `readdir_r`. `DIR*` is encoded as bitwise-not of fd.

Dependencies/integration: depends on `fcntl.h`, `linux/limits.h`, `linux_dirent64` from included headers, and raw `_sys_getdents64/_sys_lseek`.

Risks/study notes: `readdir_r` rewinds with `lseek` after reading one kernel dirent from a larger buffer so entries are not skipped; that is simple but inefficient. No stateful buffered `readdir` interface is provided here.

## `sources/bpf-next/tools/include/nolibc/elf.h`
Purpose: shim exposing kernel ELF definitions under nolibc include layout.

Important symbols/configuration: includes `<linux/elf.h>` only.

Dependencies/integration: part of the “standard header” surface in nolibc.

Risks/study notes: no local implementation.

## `sources/bpf-next/tools/include/nolibc/endian.h`
Purpose: libc-style host/endian conversion macros mapped to kernel byteorder helpers.

Important symbols/configuration: `htobe16`, `htole32`, `be64toh`, etc.

Dependencies/integration: depends on `<asm/byteorder.h>`.

Risks/study notes: pure macro layer; correctness depends on target asm byteorder header.

## `sources/bpf-next/tools/include/nolibc/err.h`
Purpose: BSD-style `warn*`/`err*` helpers atop nolibc stdio and errno support.

Important symbols/configuration: `vwarn`, `vwarnx`, `warn`, `warnx`, `verr`, `verrx`, `err`, `errx`.

Dependencies/integration: uses `program_invocation_short_name`, `fprintf/vfprintf`, and `%m` formatting in nolibc printf.

Risks/study notes: assumes stdio and program-name globals are present; in `NOLIBC_IGNORE_ERRNO` builds some message behavior degrades.

## `sources/bpf-next/tools/include/nolibc/errno.h`
Purpose: errno storage and helpers for nolibc.

Important symbols/configuration: `SET_ERRNO`, weak `errno`, weak `program_invocation_name` and `_short_name`, `MAX_ERRNO`.

Dependencies/integration: wraps `<linux/errno.h>`; many wrappers use `SET_ERRNO`.

Risks/study notes: globals are weak and header-defined; the broader nolibc design notes accept per-translation-unit duplication for tiny programs.

## `sources/bpf-next/tools/include/nolibc/fcntl.h`
Purpose: `open`/`openat` libc wrappers for nolibc.

Important symbols/configuration: raw `_sys_openat`, `_sys_open`; variadic `openat/open` only consume `mode` when `O_CREAT` is set.

Dependencies/integration: depends on `arch.h`, `types.h`, `sys.h` and `va_list` support reachable through included headers.

Risks/study notes: wrappers use `__NR_openat` even for plain `open`, which matches modern kernel preference. Variadic handling is intentionally minimal.

## `sources/bpf-next/tools/include/nolibc/getopt.h`
Purpose: compact `getopt` implementation adapted from musl.

Important symbols/configuration: weak globals `optarg`, `optind`, `opterr`, `optopt`; static internal `__optpos`; `getopt()` with support for `-`/`+` optstring prefixes and `::` optional-arg style.

Dependencies/integration: forward declares `stderr` and `fprintf`; relies on nolibc stdio later.

Risks/study notes: not a full GNU `getopt_long` stack. Error messages go straight to `stderr`.

## `sources/bpf-next/tools/include/nolibc/inttypes.h`
Purpose: placeholder shim.

Important symbols/configuration: only `#include "nolibc.h"`.

Dependencies/integration: existence lets programs include `<inttypes.h>` in nolibc mode even though format macros are not defined here.

Risks/study notes: functionality is extremely limited compared with standard `inttypes.h`.

## `sources/bpf-next/tools/include/nolibc/limits.h`
Purpose: placeholder shim for `<limits.h>`.

Important symbols/configuration: only includes `nolibc.h`.

Dependencies/integration: relies on limits already provided elsewhere, mainly `stdint.h` and compiler builtins.

Risks/study notes: does not itself declare standard limit macros.

## `sources/bpf-next/tools/include/nolibc/math.h`
Purpose: tiny math shim.

Important symbols/configuration: inline `fabs`, `fabsf`, `fabsl`.

Dependencies/integration: included from `nolibc.h` for programs needing only basic absolute-value floating helpers.

Risks/study notes: no broader libm support.

## `sources/bpf-next/tools/include/nolibc/nolibc.h`
Purpose: umbrella include for the entire nolibc environment and marker definition `NOLIBC`.

Important symbols/configuration: pulls in `std.h`, `arch.h`, `sys.h`, many `sys/*` wrappers, libc-like headers (`ctype.h`, `stdio.h`, `stdlib.h`, etc.), then defines `NOLIBC`.

Dependencies/integration: central entrypoint for building tiny static programs with `-include nolibc.h` or `-I` include path.

Risks/study notes: many subordinate headers include `nolibc.h` first to expose all global symbols, so include recursion discipline depends on guards being correct everywhere.

## `sources/bpf-next/tools/include/nolibc/poll.h`
Purpose: `poll()` wrapper implemented via `ppoll`/`ppoll_time64`.

Important symbols/configuration: `_sys_poll`, `poll`; converts millisecond timeout to `__kernel_timespec` or `__kernel_old_timespec`.

Dependencies/integration: uses Linux poll/time structs and generic syscall layer.

Risks/study notes: timeout conversion is inline and duplicated per call. Signal-mask argument is hardcoded `NULL`.

## `sources/bpf-next/tools/include/nolibc/sched.h`
Purpose: wrappers for namespace/scheduler-related syscalls not already in generic `sys.h`.

Important symbols/configuration: `_sys_setns`, `setns`, `_sys_unshare`, `unshare`.

Dependencies/integration: includes `<linux/sched.h>` and `sys.h`.

Risks/study notes: narrow scope; no scheduling policy APIs here.

## `sources/bpf-next/tools/include/nolibc/signal.h`
Purpose: very small signal-layer supplement.

Important symbols/configuration: non-static exported `raise()` implemented as `_sys_kill(_sys_getpid(), signal)`.

Dependencies/integration: included by `nolibc.h`; comment notes libgcc may need `raise` for divide-by-zero paths.

Risks/study notes: only `raise` is implemented here; broader signal handling is elsewhere via Linux headers and raw syscalls.

## `sources/bpf-next/tools/include/nolibc/stackprotector.h`
Purpose: stack protector runtime support for nolibc when compiler SSP is enabled.

Important symbols/configuration: `_NOLIBC_STACKPROTECTOR`, `__stack_chk_fail`, `__stack_chk_fail_local`, weak `__stack_chk_guard`, `__stack_chk_init()` using `getrandom`.

Dependencies/integration: depends on `compiler.h`, `sys.h`, `stdlib.h`; initialized from `_start_c()` in `crt.h`.

Risks/study notes: uses raw syscall macros specifically to avoid recursive protector instrumentation. If `getrandom` fails, guard falls back to XOR with its own address, which is weak but nonzero.

## `sources/bpf-next/tools/include/nolibc/std.h`
Purpose: early common type definitions for nolibc.

Important symbols/configuration: typedefs for `dev_t`, `ino_t`, `mode_t`, `pid_t`, `off_t`, `time_t`, etc.

Dependencies/integration: includes local `stdint.h`, `stddef.h`, and `<linux/types.h>`; meant to be safe very early in the include graph.

Risks/study notes: this is where nolibc chooses concrete libc-ish types; portability depends on those choices matching the target kernel ABI.

## `sources/bpf-next/tools/include/nolibc/stdarg.h`
Purpose: thin wrappers around compiler builtin varargs support.

Important symbols/configuration: `va_list`, `va_start`, `va_end`, `va_arg`, `va_copy`.

Dependencies/integration: foundational for `printf`, `open(..., mode)`, etc.

Risks/study notes: no surprises; compiler builtin availability is assumed.

## `sources/bpf-next/tools/include/nolibc/stdbool.h`
Purpose: fallback boolean definitions.

Important symbols/configuration: `bool`, `true`, `false`, `__bool_true_false_are_defined`.

Dependencies/integration: standalone compatibility layer for C environments lacking `<stdbool.h>`.

Risks/study notes: macro-based, so C++ interaction would need care, though not shown here.

## `sources/bpf-next/tools/include/nolibc/stddef.h`
Purpose: minimal `<stddef.h>` supplement.

Important symbols/configuration: `NULL`, `offsetof`.

Dependencies/integration: includes `stdint.h`; many programs can include this path under nolibc.

Risks/study notes: includes `nolibc.h` first, so it is heavier than a standard libc `stddef.h`.

## `sources/bpf-next/tools/include/nolibc/stdint.h`
Purpose: fixed-width integer types and limits for nolibc.

Important symbols/configuration: all standard `int*_t`, `uint*_t`, fast/least/max types, and macro limits like `INT64_MAX`, `SIZE_MAX`, `UINTPTR_MAX`.

Dependencies/integration: base type layer used by almost every nolibc header.

Risks/study notes: definitions assume `long` is pointer-sized and `long long` is 64-bit. Good file to inspect when reasoning about cross-arch integer formatting/scanning.

## `sources/bpf-next/tools/include/nolibc/stdio.h`
Purpose: substantial stdio subset for nolibc, including fake `FILE`, basic I/O, formatted print/scan, and buffer-less behavior.

Important symbols/configuration: `FILE` as encoded fd pointer, `stdin/stdout/stderr`, `fopen/fdopen/fileno`, byte/block I/O, `printf` family, `snprintf` family, `sscanf`, `perror`, `strerror_r`. Core formatter is `__nolibc_printf()` with callback backends.

Dependencies/integration: depends on nearly all of nolibc (`errno`, `fcntl`, `sys`, `stdarg`, `stdlib`, `string`, `compiler`). Used by higher headers like `err.h` and `getopt.h`.

Risks/study notes: no buffering, no floating-point formatting, limited scanf support, `%X` intentionally behaves like lowercase `%x`, and `FILE*` is not a real object. The internal formatter is one of the largest/most integration-heavy components in this subset.

## `sources/bpf-next/tools/include/nolibc/stdlib.h`
Purpose: minimal stdlib implementation: allocation, conversion, environment access, abort, and integer-to-string helpers.

Important symbols/configuration: `malloc/calloc/realloc/free` via `mmap/munmap`, `abort`, `getenv`, `itoa`/`utoa`/`u64toa` families, `_nolibc_u64toa_base`, `strtol/strtoul/strtoll/strtoull/strtoimax/strtoumax`.

Dependencies/integration: depends on `sys.h`, `string.h`, and `<linux/auxvec.h>`; used by stdio and others.

Risks/study notes: allocator is very simple page-granular mmap-per-allocation. `calloc` overflow check uses builtin overflow detection. The reciprocal-multiply integer formatting helper is performance-oriented and architecture-conditional.

## `sources/bpf-next/tools/include/nolibc/string.h`
Purpose: libc-style memory/string primitives for nolibc, with arch overrides when available.

Important symbols/configuration: `memcmp`, optional weak `memmove/memcpy/memset`, `memchr`, `strcmp`, `strcpy`, `strlen` macro optimization, `strdup/strndup`, `strlcat/strlcpy`, `str{n}cmp`, `strncpy`, `strrchr`, `strstr`, `tolower`, `toupper`.

Dependencies/integration: uses `arch.h` and `std.h`; `malloc` is forward-declared to support duplication helpers.

Risks/study notes: `strlen` macro rewrites to builtin for constants only under optimization. Some functions are exported weakly because compilers/libgcc may emit calls to them.

## `sources/bpf-next/tools/include/nolibc/sys.h`
Purpose: main syscall wrapper layer: raw `_sys_*` helpers plus libc-style wrappers that set `errno`.

Important symbols/configuration: `__sysret`, `__nolibc_enosys`, wrappers for process/filesystem/memory/fd syscalls (`brk`, `chdir`, `close`, `dup*`, `execve`, `fork/vfork`, `getpid`, `lseek`, `mkdir`, `pipe2`, `read`, `write`, `unlink`, `memfd_create`, etc.).

Dependencies/integration: includes Linux syscall-number and UAPI headers plus nolibc errno/types/stdarg. Nearly all higher-level nolibc headers depend on this layer.

Risks/study notes: architecture-specific overrides are supported via `#ifndef _sys_*`. Pointer-return syscalls like `mmap` are intentionally handled elsewhere because `__sysret` only fits signed scalar returns.

## `sources/bpf-next/tools/include/nolibc/sys/auxv.h`
Purpose: `getauxval()` implementation using the `_auxv` pointer set by `crt.h`.

Important symbols/configuration: `getauxval(unsigned long type)` scans auxv key/value pairs until double-zero terminator.

Dependencies/integration: requires runtime mode and `../crt.h`.

Risks/study notes: returns `0` both for missing entries and when `_auxv` is unset; caller must know whether zero is meaningful.

## `sources/bpf-next/tools/include/nolibc/sys/ioctl.h`
Purpose: ioctl syscall wrapper.

Important symbols/configuration: raw `_sys_ioctl`, macro `ioctl(fd, cmd, arg)` returning `__sysret(...)`.

Dependencies/integration: depends on `../sys.h` and `<linux/ioctl.h>`.

Risks/study notes: defined as a macro, not a variadic function, so call-site type behavior differs from libc.

## `sources/bpf-next/tools/include/nolibc/sys/mman.h`
Purpose: mmap-family wrappers.

Important symbols/configuration: `_sys_mmap` with `mmap2` page-shift fallback, public `mmap`, `_sys_mremap`/`mremap`, `_sys_munmap`/`munmap`.

Dependencies/integration: depends on `arch.h` and `sys.h`; may be overridden by arch-specific `_sys_mmap` as in s390.

Risks/study notes: pointer-return error handling is manual via `>= -4095UL` check. `mremap` wrapper always passes a fifth argument.

## `sources/bpf-next/tools/include/nolibc/sys/mount.h`
Purpose: mount syscall wrapper.

Important symbols/configuration: `_sys_mount`, `mount`.

Dependencies/integration: depends on `../sys.h` and `<linux/mount.h>`.

Risks/study notes: thin wrapper only; all policy/flag interpretation remains at callers.
