## `sources/bpf-next/include/linux/spinlock.h`
- Purpose / key symbols / deps: top-level generic spinlock/rwlock API assembler. It stitches together type definitions (`spinlock_t`, `raw_spinlock_t`), arch hooks (`arch_spin_*`), UP/SMP backends, PREEMPT_RT remapping, lockdep/debug behavior, memory-order helper `smp_mb__after_spinlock()`, atomic lock-coupling helpers, bucket-spinlock allocation, and many RAII-style `DEFINE_LOCK_GUARD_*` constructors. Major config pivots are `CONFIG_SMP`, `CONFIG_DEBUG_SPINLOCK`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_PREEMPT_RT`.
- Integration / risks / study notes: this is the semantic center of Linux spinlock behavior visible to most code, but much behavior is delegated to `asm/spinlock.h`, `spinlock_api_{smp,up}.h`, `spinlock_rt.h`, and lockdep/MMIO barrier helpers. Key risks are build-mode-dependent semantics (`spin_is_locked()` degenerates on UP non-debug, RT turns spinlocks into rt_mutex-based sleepable locks, irqsave forms differ between SMP and UP), and correctness depends on understanding the explicit acquire/release annotations and barrier commentary.

## `sources/bpf-next/include/linux/spinlock_api.h`
- Purpose / key symbols / deps: trivial compatibility wrapper that only includes `<linux/spinlock.h>`.
- Integration / risks / study notes: no independent behavior; any user of this header is really depending on `spinlock.h`. Study it only as an include alias.

## `sources/bpf-next/include/linux/spinlock_api_smp.h`
- Purpose / key symbols / deps: SMP/debug raw spinlock API declarations plus inline implementations around `do_raw_spin_*`. Exposes `_raw_spin_lock*`, `_raw_spin_unlock*`, `assert_raw_spin_locked()`, `in_lock_functions()`, trylock helpers, and optional macro substitution to arch inlined forms via `CONFIG_INLINE_SPIN_*`. Depends on preemption, local IRQ/BH control, lockdep (`spin_acquire`/`spin_release`), and `LOCK_CONTENDED`.
- Integration / risks / study notes: comment states out-of-line pieces live in `kernel/spinlock.c`; these wrappers combine lockdep accounting with preempt/irq state transitions. Main risks are sequencing bugs if callers mismatch irqsave/irqrestore or assume trylock leaves preemption state untouched; PREEMPT_RT rwlocks are explicitly excluded here.

## `sources/bpf-next/include/linux/spinlock_api_up.h`
- Purpose / key symbols / deps: UP non-debug inline implementation where “locking” is mostly annotation plus preempt/IRQ/BH bookkeeping. Macros like `__LOCK`, `__UNLOCK`, `_raw_spin_lock*`, `_raw_read_lock*`, `_raw_write_lock*`, and trylock variants all succeed without inter-CPU exclusion.
- Integration / risks / study notes: this file makes lock APIs compile on uniprocessor builds while preserving lockdep-style annotations and interrupt/preemption semantics. Biggest risk is assuming these APIs imply contention or hardware serialization on UP; many checks collapse to no-ops and trylocks always succeed.

## `sources/bpf-next/include/linux/spinlock_rt.h`
- Purpose / key symbols / deps: PREEMPT_RT spinlock facade, remapping `spinlock_t` operations onto `rt_mutex_base` and `rt_spin_*` functions. Provides RT-flavored init, nesting/lockdep variants, irqsave shims that set `flags = 0`, `spin_is_locked()` via `rt_mutex_base_is_locked()`, and includes `rwlock_rt.h`.
- Integration / risks / study notes: this is the reason generic `spin_lock()` can become sleepable on RT kernels. Major risk is code assuming non-sleeping semantics, real IRQ state capture, or contention reporting; `spin_is_contended()` is hardwired to 0 and irqsave macros intentionally do not preserve machine interrupt flags.

## `sources/bpf-next/include/linux/spinlock_types.h`
- Purpose / key symbols / deps: defines `spinlock_t` layout and initializers, with two incompatible representations. Non-RT maps to embedded `raw_spinlock`; RT maps to `struct rt_mutex_base` plus optional `lockdep_map`. Depends on `spinlock_types_raw.h`, `rtmutex.h` on RT, and `rwlock_types.h`.
- Integration / risks / study notes: this header is the type-level switch that underpins RT semantic differences and static initialization macros like `DEFINE_SPINLOCK`. Risk is any code that assumes field layout or binary equivalence between `spinlock_t` and `raw_spinlock_t`; that is false under `CONFIG_PREEMPT_RT`.

## `sources/bpf-next/include/linux/spinlock_types_raw.h`
- Purpose / key symbols / deps: defines `raw_spinlock_t` as `arch_spinlock_t` plus optional debug owner/magic metadata and optional lockdep map. Supplies `SPINLOCK_MAGIC`, debug/dep-map initializer macros, and `DEFINE_RAW_SPINLOCK`.
- Integration / risks / study notes: this is the stable raw-lock substrate beneath generic spinlocks and lock guards. Risks are configuration-sensitive size/layout changes and the fact that raw locks retain true raw semantics even on RT, so callers must use them only where sleeping/spinlock substitution is unacceptable.

## `sources/bpf-next/include/linux/spinlock_types_up.h`
- Purpose / key symbols / deps: defines UP-only `arch_spinlock_t`/`arch_rwlock_t` types. In debug builds `arch_spinlock_t` contains `volatile unsigned int slock` with unlocked value `1`; otherwise it is empty.
- Integration / risks / study notes: this feeds `spinlock_types_raw.h` when `CONFIG_SMP=n`. The inverted debug unlocked value is an intentional bug catcher; code must not depend on storage presence or numeric state in non-debug UP.

## `sources/bpf-next/include/linux/spinlock_up.h`
- Purpose / key symbols / deps: UP arch spinlock operations. Debug mode mutates `slock` with compiler barriers; non-debug mode reduces `arch_spin_lock/unlock/trylock` and rwlock ops to barriers and dummy success. Depends on `cpu_relax()` and `barrier()`.
- Integration / risks / study notes: provides the arch-side functions consumed by generic raw lock code on UP. Risk is misreading these as atomic primitives; they exist primarily to constrain compiler motion and catch misuse in debug builds.

## `sources/bpf-next/include/linux/splice.h`
- Purpose / key symbols / deps: VFS splice API surface. Defines userspace flags (`SPLICE_F_*`), data-carrier structs `splice_desc`, `partial_page`, `splice_pipe_desc`, actor typedefs, and function prototypes for pipe/file/socket splice paths and dynamic pipe sizing. Depends on pipe internals via `pipe_fs_i.h`.
- Integration / risks / study notes: this is the common contract between generic splice helpers and filesystem/socket actors. Risks visible here are flag interpretation subtleties (`NONBLOCK` only covers pipe splicing, not necessarily endpoint blocking), ownership/lifetime of page arrays in `splice_pipe_desc`, and callback-driven EOF/wakeup behavior.

## `sources/bpf-next/include/linux/spmi.h`
- Purpose / key symbols / deps: kernel bus API for SPMI. Defines bus command opcodes, `spmi_device`, `spmi_controller`, `spmi_driver`, registration helpers, managed allocation helpers, and convenience register/command prototypes. Depends on the driver core, OF/devicetable support, and device-managed resource conventions.
- Integration / risks / study notes: controller drivers implement `cmd/read_cmd/write_cmd`; slave drivers bind through `spmi_driver`. Risks are bus-address width differences (`u8` vs `u16` accesses), reference counting through embedded `struct device`, and runtime-PM semantics described in comments rather than enforced by type system.

## `sources/bpf-next/include/linux/sprintf.h`
- Purpose / key symbols / deps: declarations for kernel printf/scanf formatting APIs: `sprintf`, `snprintf`, `scnprintf`, `vs*`, `kasprintf`, `kvasprintf_const`, `sscanf`, plus pointer-hash control and Rust formatter hook `%pA`. Uses `__printf/__scanf` attributes and `gfp_t`.
- Integration / risks / study notes: this is declaration-only, but the notable integration point is kernel-specific pointer hashing (`no_hash_pointers`, `hash_pointers_finalize`) and allocator-backed string formatting with GFP context. Risk centers on size-handling differences (`snprintf` vs `scnprintf`) and exposing unhashed pointers if policy is changed.

## `sources/bpf-next/include/linux/sram.h`
- Purpose / key symbols / deps: tiny generic SRAM exec-copy API. Declares `sram_exec_copy()` when `CONFIG_SRAM_EXEC`, otherwise provides a stub returning `NULL`.
- Integration / risks / study notes: callers must be config-aware and treat `NULL` as “feature unavailable.” The API surface suggests executable SRAM relocation/copy support backed by a `gen_pool`, but behavior is otherwise external.

## `sources/bpf-next/include/linux/srcu.h`
- Purpose / key symbols / deps: top-level Sleepable RCU API. It selects tiny/tree backend, defines init variants, read-flavor constants, dereference helpers, all read-side entry/exit variants (`normal`, `fast`, `fast_updown`, `nmisafe`, tracing-safe), synchronization/polling APIs, lockdep integration, and lock-guard constructors. Depends heavily on `rcupdate.h`, workqueues, `rcu_segcblist.h`, and config gates such as `CONFIG_TINY_SRCU`, `CONFIG_TREE_SRCU`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_NEED_SRCU_NMI_SAFE`, and `CONFIG_PROVE_RCU`.
- Integration / risks / study notes: the most important visible rule is flavor discipline: a given `srcu_struct` must be initialized for the flavor being used, and some flavors cannot mix. Risks are context constraints (same-context unlock for normal flavor, RCU-watching requirement for fast flavors, NMI restrictions for updown paths) and the fact that lockdep coverage differs between tracing/notrace helpers.

## `sources/bpf-next/include/linux/srcutiny.h`
- Purpose / key symbols / deps: tiny SRCU backend for small systems. Defines compact `struct srcu_struct` with dual nesting counters, grace-period state, callback queue, work/irq_work, and inline implementations for lock/unlock and fast conversions using integer-index/pointer tricks.
- Integration / risks / study notes: tiny SRCU uses global-ish small-state bookkeeping instead of per-CPU trees, and many advanced operations collapse to `synchronize_srcu()`. Risks are hidden in the simplified indexing (`idx` encoded into fake percpu pointers), preemption-based critical sequencing, and no-op flavor checks, so misuse won’t be caught here unless higher-level debug config does it.

## `sources/bpf-next/include/linux/srcutree.h`
- Purpose / key symbols / deps: full tree SRCU backend. Defines `srcu_ctr`, per-CPU `srcu_data`, combining-tree `srcu_node`, update-side `srcu_usage`, full `srcu_struct`, static-definition macros (including module special-case metadata), fast-reader inline implementations, and flavor checking hook `__srcu_check_read_flavor()`.
- Integration / risks / study notes: this backend exposes the real scalability machinery: per-CPU counters, callback queues, combining tree, GP sequencing, barrier state, and delayed/irq work. Risks include complex state-machine transitions (`SRCU_SIZE_*`, GP state bits), reliance on implicit RCU read-side protection in fast paths, and ABI/tooling relevance through per-CPU/static initializers and special linker section `___srcu_struct_ptrs` for modules.

## `sources/bpf-next/include/linux/ssb/ssb.h`
- Purpose / key symbols / deps: primary Sonics Silicon Backplane bus header. Defines SPROM layout structs, bus/core IDs, `ssb_device`, `ssb_bus_ops`, `ssb_driver`, `ssb_bus`, registration/suspend/power/DMA APIs, and inline MMIO accessors. Depends on core Linux device, PCI, GPIO, DMA, platform, and spinlock facilities plus companion SSB subheaders.
- Integration / risks / study notes: this header is both firmware-description surface (`ssb_sprom`) and runtime bus contract (`ssb_bus`, `ssb_device`, bus ops). Risks are large config- and host-bus-dependent unions/fields, internal-only members mixed with driver-visible ones, and many access patterns requiring `bustype` checks or spinlock protection (`bar_lock`, `gpio_lock`).

## `sources/bpf-next/include/linux/ssb/ssb_driver_chipcommon.h`
- Purpose / key symbols / deps: CHIPCOMMON core register map and helper API for SSB. Provides extensive register offsets/bitfields for clocks, GPIO, flash, OTP, JTAG, PMU, watchdog, and the `ssb_chipcommon`/`ssb_chipcommon_pmu` structs plus helper prototypes and access macros.
- Integration / risks / study notes: this is binary-tooling-relevant in the strongest sense: it is a hardware ABI map. Risks are revision-sensitive semantics embedded in macros/comments, numerous chip-specific constants, and the need to pair raw register ops with the right clock/PMU model before interpreting status or programming timings.

## `sources/bpf-next/include/linux/ssb/ssb_driver_extif.h`
- Purpose / key symbols / deps: External Interface core register map and optional driver API. Defines address-space layout, GPIO register helper macros with `BUILD_BUG_ON`, register offsets/bitfields, watchdog constants, and either real `ssb_extif` APIs or stubs depending on `CONFIG_SSB_DRIVER_EXTIF`.
- Integration / risks / study notes: this abstracts EXTIF-backed GPIO/serial/watchdog/timing services for BCM47xx-era devices. Risks are revision/platform specificity and silent stub behavior when the driver config is off, so callers must treat zero/false results carefully.

## `sources/bpf-next/include/linux/ssb/ssb_driver_gige.h`
- Purpose / key symbols / deps: SSB Gigabit Ethernet shim definitions. Declares register offsets/flags, `struct ssb_gige`, detection helpers from `pci_dev`, board/chip capability helpers, MAC/PHY address accessors, and init/IRQ mapping hooks under `CONFIG_SSB_DRIVER_GIGE`.
- Integration / risks / study notes: it bridges an SSB core into PCI-oriented Ethernet logic using embedded `pci_ops`/resources. Risks are strong dependence on boardflags/SPROM contents, hard-coded chip quirks (`0x4785` cases), and non-unloadable design noted in comments.

## `sources/bpf-next/include/linux/ssb/ssb_driver_mips.h`
- Purpose / key symbols / deps: SSB MIPS core support definitions. Declares serial-flash/parallel-flash descriptors, serial-port description, `ssb_mipscore`, and init/clock/IRQ helpers when `CONFIG_SSB_DRIVER_MIPS` is enabled; otherwise stubs.
- Integration / risks / study notes: this is the MIPS-host side of board bring-up, exposing firmware/flash topology and UART information. Risk is that most behavior disappears behind stubs when the config is off, so generic users must not assume presence.

## `sources/bpf-next/include/linux/ssb/ssb_driver_pci.h`
- Purpose / key symbols / deps: SSB PCI core register map and PCI-core helper API. Defines control/arbiter/interrupt/mailbox/GPIO/SB-to-PCI translation/SPROM offsets, boardflags, `struct ssb_pcicore`, and setup/IRQ-routing helpers behind `CONFIG_SSB_DRIVER_PCICORE`.
- Integration / risks / study notes: this is another hardware ABI map; driver code uses it to configure host/cardbus modes and interrupt vectors. Risks are revision-dependent register availability and translation mode bitfields that directly affect DMA and config-space access.

## `sources/bpf-next/include/linux/ssb/ssb_embedded.h`
- Purpose / key symbols / deps: narrow embedded-SoC SSB helper API. Declares generic watchdog and GPIO operations on `struct ssb_bus`.
- Integration / risks / study notes: it is an abstraction layer over chipcommon/extif/gpio-core details for embedded users. Semantics are entirely delegated; study together with chipcommon/extif implementations.

## `sources/bpf-next/include/linux/ssb/ssb_regs.h`
- Purpose / key symbols / deps: foundational SSB address map and backplane register/SPROM definitions. Covers global MMIO regions, per-core config registers, backplane state bits, SPROM sizes/revisions/layouts through rev 8+, boardflag meanings, and address-match encoding.
- Integration / risks / study notes: this file is central to firmware parsing and low-level enumeration; many other SSB headers depend on these constants. Risks are very high if misused because fields vary by SPROM revision and endianness/packing assumptions are encoded only in comments/macros.

## `sources/bpf-next/include/linux/ssbi.h`
- Purpose / key symbols / deps: SSBI bus accessor declarations with simple regmap-style wrappers. Declares `ssbi_write`, `ssbi_read`, and inline single-byte `ssbi_reg_read`/`ssbi_reg_write`.
- Integration / risks / study notes: the wrappers assume 8-bit register payloads and pass `context` directly as a `struct device *` to lower APIs. Risk is width truncation on write and the loose typing of `context`.

## `sources/bpf-next/include/linux/stackdepot.h`
- Purpose / key symbols / deps: stack trace deduplication API. Defines `depot_stack_handle_t`, handle bit layout, pool sizing constants, optional internal `stack_record`/`handle_parts` under `CONFIG_STACKDEPOT`, init paths, save/fetch/print/put APIs, and extra-bit helpers.
- Integration / risks / study notes: important visible design points are optional refcounting via `STACK_DEPOT_FLAG_GET`, early-vs-late init paths, and handle bit stealing for user metadata. Risks are context-sensitive allocation rules (`STACK_DEPOT_FLAG_CAN_ALLOC`), handle 0 meaning failure, and refcount leaks/overflow if `put` does not match `GET`.

## `sources/bpf-next/include/linux/stackprotector.h`
- Purpose / key symbols / deps: stack-canary setup surface. Defines `CANARY_MASK` based on word size/endian, `get_random_canary()`, and conditionally includes arch boot init hook `boot_init_stack_canary()` when stack protector or arm64 pointer auth is enabled.
- Integration / risks / study notes: the main visible policy is zeroing one canary byte on 64-bit to blunt unterminated-string leaks. Risk is architecture dependence: actual installation is in `asm/stackprotector.h`, and without relevant config the init hook is a no-op.

## `sources/bpf-next/include/linux/stacktrace.h`
- Purpose / key symbols / deps: generic stack-walking and stacktrace capture API. Supports arch-provided callback walkers under `CONFIG_ARCH_STACKWALK`, generic save/print helpers under `CONFIG_STACKTRACE`, a legacy `struct stack_trace` interface when arch stackwalk is absent, and reliable-trace API gated by `CONFIG_HAVE_RELIABLE_STACKTRACE`.
- Integration / risks / study notes: this header cleanly separates architecture walking from generic formatting/storage. Risks are explicit: reliability guarantees only exist through dedicated interfaces, non-current task walking requires inactive/pinned stacks, and the fallback reliable helper returns `-ENOSYS` when unsupported.

## `sources/bpf-next/include/linux/start_kernel.h`
- Purpose / key symbols / deps: single-purpose declaration of `start_kernel()` with `asmlinkage`, `__init`, and `__noreturn`.
- Integration / risks / study notes: this is a boot entry-point declaration header, not a behavioral definition. ABI relevance is the calling convention and section attributes.

## `sources/bpf-next/include/linux/stat.h`
- Purpose / key symbols / deps: kernel-side stat metadata definitions. Re-exports mode macros, `UTIME_NOW/UTIME_OMIT`, and defines `struct kstat` with rich `statx`-style fields including attributes, timestamps, mount/subvolume IDs, direct-I/O alignment, and atomic write limits.
- Integration / risks / study notes: `kstat` is richer than legacy user ABI structs and carries mask-driven “which fields are valid” semantics. Risks include confusing kernel-internal `result_mask`/attribute bits with user-visible ABI and assuming all advanced fields are always populated.

## `sources/bpf-next/include/linux/statfs.h`
- Purpose / key symbols / deps: kernel-side filesystem stat definitions. Declares `struct kstatfs`, mount-flag constants `ST_*`, `vfs_get_fsid()`, and helper conversions `u64_to_fsid()` and `uuid_to_fsid()`.
- Integration / risks / study notes: notable here is that `ST_VALID` shares a value with `MS_REMOUNT` but is semantically different, as the comment warns. Risks are endianness assumptions in `uuid_to_fsid()` and conflating kernel `kstatfs` with user ABI forms.

## `sources/bpf-next/include/linux/static_call.h`
- Purpose / key symbols / deps: static-call API and implementation dispatch. Exposes declaration/definition/update/query/export macros, runtime init hooks, arch transformation hook, NULL/RET0 specializations, and three implementation tiers: inline-patched arch support, trampoline-only arch support, or generic function-pointer fallback. Depends on CPU hotplug locking, `static_call_types.h`, and optional `asm/static_call.h`.
- Integration / risks / study notes: this is performance- and tooling-sensitive infrastructure; inline mode relies on objtool/compiler-plugin generated `.static_call_sites` data and may patch callsites/trampolines at runtime. Risks are conditional NULL-call semantics (`static_call_cond()` required for nullable targets), architecture-ABI dependence of `RET0`, and differing symbol export surfaces between full and trampoline-only exports.

## `sources/bpf-next/include/linux/static_call_types.h`
- Purpose / key symbols / deps: low-level type and macro layer for static calls. Defines symbol naming conventions for keys/trampolines, site-flag bits, `struct static_call_site`, `DECLARE_STATIC_CALL`, and the exact shape of `struct static_call_key` depending on inline/non-inline support. Also defines `static_call(name)` expansion.
- Integration / risks / study notes: this header matters for binary tooling because it names linker-visible symbols and the `.static_call_sites` schema. Risks include module/vmlinux differences (`static_call_mod`), low-bit flag encoding in site keys, and addressability tricks needed so tooling can retain symbols.

## `sources/bpf-next/include/linux/static_key.h`
- Purpose / key symbols / deps: compatibility include forwarding to `<linux/jump_label.h>`.
- Integration / risks / study notes: no standalone semantics; it preserves older include usage while tying “static key” users to jump-label infrastructure.

## `sources/bpf-next/include/linux/stdarg.h`
- Purpose / key symbols / deps: kernel `va_list` wrapper over compiler builtins, defining `va_start`, `va_end`, `va_arg`, and `va_copy`.
- Integration / risks / study notes: purely compiler-facing portability glue. Behavior is whatever the compiler builtin ABI provides.

## `sources/bpf-next/include/linux/stddef.h`
- Purpose / key symbols / deps: kernel-local foundational C helpers. Defines `NULL`, boolean enum constants, `offsetof`, `sizeof_field`, `offsetofend`, `struct_group*` helpers, flexible-array declaration helper, and trailing-overlap macros. Includes UAPI stddef base.
- Integration / risks / study notes: this header is heavily used for layout-safe metaprogramming. Risks are mostly around structure-layout tricks: `struct_group` and overlap helpers are meant to preserve exact layout, so misuse can create subtle aliasing/layout assumptions.

## `sources/bpf-next/include/linux/stm.h`
- Purpose / key symbols / deps: System Trace Module infrastructure API. Defines STP packet types/flags, source types, device/source descriptor structs (`stm_data`, `stm_source_data`), and registration/write functions. Depends on the device model and module ownership.
- Integration / risks / study notes: the key contract is callback-driven packet emission with strict return rules documented in comments, plus source/device linking. Risks are unsupported packet/flag combinations returning `-ENOTSUPP`, channel/master allocation policy complexity, and the distinction between software-visible master numbering and hardware override.

## `sources/bpf-next/include/linux/stmmac.h`
- Purpose / key symbols / deps: platform-data/configuration contract for the Synopsys STMMAC Ethernet driver family. Defines queue limits, offload/CSR clock constants, AXI/DMA/queue config structs, address customization struct, core-type enum, many feature flags, and the large `plat_stmmacenet_data` with clocks, resets, phylink/PCS hooks, queue scheduling, timestamping, and board-specific callbacks.
- Integration / risks / study notes: this header is the glue layer between SoC/platform code and the generic stmmac driver. Risks are high because many fields are optional, version-specific, or mutually constraining: PHY-interface semantics are carefully documented, DMA/AXI burst knobs affect hardware behavior, and mis-set flags/clocks/reset hooks can silently break link, timestamp, or power-management behavior.

## `sources/bpf-next/include/linux/stmp3xxx_rtc_wdt.h`
- Purpose / key symbols / deps: tiny platform-data hook for the STMP3xxx RTC watchdog, exposing `struct stmp3xxx_wdt_pdata` with `wdt_set_timeout`.
- Integration / risks / study notes: this is legacy callback-style board glue. Behavior is entirely delegated to platform code, so validation must happen in the consumer.

## `sources/bpf-next/include/linux/stmp_device.h`
- Purpose / key symbols / deps: helper definitions for STMP-style register blocks. Defines SET/CLR/TOG register offsets and declares `stmp_reset_block(void __iomem *)`.
- Integration / risks / study notes: small but hardware-facing; the fixed offset scheme is the important contract for register access patterns. Risk is assuming all devices use this layout when only “stmp style” blocks do.
