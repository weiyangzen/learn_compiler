## `sources/bpf-next/include/linux/atomic/atomic-instrumented.h`
- Purpose: generated wrapper layer that exposes the public `atomic_*`, `atomic64_*`, `atomic_long_*`, `xchg*`, `cmpxchg*`, and `try_cmpxchg*` APIs with explicit sanitizer/concurrency instrumentation before delegating to corresponding `raw_*` primitives.
- Important symbols/config: includes `<linux/build_bug.h>`, `<linux/compiler.h>`, and `<linux/instrumented.h>`; every wrapper is `static __always_inline`; ordering variants are encoded by naming (`_acquire`, `_release`, `_relaxed`) and by extra KCSAN hooks such as `kcsan_mb()` and `kcsan_release()`.
- Dependencies: assumes `atomic_t`, `atomic64_t`, `atomic_long_t`, `raw_atomic*`, `raw_atomic64*`, `raw_atomic_long*`, `raw_xchg*`, `raw_cmpxchg*`, and instrumentation helpers like `instrument_atomic_read_write()` exist elsewhere; this header is glue, not an implementation of atomic instructions.
- Integration role: centralizes the rule “instrumented by default, raw only for `noinstr`/instrumentation-unsafe paths,” so generic kernel code gets KASAN/KCSAN visibility without changing call sites.
- Risks/study notes: very repetitive generated code means correctness depends on the generator script, not hand review; the contract difference between public `atomic_*` and `raw_atomic_*` is critical; `try_cmpxchg*` additionally instruments the caller-provided `old` pointer, which matters for race/debug visibility.

## `sources/bpf-next/include/linux/atomic/atomic-long.h`
- Purpose: generated type-adaptation layer mapping `atomic_long_t` operations onto either `atomic64_t` or `atomic_t` backends depending on `CONFIG_64BIT`.
- Important symbols/config: `typedef atomic64_t atomic_long_t` on 64-bit and `typedef atomic_t atomic_long_t` otherwise; `ATOMIC_LONG_INIT`, `atomic_long_cond_read_acquire`, and `atomic_long_cond_read_relaxed` are config-dependent aliases.
- Dependencies: uses `<asm/types.h>` plus raw atomic backends (`raw_atomic*` and `raw_atomic64*`); wrappers are `static __always_inline` and preserve naming/ordering symmetry with the base APIs.
- Integration role: gives architecture-neutral kernel code a “machine word sized atomic” API without scattering `#ifdef CONFIG_64BIT` across users.
- Risks/study notes: width changes across architectures, so persisted values, casts, and pointer conversions need care; `raw_atomic_long_try_cmpxchg*()` casts `long *` to `(s64 *)` or `(int *)`, showing the API relies on exact backend width/layout compatibility.

## `sources/bpf-next/include/linux/attribute_container.h`
- Purpose: declares a generic container abstraction for attaching attribute groups or class-device style attributes to devices that match container-specific criteria.
- Important symbols/config: `struct attribute_container` holds registration state (`node`, `containers`), association data (`class`, `grp`, `attrs`), a `match()` callback, and `flags`; only visible flag is `ATTRIBUTE_CONTAINER_NO_CLASSDEVS`.
- Dependencies: includes `<linux/list.h>` and `<linux/klist.h>`; forward-declares `struct device`; relies on device model types like `struct class`, `struct attribute_group`, and `struct device_attribute`.
- Integration role: exported functions cover lifecycle and trigger points: register/unregister containers, create/add/remove per-device representations, map class devices back to containers/attrs, and safely trigger callbacks with optional undo.
- Risks/study notes: this header is API-only, so locking/lifetime guarantees are not visible here; callback signatures carry three `struct device *` parameters, so understanding producer/consumer roles requires reading the implementation.

## `sources/bpf-next/include/linux/audit.h`
- Purpose: primary internal audit subsystem interface covering rule structures, runtime logging helpers, task context accessors, and syscall/object audit hooks.
- Important symbols/config: key data types include `struct audit_krule`, `struct audit_field`, `struct audit_sig_info`, `struct audit_ntp_data`, and `enum audit_nfcfgop`; `AUDIT_STATUS_ALL`, `AUDIT_TTY_*`, `AUDIT_CFG_LSM_*`, and inode-type flags define common audit state.
- Dependencies: pulls in scheduler/task state, ptrace, audit arch definitions, and UAPI audit/fanotify headers; many helpers depend on task fields like `task->loginuid`, `task->sessionid`, and `task->audit_context`.
- Integration role: heavy use of `#ifdef CONFIG_AUDIT` and `#ifdef CONFIG_AUDITSYSCALL` provides zero/NULL/no-op stubs when auditing is disabled, letting callers invoke audit hooks unconditionally with minimal runtime cost.
- Risks/study notes: behavior hinges on `audit_context()` and `audit_dummy_context()` fast paths, so understanding when hooks actually emit records is essential; `audit_syscall_exit()` depends on arch helpers from `<asm/syscall.h>`; the rule structures expose pointers to watch/tree/LSM state but not ownership semantics.

## `sources/bpf-next/include/linux/audit_arch.h`
- Purpose: small arch-facing companion header for audit syscall classification.
- Important symbols/config: `enum auditsc_class_t` enumerates syscall classes used by audit filtering (`NATIVE`, `COMPAT`, `OPEN`, `OPENAT`, `SOCKETCALL`, `EXECVE`, `OPENAT2`); exports `audit_classify_compat_syscall()`.
- Dependencies: declares external compat class arrays like `compat_write_class[]` and `compat_signal_class[]`; consumers need the matching definitions elsewhere.
- Integration role: separates architecture/ABI-specific syscall grouping from generic audit logic in `audit.h`/auditsc code.
- Risks/study notes: only compat-specific arrays are declared here, so native-class data must live elsewhere; consumers must keep enum/class tables synchronized with actual syscall numbering logic.

## `sources/bpf-next/include/linux/auto_dev-ioctl.h`
- Purpose: thin kernel wrapper that re-exports the userspace-visible autofs device ioctl definitions.
- Important symbols/config: only includes `<uapi/linux/auto_dev-ioctl.h>` behind a normal include guard.
- Dependencies: entirely dependent on the UAPI header for actual constants/structures.
- Integration role: lets in-kernel code include the same ioctl definitions without reaching into UAPI paths directly.
- Risks/study notes: no local policy or translation layer exists here; any semantic detail must be taken from the UAPI file.

## `sources/bpf-next/include/linux/auto_fs.h`
- Purpose: wrapper header for autofs core definitions, combining kernel FS/ioctl dependencies with exported UAPI autofs definitions.
- Important symbols/config: includes `<linux/fs.h>`, `<linux/ioctl.h>`, and `<uapi/linux/auto_fs.h>`; defines no new APIs itself.
- Dependencies: depends on VFS and ioctl core headers because autofs kernel users likely need those types/macros alongside the UAPI constants.
- Integration role: convenience include point for internal autofs code or related subsystems.
- Risks/study notes: like `auto_dev-ioctl.h`, this file is structural rather than behavioral; actual ABI details are in the UAPI header.

## `sources/bpf-next/include/linux/auxiliary_bus.h`
- Purpose: public kernel API for the auxiliary bus, defining both auxiliary devices and auxiliary drivers plus registration/lifecycle helpers.
- Important symbols/config: `struct auxiliary_device` embeds `struct device`, a logical `name`, numeric `id`, and sysfs IRQ tracking state (`xarray`, `mutex`, `irq_dir_exists`); `struct auxiliary_driver` mirrors standard driver-model callbacks (`probe`, `remove`, `shutdown`, `suspend`, `resume`) and carries an `id_table`.
- Dependencies: includes `<linux/device.h>` and `<linux/mod_devicetable.h>`; relies on core driver model, module infrastructure, `KBUILD_MODNAME`, sysfs, xarray, mutexes, and PM types.
- Integration role: provides both low-level registration (`auxiliary_device_init/add/delete/uninit`, `__auxiliary_driver_register`) and higher-level creators (`auxiliary_device_create`, devm variants); helper macros bind names to the module and reduce driver boilerplate (`module_auxiliary_driver`).
- Risks/study notes: lifecycle rules are explicit and important: parent drivers own memory, must provide a valid release callback, and must call delete then uninit; `auxiliary_device_uninit()` destroys the sysfs mutex and drops the device ref, so double-uninit or wrong ordering would be dangerous.

## `sources/bpf-next/include/linux/auxvec.h`
- Purpose: kernel-side include wrapper for auxiliary vector constants plus one local size macro.
- Important symbols/config: includes `<uapi/linux/auxvec.h>` and defines `AT_VECTOR_SIZE_BASE 24`, documented as the count of base auxv entries excluding `AT_NULL`, `AT_IGNORE`, and `AT_NOTELF`.
- Dependencies: actual `AT_*` constants come from the UAPI header.
- Integration role: gives kernel code a canonical base auxv size constant alongside the UAPI definitions.
- Risks/study notes: `AT_VECTOR_SIZE_BASE` is tightly coupled to the set of defined `AT_*` entries “above”; if the UAPI list changes, this count must be updated consistently.

## `sources/bpf-next/include/linux/average.h`
- Purpose: macro generator for fixed-precision exponentially weighted moving average helpers with compile-time-validated parameters.
- Important symbols/config: `DECLARE_EWMA(name, _precision, _weight_rcp)` emits a struct plus `init`, `read`, and `add` helpers; compile-time guards enforce constant arguments, `_precision <= 30`, and power-of-two `_weight_rcp`.
- Dependencies: uses `<linux/bug.h>`, `<linux/compiler.h>`, and `<linux/log2.h>`; runtime update path uses `READ_ONCE`, `WRITE_ONCE`, and `ilog2()`.
- Integration role: creates cheap per-type EWMA helpers specialized at compile time rather than a generic runtime-configured implementation.
- Risks/study notes: arithmetic is fixed-point in `unsigned long`, so range/overflow behavior depends on platform word size and chosen precision; `read()` truncates fractional bits; the first sample bypasses smoothing and seeds the accumulator directly.
