## `sources/bpf-next/include/linux/comedi/comedilib.h`
Purpose: thin in-kernel COMEDI client API for opening/closing a COMEDI device and performing basic digital I/O queries/configuration.

- Important symbols: `comedi_open_from()`, `comedi_close_from()` are the real entry points; `comedi_open()`/`comedi_close()` are inline wrappers hardcoding `from = -1`. DIO helpers include `comedi_dio_get_config()`, `comedi_dio_config()`, `comedi_dio_bitfield2()`, plus subdevice/channel discovery helpers.
- Dependencies: depends on `struct comedi_device` being defined elsewhere; this header only exposes function signatures.
- Integration role: consumer-facing header for other kernel code that wants to talk to COMEDI devices without reaching into lower-level driver internals.
- Risks: string path parsing is delegated to `comedi_open_from()`; callers depend on the fake `/dev/comediN` naming convention. Lifetime and locking rules are not described here.
- Study notes: this is intentionally narrow; actual behavior, error codes, and permission/lifetime semantics live in implementation files not shown.

## `sources/bpf-next/include/linux/compaction.h`
Purpose: public MM compaction interface and result taxonomy, with config-gated stubs when compaction is disabled.

- Important symbols: `enum compact_priority`, `enum compact_result`, `compact_gap(order)`, `current_is_kcompactd()`, and exported compaction control APIs such as `try_to_compact_pages()`, `compaction_suitable()`, `wakeup_kcompactd()`.
- Configuration: `CONFIG_COMPACTION` switches between real declarations and no-op/false inline fallbacks. `CONFIG_SYSFS && CONFIG_NUMA` additionally gates node registration helpers.
- Dependencies: refers to MM types such as `struct zone`, `pg_data_t`, `struct page`, `gfp_t`, `struct alloc_context`, and task flags like `PF_KCOMPACTD`.
- Integration role: shared contract between page allocator/reclaim code and compaction implementation; headers using it can compile even without compaction support.
- Risks: `enum compact_result` is tracepoint-coupled; comment explicitly warns additions must be mirrored in trace headers. Stubbed false/no-op behavior can materially change call-site logic across configs.
- Study notes: `compact_gap()` encodes policy, not just math; it deliberately overprovisions migration targets to improve success odds.

## `sources/bpf-next/include/linux/compat.h`
Purpose: central architecture-neutral declarations/macros for 32-bit compatibility syscalls and compat ABI data structures on 64-bit kernels or mixed-ABI systems.

- Important symbols: `COMPAT_SYSCALL_DEFINE*`/`COMPAT_SYSCALL_DEFINEx` macros, large catalog of `compat_sys_*` syscall prototypes, ABI structs like `compat_iovec`, `compat_sigaction`, `compat_siginfo`, `compat_flock{,64}`, `compat_rusage`, `compat_sigevent`, networking compat structs, and helpers like `compat_ptr()`, `ptr_to_compat()`, `put_compat_sigset()`.
- Configuration: major branching on `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_COMPAT`, endianness, time ABI (`COMPAT_USE_64BIT_TIME`), and many arch feature macros (`__ARCH_WANT_*`, `CONFIG_X86_X32_ABI`, etc.).
- Dependencies: pulls in many UAPI/kernel ABI headers plus arch headers (`asm/compat.h`, `asm/siginfo.h`, `asm/signal.h`, `asm/syscall_wrapper.h`).
- Integration role: this is the kernel’s compat ABI nexus; syscall tables, arch glue, signal handling, FS/socket/ioctl layers, and user-copy helpers depend on its layout guarantees.
- Risks: this file is layout-sensitive and endian-sensitive. Structures like `compat_siginfo` and sigset conversion helpers are easy to break across architectures. The syscall aliasing macro machinery also relies on compiler attributes and exact calling conventions.
- Study notes: treat it as ABI surface, not ordinary internal API. The macros split syscall entry into alias/sign-extension/do-work layers, which is key to understanding compat syscall definitions elsewhere.

## `sources/bpf-next/include/linux/compiler-clang.h`
Purpose: Clang-specific compiler feature/attribute normalization layered under `compiler_types.h`.

- Important symbols: redefined `__cleanup`, sanitizer feature shims (`__SANITIZE_ADDRESS__`, `__SANITIZE_THREAD__`, `__SANITIZE_MEMORY__`), no-sanitize attributes, asm constraint overrides (`ASM_INPUT_G`, `ASM_INPUT_RM`, `ASM_OUTPUT_RM`), diagnostic pragma helpers, `KASAN_ABI_VERSION`, `CC_HAS_TYPEOF_UNQUAL`.
- Configuration: `CONFIG_ARCH_USE_BUILTIN_BSWAP` and sanitizer feature detection via `__has_feature(...)`.
- Dependencies: must only be included via `<linux/compiler.h>` after base compiler macros exist.
- Integration role: hides Clang version quirks from the rest of the tree so generic compiler code can use stable macros.
- Risks: many definitions emulate newer Clang/GCC-style macros on older Clang; behavior depends on precise compiler feature detection. Sanitizer attribute semantics differ from GCC and are normalized here.
- Study notes: this header is mostly policy around toolchain bugs/behavior changes, especially cleanup warnings, coverage, KMSAN, and asm constraint quality.

## `sources/bpf-next/include/linux/compiler-context-analysis.h`
Purpose: optional Clang thread-safety/context-analysis annotation layer for lock/context reasoning in kernel code.

- Important symbols: attribute wrappers like `__guarded_by`, `__must_hold`, `__acquires`, `__releases`, `__context_unsafe`, `context_lock_struct()`, `token_context_lock()`, `context_unsafe(...)`, and no-op acquire/release helper functions/macros.
- Configuration: active only when `WARN_CONTEXT_ANALYSIS` is set and neither `__CHECKER__` nor `__GENKSYMS__` are defined; otherwise everything degrades to no-ops.
- Dependencies: relies on compiler diagnostic helpers (`__diag_*`) and Clang capability/thread-safety attributes.
- Integration role: lets kernel code annotate abstract lock-like contexts beyond runtime lockdep, while remaining buildable on unsupported compilers/configs.
- Risks: the enabled path is heavily macro-driven and overloadable; misuse can silently turn analysis off or encode incorrect lock semantics. The disabled path compiles everything away, so annotations are non-enforcing outside supported builds.
- Study notes: `context_lock_struct()` is the core abstraction; it manufactures both a capability-typed struct and helper functions the compiler understands.

## `sources/bpf-next/include/linux/compiler-gcc.h`
Purpose: GCC-specific compiler feature/attribute normalization corresponding to the Clang header.

- Important symbols: `GCC_VERSION`, `RELOC_HIDE`, `__latent_entropy`, `barrier_before_unreachable()`, sanitizer attributes, diagnostic helpers, `KASAN_ABI_VERSION`, `CC_HAS_TYPEOF_UNQUAL`.
- Configuration: `CONFIG_ARCH_USE_BUILTIN_BSWAP`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_KCOV`, and sanitizer predefines drive conditional definitions.
- Dependencies: included only via the common compiler layer.
- Integration role: centralizes GCC-version workarounds and feature toggles so generic kernel code does not branch on raw `__GNUC__` everywhere.
- Risks: some macros intentionally paper over GCC optimizer bugs (`RELOC_HIDE`, `barrier_before_unreachable`) or feature misbehavior (`__alloc_size__` removal before GCC 9.1). These are correctness-sensitive, not cosmetic.
- Study notes: unlike Clang, GCC has no KMSAN support here, and coverage/no-sanitize support is more version-gated.

## `sources/bpf-next/include/linux/compiler-version.h`
Purpose: synthetic build dependency header to force full rebuilds when compiler identity or related generated compiler metadata changes.

- Important symbols: include guard enforcement and conditional includes of `generated/gcc-plugins.h`, `generated/randstruct_hash.h`, and `generated/integer-wrap.h`.
- Configuration: `GCC_PLUGINS`, `RANDSTRUCT`, `INTEGER_WRAP`.
- Dependencies: intentionally referenced by build machinery/fixdep, not ordinary source logic.
- Integration role: ensures cross-translation-unit consistency when compiler version string, GCC plugins, randstruct seed, or integer-wrap sanitizer behavior changes.
- Risks: this file is build-system sensitive. Removing or weakening these includes can create ODR/ABI mismatches across objects compiled with different compiler/plugin state.
- Study notes: the comment about `CONFIG_CC_VERSION_TEXT` is the real reason this header exists.

## `sources/bpf-next/include/linux/compiler.h`
Purpose: higher-level generic compiler/runtime utility header layered on `compiler_types.h`, especially for branch profiling, barriers, symbol retention, and compile-time predicates.

- Important symbols: `likely()/unlikely()` with optional ftrace branch profiling, `barrier()`, `barrier_data()`, `unreachable()`, `KENTRY()`, `OPTIMIZER_HIDE_VAR()`, `data_race()`, array/string type assertions, `TYPEOF_UNQUAL`, `offset_to_ptr()`, `__ADDRESSABLE`, `__is_constexpr`, `statically_true`, `const_true`.
- Configuration: large branching on `__KERNEL__`, `CONFIG_TRACE_BRANCH_PROFILING`, `CONFIG_PROFILE_ALL_BRANCHES`, `CONFIG_OBJTOOL`, `CONFIG_CFI`, `BUILD_VDSO`.
- Dependencies: uses compiler attribute/type helpers plus ftrace/KCSAN/context-analysis hooks and `asm/rwonce.h`.
- Integration role: common utility layer used nearly everywhere in kernel C code for low-level optimization and tooling coordination.
- Risks: several macros deliberately affect instrumentation and analysis state (`data_race`, branch profiling, unreachable handling). Misuse can hide races or mislead tooling.
- Study notes: `likely()` is not always a pure branch hint here; under tracing configs it updates per-site profiling metadata in special sections.

## `sources/bpf-next/include/linux/compiler_attributes.h`
Purpose: canonical catalog of mostly unconditional compiler attribute wrappers used across the kernel.

- Important symbols: wrappers like `__aligned`, `__always_inline`, `__cleanup`, `__printf`, `__section`, `__packed`, `__used`, `__must_check`, `fallthrough`, `noinline`, `__noreturn`, `__disable_sanitizer_instrumentation`, and many optional `__has_attribute`-gated forms.
- Configuration: mostly compiler-capability based, not Kconfig-based.
- Dependencies: relies on `__has_attribute` support being available via earlier compiler setup.
- Integration role: shared vocabulary so the rest of the tree can express attributes portably without compiler/version litter.
- Risks: some wrappers intentionally become empty on unsupported compilers, so semantics may vary by toolchain. `__deprecated` is intentionally blanked to suppress warnings globally.
- Study notes: this is the low-level attribute dictionary; policy-heavy combinations live in `compiler_types.h` and `compiler-{gcc,clang}.h`.

## `sources/bpf-next/include/linux/compiler_types.h`
Purpose: foundational compiler abstraction layer defining address-space annotations, compiler feature fallbacks, instrumentation-related attributes, compile-time assertions, and assorted type utilities.

- Important symbols: `__has_builtin` fallback, `auto` alias to `__auto_type`, sparse address-space markers (`__user`, `__iomem`, `__percpu`, `__rcu`), inclusion of compiler-specific headers, `notrace`, `__naked`, inline semantics, sanitizer helper attributes, `__counted_by*`, `noinstr`, `__alloc_size`, `__struct_size`, `__flex_counter`, `asm_inline`, `__same_type`, `__unqual_scalar_typeof`, `compiletime_assert`.
- Configuration: extensive branching on `__CHECKER__`, `__KERNEL__`, compiler family, sanitizer state, `CONFIG_*` feature tests, endianness, LTO/dead-code elimination.
- Dependencies: includes `compiler-context-analysis.h`, `compiler_attributes.h`, compiler-family headers, and optional `asm/compiler.h`.
- Integration role: this is the root contract for most compiler- and analysis-related kernel macros; virtually all other headers depend on it transitively.
- Risks: extremely configuration-sensitive; many definitions change semantics between sparse, GCC, Clang, and sanitizer builds. ABI/layout helpers like `__counted_by` and address-space annotations are especially delicate.
- Study notes: this file combines both language abstraction and instrumentation policy. It is one of the key headers to understand before reading other kernel macros.

## `sources/bpf-next/include/linux/completion.h`
Purpose: public interface for kernel completions, a wait/notify synchronization primitive built on `swait`.

- Important symbols: `struct completion { unsigned int done; struct swait_queue_head wait; }`, declaration/init macros (`DECLARE_COMPLETION`, `_ONSTACK`), `init_completion()`, `reinit_completion()`, wait APIs, `complete()`, `complete_all()`, `complete_on_current_cpu()`.
- Configuration: `CONFIG_LOCKDEP` changes on-stack initialization behavior/macros.
- Dependencies: requires `<linux/swait.h>` and implementation in `kernel/sched/completion.c`.
- Integration role: widely used one-shot or reusable synchronization between tasks/contexts without exposing lower-level waitqueue details.
- Risks: `reinit_completion()` only resets `done`, not waitqueue state; callers must respect lifecycle rules. `complete_all()` requires careful reuse via reinit.
- Study notes: this header intentionally keeps the primitive small and opaque; semantics live in the wait/complete functions, not the struct fields.

## `sources/bpf-next/include/linux/component.h`
Purpose: aggregate-driver/component framework API for coordinating multi-device drivers that bind only when all required pieces are present.

- Important symbols: `struct component_ops`, `struct component_master_ops`, registration APIs (`component_add*`, `component_del`, `component_master_add_with_match`, `component_master_del`), bind/unbind helpers, match-building helpers (`component_match_add*`), compare/release helpers.
- Dependencies: relies on `struct device` and an internal `struct component_match`.
- Integration role: used by subsystems where one logical device is assembled from several independently probed component devices.
- Risks: lifetime is explicit; comments warn aggregate-driver resources cannot rely on `devm` because aggregate lifetime does not match any underlying `struct device`.
- Study notes: the framework is built around deferred matching plus bind ordering, not bus enumeration.

## `sources/bpf-next/include/linux/configfs.h`
Purpose: public kernel-side API for defining configfs items/groups/subsystems, their attributes, and dependency management.

- Important symbols: `struct config_item`, `struct config_group`, `struct config_item_type`, `struct configfs_attribute`, `struct configfs_bin_attribute`, `struct configfs_item_operations`, `struct configfs_group_operations`, `struct configfs_subsystem`; attribute-definition macros `CONFIGFS_ATTR*` and `CONFIGFS_BIN_ATTR*`; registration and dependency APIs.
- Dependencies: uses VFS-ish types (`dentry`, `file`, `vm_area_struct`), lists, krefs, mutexes, modules.
- Integration role: configfs-backed kernel modules define object hierarchies and per-item attributes through this header’s type system and callbacks.
- Risks: comments highlight strict rules around reference counting, destructors, and when dependency APIs may sleep or may not be called from configfs callbacks. Misuse is easy and can deadlock or leak.
- Study notes: unlike sysfs, configfs models user-created kernel objects. `default_groups` and `make_item`/`make_group` are the core extensibility points.

## `sources/bpf-next/include/linux/connector.h`
Purpose: kernel connector/netlink message bus API for registering callbacks and sending connector messages.

- Important symbols: queue/device/callback structs (`cn_queue_dev`, `cn_callback_entry`, `cn_dev`), callback registration (`cn_add_callback`, `cn_del_callback`), send APIs (`cn_netlink_send_mult`, `cn_netlink_send`), lower-level queue management helpers.
- Dependencies: netlink/socket stack (`struct sock`, `netlink_skb_parms`), workqueues, lists, refcounting, UAPI connector message definitions.
- Integration role: in-kernel producers/consumers use it to publish or receive connector events over netlink groups.
- Risks: send path may silently fail under memory pressure; group/port routing semantics are nontrivial. Callback lifetime uses both `refcount_t` and queue-level references.
- Study notes: `cn_netlink_send_mult()` is the real general primitive; `cn_netlink_send()` is the simpler variant without a filter hook.

## `sources/bpf-next/include/linux/console.h`
Purpose: major console/printk/VT framework header covering console drivers, VT switch callbacks, legacy console registration, and newer nbcon state/callbacks.

- Important symbols: `struct consw` for VT rendering backends, `struct console` for printk console drivers, console flag enums, nbcon types (`nbcon_state`, `nbcon_context`, `nbcon_write_context`, `enum nbcon_prio`), console iteration helpers, registration/locking APIs, `console_is_usable()`.
- Configuration: branches on `CONFIG_VGA_CONSOLE`, `CONFIG_VT`, `CONFIG_LOCKDEP`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_PRINTK`, `CONFIG_TTY`.
- Dependencies: atomic/SRCU/RCU wait/IRQ work/SMP infrastructure, VT types, tty, device/braille/printk internals.
- Integration role: this is the shared API boundary for console backends, printk core, and VT code.
- Risks: mixed legacy and nbcon models increase complexity. Some helpers require `console_srcu_read_lock()` or `console_list_lock()` invariants; violating them gives stale state or use-after-unregister bugs. The `write_atomic`/unsafe takeover semantics are subtle.
- Study notes: there are really two frameworks here: `consw` for virtual terminal display hardware and `console` for printk output devices. They intersect but are not the same abstraction.

## `sources/bpf-next/include/linux/console_struct.h`
Purpose: data structures for Linux virtual consoles, especially `vc_data` and related font/state metadata.

- Important symbols: `enum vc_intensity`, `struct vc_state`, `struct vc_font`, `struct vc_data`, `struct vc`, cursor-shape macros, `con_is_visible()`, font size helpers.
- Dependencies: VT types, wait queues, workqueues, tty port, unicode paging dictionaries.
- Integration role: low-level console/VT code and console drivers use this shared state representation for screen buffer management, cursor/font state, parser state, and saved console content.
- Risks: `vc_data` is large and stateful, with several fields marked as low-level-driver-owned or mutable. Buffer/origin/scroll invariants are easy to break.
- Study notes: the detailed scroll/origin ASCII diagram is valuable; it explains how `vc_origin`, `vc_visible_origin`, `vc_screenbuf`, and `vc_scr_end` relate.

## `sources/bpf-next/include/linux/consolemap.h`
Purpose: translation-map interface between console rendering/input code and the Unicode/8-bit mapping implementation.

- Important symbols: `enum translation_map`, conversion APIs like `inverse_translate()`, `set_translate()`, `conv_uni_to_pc()`, `conv_8bit_to_uni()`, width/recomposition helpers.
- Configuration: `CONFIG_CONSOLE_TRANSLATIONS` selects real declarations vs simple stub fallbacks.
- Dependencies: `struct vc_data`, basic integer types.
- Integration role: VT/console code can compile without translation support while retaining predictable fallback behavior.
- Risks: stub implementations are lossy and simplistic; callers must not assume full Unicode behavior when translations are disabled.
- Study notes: width and recomposition helpers indicate this layer is not just codepage conversion; it also participates in display-cell handling.

## `sources/bpf-next/include/linux/const.h`
Purpose: thin wrapper re-exporting VDSO constant macros into kernel include space.

- Important symbols: only includes `<vdso/const.h>`.
- Dependencies: VDSO constant header.
- Integration role: namespace bridge; keeps callers including a Linux path.
- Risks: none visible beyond dependency indirection.
- Study notes: this file is intentionally minimal.

## `sources/bpf-next/include/linux/container.h`
Purpose: small API for the “container” bus/device type.

- Important symbols: external `container_subsys`, `struct container_dev { struct device dev; int (*offline)(...) ; }`, and `to_container_dev()`.
- Dependencies: `<linux/device.h>` and `container_of()`.
- Integration role: lets code treat `container_dev` as a device subclass on the container bus.
- Risks: only an `offline` hook is exposed here; lifecycle, probing, and bus semantics are elsewhere.
- Study notes: very small wrapper header; the bus implementation is explicitly elsewhere (`drivers/base/power/container.c`).

## `sources/bpf-next/include/linux/container_of.h`
Purpose: canonical member-to-container casting helpers with stronger type checking and const-preserving variant.

- Important symbols: `typeof_member`, `container_of()`, `container_of_const()`.
- Dependencies: `build_bug.h`, `stddef.h`, `__same_type`, `offsetof`.
- Integration role: one of the kernel’s core metaprogramming helpers, used throughout intrusive data structures.
- Risks: `container_of()` intentionally drops `const` and the comment warns against new use when `container_of_const()` is possible. Pointer/member type mismatch is caught with `static_assert`, but `void *` still bypasses checking.
- Study notes: this header isolates the modern checked definitions; older code often included similar macros from other headers.

## `sources/bpf-next/include/linux/context_tracking.h`
Purpose: public helpers for entering/exiting user, guest, exception, and idle-related context-tracking states.

- Important symbols: `user_enter/exit`, `user_enter_irqoff`/`user_exit_irqoff`, `exception_enter/exit`, `context_tracking_guest_enter/exit`, `ct_idle_enter/exit`, RCU watching helpers, `CT_WARN_ON`.
- Configuration: split across `CONFIG_CONTEXT_TRACKING_USER`, `CONFIG_CONTEXT_TRACKING_USER_FORCE`, and `CONFIG_CONTEXT_TRACKING_IDLE`, with no-op fallbacks when disabled.
- Dependencies: scheduler, vtime, context-tracking state definitions, instrumentation header, `asm/ptrace.h`.
- Integration role: architecture entry/exit code and idle/user transition code use these wrappers rather than manipulating raw state directly.
- Risks: many functions assume interrupts-disabled or specific context. Incorrect use can desynchronize context tracking from RCU watching state.
- Study notes: the public wrappers mostly guard calls with `context_tracking_enabled()`; the real machinery is in the lower-level `__ct_*` functions and the state header.

## `sources/bpf-next/include/linux/context_tracking_irq.h`
Purpose: IRQ/NMI entry/exit helpers for context tracking, with compile-time stubs when idle context tracking is off.

- Important symbols: `ct_irq_enter`, `ct_irq_exit`, `ct_irq_enter_irqson`, `ct_irq_exit_irqson`, `ct_nmi_enter`, `ct_nmi_exit`.
- Configuration: only real declarations under `CONFIG_CONTEXT_TRACKING_IDLE`.
- Dependencies: none beyond common compiler macros.
- Integration role: used from low-level interrupt/NMI entry code to keep context-tracking nesting coherent.
- Risks: build-time stubs erase behavior entirely in non-idle-tracking configs, so call sites must not depend on side effects.
- Study notes: intentionally narrow façade over implementation elsewhere.

## `sources/bpf-next/include/linux/context_tracking_state.h`
Purpose: defines the context-tracking state model, packed state-bit layout, per-CPU storage, and state-query helpers.

- Important symbols: `enum ctx_state`, `struct context_tracking`, bitfield layout macros (`CT_STATE_*`, `CT_RCU_WATCHING_*`, masks), per-CPU `context_tracking`, and helpers like `__ct_state()`, `ct_rcu_watching*()`, `ct_nesting*()`, `context_tracking_enabled*()`, `ct_state()`.
- Configuration: pieces are gated separately by `CONFIG_CONTEXT_TRACKING`, `CONFIG_CONTEXT_TRACKING_USER`, `CONFIG_CONTEXT_TRACKING_IDLE`, `CONFIG_RCU_DYNTICKS_TORTURE`.
- Dependencies: percpu, static keys, and the IRQ header.
- Integration role: backing storage and bit encoding consumed by the higher-level context-tracking APIs.
- Risks: the single atomic packs both context state and RCU-watching counter bits; this layout is compact but easy to misuse. Width macros depend on `bits_per()` and available atomic width.
- Study notes: the comment diagram explaining the packed atomic layout is the key to reading the helpers correctly.

## `sources/bpf-next/include/linux/cookie.h`
Purpose: scalable per-CPU generic cookie generator producing mostly forward-increasing unique `u64` values with recursion handling.

- Important symbols: `struct pcpu_gen_cookie`, `struct gen_cookie`, `COOKIE_LOCAL_BATCH`, `DEFINE_COOKIE(name)`, `gen_cookie_next()`.
- Dependencies: per-CPU data, `local_t`, atomics, SMP config.
- Integration role: consumers define a cookie generator instance and use `gen_cookie_next()` to obtain IDs with reduced global contention.
- Risks: recursion takes a reverse sequence via `reverse_last`, so monotonicity is not absolute under nested generation. SMP batching means local values are reserved in chunks.
- Study notes: the fast path is per-CPU cached; only batch rollover or recursion touches global atomics.

## `sources/bpf-next/include/linux/cordic.h`
Purpose: fixed-point CORDIC API for computing I/Q coordinates from an angle.

- Important symbols: scaling constants (`CORDIC_ANGLE_GEN`, `CORDIC_PRECISION_SHIFT`, `CORDIC_NUM_ITER`), fixed/floating conversion macros (`CORDIC_FIXED`, `CORDIC_FLOAT`), `struct cordic_iq`, `cordic_calc_iq()`.
- Dependencies: integer types only.
- Integration role: math utility interface for drivers/subsystems needing lightweight sine/cosine-style fixed-point results.
- Risks: API is fixed-point and range-limited to `[-180, 180]` degrees per comment; callers must understand scaling by `2^16`.
- Study notes: `cordic_calc_iq()` returns a struct by value; the comment’s stale `@coord` wording suggests interface/docs evolved.

## `sources/bpf-next/include/linux/coreboot.h`
Purpose: coreboot table data-structure definitions for framebuffer and CBMEM entries.

- Important symbols: `cb_u64` aligned type, tag constants (`CB_TAG_FRAMEBUFFER`, `LB_TAG_CBMEM_ENTRY`), entry structs (`coreboot_table_entry`, `lb_cbmem_ref`, `lb_cbmem_entry`, `lb_framebuffer`), framebuffer-orientation constants, and size-check macros `LB_FRAMEBUFFER_HAS_LFB()` / `LB_FRAMEBUFFER_HAS_ORIENTATION()`.
- Dependencies: compiler attributes, `offsetofend`, fixed-width types.
- Integration role: firmware-parsing code can interpret coreboot-provided tables without embedding raw offsets.
- Risks: structure layout and alignment are firmware ABI. The helper macros explicitly guard against older/smaller table entries lacking later fields.
- Study notes: `cb_u64` being `__aligned(4)` is ABI-significant for packed firmware data, especially on 32-bit layouts.

## `sources/bpf-next/include/linux/coredump.h`
Purpose: coredump subsystem interface for emitting core files and tracking VMA metadata.

- Important symbols: `struct core_vma_metadata`, `struct coredump_params`, `core_file_note_size_limit`, dump helpers (`dump_skip_to`, `dump_skip`, `dump_emit`, `dump_align`, `dump_user_range`), `vfs_coredump()`, ratelimited logging macros.
- Configuration: real API under `CONFIG_COREDUMP`; no-op logging and stub `vfs_coredump()` otherwise. `CONFIG_SYSCTL` additionally gates `validate_coredump_safety()`.
- Dependencies: MM, FS, signal info, task metadata, printk.
- Integration role: ELF/binfmt or architecture-specific coredump code uses these helpers to serialize data to the core file.
- Risks: `coredump_params` mixes file position, skip accounting, CPU, signal, and VMA metadata; correctness depends on coordinated updates. Logging macros read `current->comm` and TGID inline.
- Study notes: this header shows coredump emission is an append/skip protocol, not direct buffered formatting.

## `sources/bpf-next/include/linux/coresight-pmu.h`
Purpose: small header for CoreSight ETM PMU naming, legacy trace-ID mapping, and PERF AUX output hardware-ID bit layout.

- Important symbols: `CORESIGHT_ETM_PMU_NAME`, `CORESIGHT_LEGACY_CPU_TRACE_ID(cpu)`, and bit masks/version fields for `PERF_RECORD_AUX_OUTPUT_HW_ID`.
- Dependencies: bit helpers.
- Integration role: perf/CoreSight tooling code uses this shared encoding to map AUX records to trace IDs and sink IDs.
- Risks: hardware-ID layout is versioned; comments distinguish major/minor compatibility. Legacy trace-ID mapping must be preserved for backward compatibility.
- Study notes: this header is mostly contract documentation encoded as masks/macros.

## `sources/bpf-next/include/linux/coresight-stm.h`
Purpose: trivial wrapper exposing UAPI CoreSight STM definitions to kernel users.

- Important symbols: only includes `<uapi/linux/coresight-stm.h>`.
- Dependencies: UAPI STM header.
- Integration role: kernel code includes a Linux-path header instead of the raw UAPI path.
- Risks: none visible here.
- Study notes: purely a pass-through include.

## `sources/bpf-next/include/linux/coresight.h`
Purpose: main CoreSight framework header covering device taxonomy, topology description, registration, path enablement, access abstraction, and per-device operation tables.

- Important symbols: device type/subtype enums, `struct coresight_platform_data`, `struct csdev_access`, `struct coresight_desc`, `struct coresight_connection`, `struct coresight_device`, `struct coresight_path`, `enum cs_mode`, operation tables (`coresight_ops_*`), IO helpers (`csdev_access_*`, `coresight_*read/write*`), registration/mode/claim APIs.
- Dependencies: AMBA/platform/device/clk/IO/perf/sched infrastructure plus firmware nodes and sysfs attributes.
- Integration role: this is the central framework contract between CoreSight drivers and the generic CoreSight topology/control code.
- Risks: combines topology ownership, sysfs links, perf interaction, mode arbitration, and hardware claiming. Atomic mode transitions (`coresight_take_mode`, `coresight_set_mode`) are concurrency-critical. Access helpers abstract both MMIO and callback-based register access, so misuse can break non-MMIO devices.
- Study notes: `coresight_connection` ownership is asymmetrical: source owns the connection object; destination stores sparse references. The trace ID map and sysfs/perf dual-mode support are important framework themes.

## `sources/bpf-next/include/linux/count_zeros.h`
Purpose: generic leading/trailing zero count helpers over `unsigned long`.

- Important symbols: `count_leading_zeros()` using `fls`/`fls64`, and `count_trailing_zeros()` using `__ffs`.
- Dependencies: arch bitops.
- Integration role: uniform helpers for callers that want semantic names and defined zero-input behavior.
- Risks: relies on `sizeof(unsigned long)` dispatch for CLZ and on `__ffs` being valid only for nonzero input, hence explicit zero guard in CTZ.
- Study notes: the zero case is part of the documented contract: both return `BITS_PER_LONG` when input is zero.

## `sources/bpf-next/include/linux/counter.h`
Purpose: full kernel counter subsystem API for describing counter devices, signals, counts, synapses, extensible components, events, and character-device/event delivery.

- Important symbols: `struct counter_device`, `counter_ops`, topology structs (`counter_signal`, `counter_synapse`, `counter_count`), component abstraction `struct counter_comp` and `enum counter_comp_type`, event structures, lifecycle APIs (`counter_alloc`, `counter_add`, `counter_unregister`, devm variants), event push helper, and a large family of component-definition macros (`COUNTER_COMP_*`, `DEFINE_COUNTER_*`).
- Dependencies: device model, cdev, kfifo, locking/waitqueue primitives, and UAPI counter definitions.
- Integration role: hardware counter drivers instantiate these structs/macros to declare sysfs-visible capabilities and runtime event streams through a common subsystem.
- Risks: `struct counter_comp` uses unions of many callback signatures keyed by `type`; mismatching type and callback family is easy. Event-list and FIFO handling involves several locks with different scopes.
- Study notes: the macro layer is substantial and intended to reduce boilerplate. The model distinguishes device-level, count-level, signal-level, and array-valued components, which is the key conceptual structure.
