## `sources/bpf-next/include/acpi/actbl2.h`
- Purpose: packed ABI definitions for a large set of secondary ACPI tables not directly consumed by core ACPICA, but needed by Linux drivers, firmware parsers, and AML disassembly. `#pragma pack(1)` and widespread flexible-array tails make this a binary layout contract, not ordinary C data modeling.
- Important symbols: table signatures (`ACPI_SIG_*`), top-level table structs (`acpi_table_aest`, `acpi_table_iort`, `acpi_table_madt`, `acpi_table_nfit`, etc.), and many per-table enums/bit masks that encode spec-defined node/subtable types and flags. It also includes helper macros like NFIT device-handle construction/extraction.
- Dependencies/integration: relies on common ACPICA types such as `struct acpi_table_header`, `struct acpi_subtable_header`, `struct acpi_generic_address`, fixed-width integers, and `ACPI_FLEX_ARRAY`; these layouts are consumed wherever kernel code walks firmware tables in memory.
- Risks/study notes: versioned/variable-length layouts dominate here, so code must branch on revision/type before casting; many fields are offsets into the containing blob rather than pointers; reserved bits/ranges are common and easy to mishandle. Study this as a catalog of wire formats grouped by spec domain: AEST/AGDI/APMT for Arm, IORT/IOVT/IVRS for IOMMU topology, MADT for interrupt topology, NFIT/NHLT/PCCT for subsystem-specific firmware data.

## `sources/bpf-next/include/acpi/actbl3.h`
- Purpose: additional packed ACPI table definitions for platform configuration areas like SRAT/SLIT/TPM2/SPCR/VIOT/watchdog tables, again aimed at drivers and tooling rather than ACPICA core execution.
- Important symbols: table signatures (`ACPI_SIG_*`), top-level structs such as `acpi_table_spcr`, `acpi_table_srat`, `acpi_table_tpm2`, `acpi_table_viot`, `acpi_table_wdat`, plus enums/flags for SRAT affinity records, TPM2 start methods, VIOT node types, and watchdog actions/instructions.
- Dependencies/integration: same ACPICA base types as `actbl2.h`; these structs are the ABI bridge between raw firmware tables and kernel subsystems such as NUMA, console redirection, TPM, virtualization/IOMMU, and watchdog.
- Risks/study notes: many tables have revision-specific trailers or alternate interpretations under the same signature (`TCPA`, `TPM2`), so consumers must validate table revision and length before walking subtables. SRAT and VIOT are especially offset/count driven, which makes bounds checking the central correctness concern.

## `sources/bpf-next/include/acpi/actypes.h`
- Purpose: core ACPICA type system and portability layer, defining integer types, ACPI-wide typedefs, object model structs, pointer helpers, allocation macros, event/address-space constants, and numerous cross-subsystem enums.
- Important symbols: machine-width-dependent typedefs (`acpi_size`, `acpi_physical_address`, `acpi_native_int`), allocation wrappers (`ACPI_ALLOCATE`, `ACPI_FREE`), pointer arithmetic macros (`ACPI_ADD_PTR`, `ACPI_OFFSET`), object model (`union acpi_object`, `struct acpi_buffer`, `struct acpi_device_info`), and namespace/event/type constants (`ACPI_TYPE_*`, `ACPI_NOTIFY_*`, `ACPI_ADR_SPACE_*`).
- Dependencies/integration: assumes `ACPI_MACHINE_WIDTH` and compiler-dependent 64-bit types come from environment headers; many macros are overridden by OS/compiler headers. This file is effectively the shared contract all ACPICA headers and consumers depend on.
- Risks/study notes: a lot of behavior is compile-time-configurable, so the same source can mean different concrete types/macros on kernel vs userspace builds. The pointer-cast and packed-name helpers are performance-oriented and depend on alignment/host definitions; reviewers should verify which overrides are active from `platform/acenv*.h`.

## `sources/bpf-next/include/acpi/acuuid.h`
- Purpose: standalone list of ACPI-related UUID/GUID string literals used by device properties, NFIT, TPM, processor properties, and miscellaneous firmware interfaces.
- Important symbols: named string constants like `UUID_GPIO_CONTROLLER`, `UUID_NFIT_DIMM`, `UUID_CACHE_PROPERTIES`, `UUID_DEVICE_PROPERTIES`.
- Dependencies/integration: intentionally standalone, with no ACPICA type dependencies; consumers compare these string UUIDs against firmware-provided identifiers in ACPI methods/tables.
- Risks/study notes: this is data-only, but correctness is entirely identifier fidelity, so accidental edits are ABI-breaking. Useful as a lookup index when reading AML or table consumers that key off UUID strings.

## `sources/bpf-next/include/acpi/apei.h`
- Purpose: public kernel-facing APEI/ERST interface for ACPI Platform Error Interface support, especially error record persistence and HEST/GHES initialization hooks.
- Important symbols: ERST ioctl numbers (`APEI_ERST_CLEAR_RECORD`, `APEI_ERST_GET_RECORD_COUNT`), `enum hest_status`, init hooks (`acpi_ghes_init`, `acpi_hest_init`), ERST record APIs (`erst_write`, `erst_read`, `erst_clear`), and arch callbacks for machine-check/memory-error reporting.
- Dependencies/integration: includes `<linux/acpi.h>`, `<linux/cper.h>`, and ioctl definitions; functionality is heavily gated by `CONFIG_ACPI_APEI` and `CONFIG_ACPI_APEI_GHES`, with inline stubs when disabled.
- Risks/study notes: callers must handle config-disabled stubs and `ssize_t`/iterator-style ERST APIs correctly. This header is the handoff between generic ACPI plumbing and architecture-specific RAS reporting.

## `sources/bpf-next/include/acpi/battery.h`
- Purpose: small ACPI battery extension interface exposing battery class name, notify codes, and a hook registration mechanism for consumers that want to attach behavior to ACPI batteries.
- Important symbols: `ACPI_BATTERY_NOTIFY_*`, `struct acpi_battery_hook` with add/remove callbacks, and registration helpers including `devm_battery_hook_register`.
- Dependencies/integration: depends on Linux device/power-supply core types and a linked-list hook model; integration point is the ACPI battery driver invoking registered hooks as batteries appear/disappear.
- Risks/study notes: hook lifetime and ordering matter because callbacks receive `struct power_supply *` objects that must remain valid. The `devm_` variant indicates intended use in managed driver lifecycles.

## `sources/bpf-next/include/acpi/button.h`
- Purpose: minimal header for ACPI button device IDs and lid-state query availability.
- Important symbols: HID strings for power/lid/sleep buttons and `acpi_lid_open()`.
- Dependencies/integration: functionality is conditional on `CONFIG_ACPI_BUTTON`; when absent, `acpi_lid_open()` is stubbed to return open.
- Risks/study notes: the fallback semantics are intentionally permissive, so callers must treat the stub as “feature unavailable, assume open” rather than a real hardware read.

## `sources/bpf-next/include/acpi/cppc_acpi.h`
- Purpose: kernel interface for ACPI CPPC (Collaborative Processor Performance Control), exposing CPC register layouts, per-CPU descriptors, performance capability/control structs, and helper APIs used by cpufreq and scheduler-adjacent code.
- Important symbols: CPC versions/counts (`CPPC_V2_REV`, `CPPC_V3_NUM_ENT`), `struct cpc_reg`, `struct cpc_desc`, `enum cppc_regs`, `struct cppc_perf_caps/ctrls/fb_ctrs/cpudata`, and many `cppc_*` / `cpc_*` accessors.
- Dependencies/integration: pulls in ACPI, cpufreq, PCC, and processor headers; PCC completion/error masks show integration with mailbox-backed PCC transports as well as FFH/system-memory register access.
- Risks/study notes: almost every API is config-gated by `CONFIG_ACPI_CPPC_LIB`, with negative-error stubs otherwise. The per-register index ordering is ABI-like within the implementation, so any table parser must populate `cpc_regs[]` exactly as the enum expects; also note bitfield packing/limits around auto activity window encoding.

## `sources/bpf-next/include/acpi/ghes.h`
- Purpose: GHES (Generic Hardware Error Source) runtime structures and helpers for parsing HEST error status data and managing notifier-based reporting.
- Important symbols: `struct ghes`, estatus cache/node structs, severity enum (`GHES_SEV_*`), vendor-record notifier registration APIs, estatus-pool helpers, and inline record walkers like `acpi_hest_get_payload()` plus `apei_estatus_for_each_section`.
- Dependencies/integration: builds on `apei.h`, `hed.h`, HEST table structs from ACPI headers, and kernel list/RCU/timer/device primitives. Features are gated by `CONFIG_ACPI_APEI_GHES` and `CONFIG_ACPI_APEI_SEA`.
- Risks/study notes: payload parsing is revision-sensitive (`revision >> 8`), and the walker macro assumes correct `data_length` bounds from firmware. This header is central to how raw firmware error records become iterable section streams for RAS consumers.

## `sources/bpf-next/include/acpi/hed.h`
- Purpose: notifier interface for ACPI Hardware Error Device events.
- Important symbols: `register_acpi_hed_notifier()` and `unregister_acpi_hed_notifier()`.
- Dependencies/integration: depends only on Linux notifier infrastructure; likely used by GHES/APEI-adjacent code to subscribe to HED-triggered signaling.
- Risks/study notes: this is a narrow API surface; the main concern is notifier lifetime and call context, which are not documented here and must be learned from implementations.

## `sources/bpf-next/include/acpi/nfit.h`
- Purpose: tiny front-door for ACPI NFIT helpers exposed to other kernel code.
- Important symbols: `nfit_get_smbios_id(u32 device_handle, u16 *flags)`.
- Dependencies/integration: gated by `CONFIG_ACPI_NFIT`; otherwise returns `-EOPNOTSUPP`. This likely bridges NFIT device handles to SMBIOS identity data.
- Risks/study notes: callers must treat support as optional and handle the config-off stub. The `device_handle` format itself is defined in `actbl2.h`.

## `sources/bpf-next/include/acpi/nhlt.h`
- Purpose: helper layer around NHLT’s variable-length binary layout, providing inline pointer arithmetic, iteration macros, and table search APIs for audio drivers.
- Important symbols: endpoint/format access helpers (`acpi_nhlt_endpoint_fmtscfg`), iterator macros (`for_each_nhlt_endpoint`, `for_each_nhlt_fmtcfg`), and search/match APIs such as `acpi_nhlt_find_endpoint()` and `acpi_nhlt_find_fmtcfg()`.
- Dependencies/integration: depends on Linux ACPI headers plus NHLT struct definitions from ACPICA; config-gated by `CONFIG_ACPI_NHLT`, with search APIs stubbed out when disabled.
- Risks/study notes: this code trusts firmware-provided lengths and counts, so malformed tables can break pointer walks if callers skip validation. The macros explicitly account for optional Windows-only OED config blocks, which is the key layout detail to remember.

## `sources/bpf-next/include/acpi/pcc.h`
- Purpose: ACPI PCC mailbox abstraction shared by consumers like CPPC, exposing channel metadata and subspace request/free APIs.
- Important symbols: `struct pcc_mbox_chan`, PCC shared-memory signature/status/command flags, `MAX_PCC_SUBSPACES`, and `pcc_mbox_request_channel()/pcc_mbox_free_channel()`.
- Dependencies/integration: depends on Linux mailbox framework and is enabled by `CONFIG_PCC`; users get either a real channel descriptor or an `ERR_PTR(-ENODEV)` stub.
- Risks/study notes: shared-memory fields mirror PCCT/PCC firmware layouts, so mailbox users must synchronize command/status bits correctly. The split between transport (`mbox_chan`) and ACPI shared-memory metadata is the main design idea.

## `sources/bpf-next/include/acpi/platform/acenv.h`
- Purpose: top-level ACPICA environment-selection header that maps build mode, compiler, OS, and library assumptions into a consistent configuration surface.
- Important symbols: application/debug/library mode defines, inclusion dispatch to compiler/OS headers (`acgcc.h`, `aclinux.h`, etc.), default fallbacks for mutex type, calling conventions, global lock helpers, C library usage, and `ACPI_FILE` abstraction.
- Dependencies/integration: this is the root of ACPICA platform configuration; it decides which lower-level headers define types like `ACPI_MACHINE_WIDTH`, allocation behavior, and prototype overrides.
- Risks/study notes: behavior changes substantially based on preprocessor environment, so debugging ACPICA build issues usually starts here. The `#error Unknown target environment` branch means portability depends on maintaining these include matrices.

## `sources/bpf-next/include/acpi/platform/acenvex.h`
- Purpose: secondary environment hook for “extra” platform/compiler definitions loaded after the main ACPICA headers.
- Important symbols: conditional includes for `aclinuxex.h`, EFI extras, DragonFly extras, and compiler extras like `acgccex.h`.
- Dependencies/integration: complements `acenv.h`; intended for overrides/additions that require ACPICA core headers to already be visible.
- Risks/study notes: ordering matters here by design. If a build issue depends on macros needing prior ACPICA type visibility, this is likely the override point.

## `sources/bpf-next/include/acpi/platform/acgcc.h`
- Purpose: GCC-specific ACPICA compiler adaptation layer.
- Important symbols: `ACPI_INLINE`, `ACPI_GET_FUNCTION_NAME`, `ACPI_PRINTF_LIKE`, `ACPI_UNUSED_VAR`, `COMPILER_VA_MACRO`, optional `ACPI_FALLTHROUGH`, GCC-specific `ACPI_FLEX_ARRAY`, and `ACPI_NONSTRING`.
- Dependencies/integration: selected by `acenv.h` for `__GNUC__`; in kernel builds it uses `<linux/stdarg.h>`, otherwise standard `<stdarg.h>`.
- Risks/study notes: several ACPICA diagnostics/safety annotations depend on these macros existing, so changing them affects warning coverage and structure layout tricks. The flexible-array union workaround is especially relevant for headers like `actbl2.h`.

## `sources/bpf-next/include/acpi/platform/acgccex.h`
- Purpose: extra GCC workaround header.
- Important symbols: undefines `strchr` if some GCC/libc environment exposed it as a problematic macro.
- Dependencies/integration: pulled in via `acenvex.h`.
- Risks/study notes: extremely targeted compatibility hack; useful only when reading why ACPICA sanitizes some libc/compiler interactions.

## `sources/bpf-next/include/acpi/platform/aclinux.h`
- Purpose: Linux-specific ACPICA environment header for both kernel and userspace builds.
- Important symbols: kernel include guard enforcement against direct `<acpi/acpi.h>` use, Linux config feature mappings (`CONFIG_PCI`, `CONFIG_ACPI_REDUCED_HARDWARE_ONLY`, debugger flags), type overrides (`acpi_spinlock`, `acpi_uintptr_t`), Linux-specific exports, and large sets of alternate OSL prototype declarations.
- Dependencies/integration: central bridge between generic ACPICA and Linux kernel/userspace conventions. It selects machine width, allocation semantics, logging prefixes, and many prototype replacements.
- Risks/study notes: `__KERNEL__` vs userspace paths diverge heavily. In kernel builds it also provides stub-generation macros when `CONFIG_ACPI` is off, which is important for linkability across optional ACPI subsystems.

## `sources/bpf-next/include/acpi/platform/aclinuxex.h`
- Purpose: Linux “extra” ACPICA environment header with kernel-only implementation details and macro/function overrides.
- Important symbols: software 64/32 divide helpers when native divide is absent, declarations for `acpi_os_initialize()/terminate()`, allocation macros choosing `GFP_ATOMIC` when interrupts are disabled, lock creation/deletion helpers, and trivial debugger/readability stubs.
- Dependencies/integration: extends `aclinux.h` and relies on kernel memory allocation, spinlock, and current-task facilities.
- Risks/study notes: allocation macros being macros rather than functions is intentional for accounting tags. The `irqs_disabled()` path is a subtle resume/boot correctness detail worth remembering.

## `sources/bpf-next/include/acpi/platform/aczephyr.h`
- Purpose: Zephyr OS ACPICA environment definition.
- Important symbols: fixed `ACPI_MACHINE_WIDTH 64`, aggressive disabling of ACPICA error/debug facilities, native RSDP pointer enablement, Zephyr includes, and `acpi_enable_dbg_print(bool)`.
- Dependencies/integration: selected when `__ZEPHYR__` is defined; provides a much lighter environment than Linux.
- Risks/study notes: this sets single-threaded and no-error-message defaults, so ACPICA behavior under Zephyr is intentionally stripped down. It is a good contrast case for how far `actypes.h`/`acenv.h` are parameterized.

## `sources/bpf-next/include/acpi/proc_cap_intel.h`
- Purpose: Intel-specific processor capability bit definitions for firmware/OSPM power-management negotiation.
- Important symbols: individual capability bits such as `ACPI_PROC_CAP_P_FFH`, `ACPI_PROC_CAP_COLLAB_PROC_PERF`, plus composite masks like `ACPI_PROC_CAP_EST_CAPABILITY_SMP`.
- Dependencies/integration: data-only header likely consumed by processor `_PDC` or vendor capability advertisement code.
- Risks/study notes: these are protocol bits, so correctness is semantic rather than structural. Composite masks reveal expected capability bundles for certain coordination modes.

## `sources/bpf-next/include/acpi/processor.h`
- Purpose: main Linux ACPI processor interface, modeling C/P/T-state data, processor objects, QoS/thermal integration, and the exported hooks across processor-related ACPI modules.
- Important symbols: core structs (`acpi_processor`, `acpi_processor_power`, `acpi_processor_performance`, `acpi_processor_throttling`, `acpi_psd_package`, `acpi_pct_register`), capability constants, per-CPU `processors`, and many subsystem entry points for performance, idle, throttling, thermal, CPPC, and CPU ID mapping.
- Dependencies/integration: ties ACPI to cpufreq, thermal, PM QoS, workqueues, SMP, and architecture ACPI hooks. Large portions are config-gated (`CONFIG_CPU_FREQ`, `CONFIG_ACPI_PROCESSOR_IDLE`, `CONFIG_ACPI_CPPC_LIB`, etc.) with inline fallbacks.
- Risks/study notes: this header mixes firmware data structures with runtime Linux state, so it is both ABI-facing and policy-facing. The packed register structs mirror ACPI objects directly, while the stubbed helpers illustrate how the processor subsystem degrades when optional kernel features are off.

## `sources/bpf-next/include/acpi/reboot.h`
- Purpose: optional ACPI reboot entry point.
- Important symbols: `acpi_reboot()`.
- Dependencies/integration: enabled only under `CONFIG_ACPI`, otherwise a no-op stub.
- Risks/study notes: intentionally tiny; callers must not assume ACPI reboot exists or does anything on config-off builds.

## `sources/bpf-next/include/acpi/video.h`
- Purpose: Linux ACPI video/backlight interface covering brightness descriptors, notification codes, backlight-policy selection, EDID retrieval, and registration hooks.
- Important symbols: `struct acpi_video_device_brightness`, `enum acpi_backlight_type`, `ACPI_VIDEO_NOTIFY_*`, `acpi_video_get_backlight_type()`, `acpi_video_backlight_use_native()`, and table/EDID helpers.
- Dependencies/integration: config-gated by `CONFIG_ACPI_VIDEO`; integrates with GPU drivers and ACPI video-detect policy. The comments explicitly warn that `acpi_video_backlight_use_native()` has side effects and must only be called by GPU drivers.
- Risks/study notes: the side-effectful policy query is the biggest trap here. Stubs on config-off builds bias toward vendor/native assumptions, which affects how drivers choose backlight registration paths.

## `sources/bpf-next/include/asm-generic/Kbuild`
- Purpose: Kbuild manifest listing asm-generic headers that most architectures must provide or inherit.
- Important symbols: `mandatory-y += ...` entries for core low-level headers like `atomic.h`, `barrier.h`, `io.h`, `uaccess.h`, `video.h`, etc.
- Dependencies/integration: used by kernel header export/build logic, not C code. It defines the expected generic surface for non-UML architectures.
- Risks/study notes: changes here affect arch header completeness and can break architecture builds or userspace header exports. It is a build-contract file, not runtime logic.

## `sources/bpf-next/include/asm-generic/access_ok.h`
- Purpose: generic implementation of user-pointer range validation.
- Important symbols: `TASK_SIZE_MAX`, `__access_ok()`, and `access_ok()`.
- Dependencies/integration: depends on architecture `TASK_SIZE`, MMU config, and alternate user address space config. Intended to be overridden by architectures with special needs.
- Risks/study notes: the core overflow-safe check is `addr <= limit - size`; this only works because `size <= limit` is checked first. The function intentionally short-circuits to true on no-MMU or separate-address-space configurations.

## `sources/bpf-next/include/asm-generic/agp.h`
- Purpose: generic AGP fallback hooks.
- Important symbols: no-op `map_page_into_agp`/`unmap_page_from_agp` and `flush_agp_cache()` as `mb()`.
- Dependencies/integration: depends on `asm/io.h` for barriers; used where architectures lack special AGP handling.
- Risks/study notes: this is a stub compatibility layer. The only real semantic guarantee is a memory barrier on cache flush.

## `sources/bpf-next/include/asm-generic/archrandom.h`
- Purpose: generic fallback for architecture random/seed long retrieval.
- Important symbols: `arch_get_random_longs()` and `arch_get_random_seed_longs()`, both returning 0.
- Dependencies/integration: architecture code overrides these when hardware RNG support exists; generic code can probe the return count.
- Risks/study notes: zero means “no architectural randomness available,” not failure via errno. Callers must handle partial/absent fills.

## `sources/bpf-next/include/asm-generic/asm-offsets.h`
- Purpose: trivial forwarding include to generated assembler offset definitions.
- Important symbols: includes `<generated/asm-offsets.h>`.
- Dependencies/integration: build-generated output is required; this is part of the asm/C interface layer.
- Risks/study notes: if generated offsets are missing or stale, low-level assembly/C ABI glue breaks.

## `sources/bpf-next/include/asm-generic/asm-prototypes.h`
- Purpose: declares canonical prototypes for core memory routines, undoing possible macro definitions first.
- Important symbols: extern declarations for `__memset`, `__memcpy`, `__memmove`, and standard `memset`, `memcpy`, `memmove`.
- Dependencies/integration: includes `linux/bitops.h` for `__kernel_size_t`; used where assembly or low-level code needs explicit prototypes.
- Risks/study notes: the `#undef` pattern signals that some architectures/lib headers macro-wrap these names. This header exists to force a stable callable symbol signature.

## `sources/bpf-next/include/asm-generic/atomic.h`
- Purpose: generic C implementation of 32-bit atomic ops, built either from `arch_cmpxchg()` on SMP or from IRQ-disable critical sections on UP.
- Important symbols: macro-generated `generic_atomic_*` operations for add/sub/and/or/xor, fetch variants, and aliases to `arch_atomic_*`; `arch_atomic_read/set` use `READ_ONCE`/`WRITE_ONCE`.
- Dependencies/integration: depends on `asm/cmpxchg.h`, `asm/barrier.h`, and `linux/irqflags.h` in the UP path. It provides the architecture backend when no custom atomic implementation exists.
- Risks/study notes: correctness depends on `arch_cmpxchg()` semantics on SMP. The UP fallback is only atomic with respect to local IRQ concurrency, which is appropriate for true UP but not a substitute for SMP support.

## `sources/bpf-next/include/asm-generic/atomic64.h`
- Purpose: generic 64-bit atomic API surface for architectures without native 64-bit atomics.
- Important symbols: `atomic64_t`, `ATOMIC64_INIT`, extern `generic_atomic64_*` functions, and aliases to `arch_atomic64_*`.
- Dependencies/integration: only declarations are here; implementations live elsewhere, typically spinlock-based. This header standardizes the arch-facing API.
- Risks/study notes: because implementations are out-of-line, performance is likely much worse than native atomics. The aligned `counter` field shows ABI/layout sensitivity for 64-bit access even on 32-bit systems.

## `sources/bpf-next/include/asm-generic/audit_change_attr.h`
- Purpose: syscall-number fragment used to classify “change attribute” operations for audit.
- Important symbols: conditional `__NR_*` entries for chmod/chown/xattr/link-related syscalls.
- Dependencies/integration: intended for inclusion into larger syscall tables; depends on architecture syscall number macros being defined.
- Risks/study notes: this is preprocessor data, so correctness is inclusion context and syscall coverage, not runtime behavior.

## `sources/bpf-next/include/asm-generic/audit_dir_write.h`
- Purpose: syscall-number fragment for directory write/namespace mutation audit classification.
- Important symbols: conditional entries for rename/mkdir/rmdir/creat/link/unlink/symlink/mknod and their `*at` variants.
- Dependencies/integration: included from audit syscall tables such as `audit_write.h`.
- Risks/study notes: because it is shared as a fragment, duplicate or missing entries would silently skew audit categorization.

## `sources/bpf-next/include/asm-generic/audit_read.h`
- Purpose: syscall-number fragment for audit classification of metadata/read-like operations.
- Important symbols: readlink, quotactl, and xattr/listxattr syscall numbers, including `*at` variants where available.
- Dependencies/integration: inclusion-based data file.
- Risks/study notes: mixed semantics like `quotactl` appearing here reflect audit policy choices rather than strict POSIX read/write taxonomy.

## `sources/bpf-next/include/asm-generic/audit_signal.h`
- Purpose: syscall-number fragment for audit signal operations.
- Important symbols: `__NR_kill`, `__NR_tgkill`, `__NR_tkill`.
- Dependencies/integration: inclusion fragment only.
- Risks/study notes: lacks include guards/comment banner because it is meant to be embedded in a list context.

## `sources/bpf-next/include/asm-generic/audit_write.h`
- Purpose: top-level audit “write” syscall fragment, including directory-write cases plus additional mutating syscalls.
- Important symbols: includes `audit_dir_write.h`, then adds `acct`, `swapon`, `quotactl`, truncate/fallocate, and optionally `bind`.
- Dependencies/integration: same list-fragment pattern as other audit headers.
- Risks/study notes: `bind` is included with a comment acknowledging only limited filesystem effect, so audit categories are policy-driven rather than purely object-type-driven.

## `sources/bpf-next/include/asm-generic/barrier.h`
- Purpose: generic memory-barrier framework defining default full/read/write, DMA, SMP, acquire/release, conditional-load, persistent-memory, and virtualization ordering primitives.
- Important symbols: `mb/rmb/wmb`, `smp_*`, `virt_*`, `__smp_store_release`, `__smp_load_acquire`, `smp_cond_load_relaxed/acquire`, and `pmem_wmb`.
- Dependencies/integration: uses compiler barriers, KCSAN instrumentation hooks, and architecture-provided `__mb`/`__smp_mb` style overrides when available. It is foundational for almost all low-level concurrency code.
- Risks/study notes: semantics differ between SMP and !SMP builds, with many operations degenerating to compiler barriers on UP. The header carefully layers instrumentation around architecture hooks, so direct architecture overrides must preserve those ordering contracts.

## `sources/bpf-next/include/asm-generic/bitops.h`
- Purpose: aggregation header for generic bit-operations building blocks.
- Important symbols: includes scan helpers (`__ffs`, `ffz`, `fls`, `__fls`, `fls64`), scheduling/hweight/lock helpers, atomic and non-atomic bitops, endian helpers, and ext2 helpers.
- Dependencies/integration: only valid through `<linux/bitops.h>`; enforces that with a preprocessor error.
- Risks/study notes: it is a composition point, so the key study task is understanding which subheaders an architecture overrides versus inherits.

## `sources/bpf-next/include/asm-generic/bitops/__ffs.h`
- Purpose: portable implementation of “find first set bit” index in an unsigned long.
- Important symbols: `generic___ffs()` and default `#define __ffs(word) generic___ffs(word)`.
- Dependencies/integration: depends on `BITS_PER_LONG`; architectures can override via `__HAVE_ARCH___FFS`.
- Risks/study notes: undefined for zero input, so callers must precheck. The implementation is branchy but simple and width-aware.

## `sources/bpf-next/include/asm-generic/bitops/__fls.h`
- Purpose: portable implementation of “find last set bit” index in an unsigned long.
- Important symbols: `generic___fls()` and default `__fls` alias.
- Dependencies/integration: width-aware via `BITS_PER_LONG`; overrideable by architectures.
- Risks/study notes: also undefined for zero input. It works by left-shifting toward the MSB boundary rather than masking down from the LSB side.

## `sources/bpf-next/include/asm-generic/bitops/arch_hweight.h`
- Purpose: generic architecture hook implementations for population-count helpers using software fallbacks.
- Important symbols: `__arch_hweight{8,16,32,64}` mapped to `__sw_hweight*`.
- Dependencies/integration: used by higher-level `hweight*` macros when compile-time constant folding is not possible.
- Risks/study notes: trivial wrapper layer, but important because it defines the fallback contract architectures may replace with hardware popcount.

## `sources/bpf-next/include/asm-generic/bitops/atomic.h`
- Purpose: generic atomic bit operations implemented via atomic-long fetch/or/andnot/xor primitives.
- Important symbols: `arch_set_bit`, `arch_clear_bit`, `arch_change_bit`, and test-and-* variants, plus inclusion of instrumented wrappers.
- Dependencies/integration: depends on `linux/atomic.h`, barrier helpers, and bit-addressing macros like `BIT_WORD`/`BIT_MASK`. It supplies the architecture backend when no custom asm bitops exist.
- Risks/study notes: these operate on `unsigned long` storage treated as `atomic_long_t`, so alignment/type expectations matter. Ordering semantics come from the underlying raw atomic ops.

## `sources/bpf-next/include/asm-generic/bitops/builtin-__ffs.h`
- Purpose: compiler-builtin implementation of `__ffs`.
- Important symbols: `__ffs(unsigned long word)` using `__builtin_ctzl`.
- Dependencies/integration: alternative to the generic manual scan on compilers that support builtins.
- Risks/study notes: still undefined on zero. Useful mainly for performance/codegen comparison.

## `sources/bpf-next/include/asm-generic/bitops/builtin-__fls.h`
- Purpose: compiler-builtin implementation of `__fls`.
- Important symbols: `__fls(unsigned long word)` using `__builtin_clzl`.
- Dependencies/integration: alternative backend for most-significant-set-bit lookup.
- Risks/study notes: undefined on zero for the same reason as the manual version.

## `sources/bpf-next/include/asm-generic/bitops/builtin-ffs.h`
- Purpose: macro-based builtin `ffs`.
- Important symbols: `#define ffs(x) __builtin_ffs(x)`.
- Dependencies/integration: mirrors libc/compiler `ffs` semantics where return values are 1-based and zero means no bits set.
- Risks/study notes: unlike `__ffs`, this one is defined on zero by returning 0.

## `sources/bpf-next/include/asm-generic/bitops/builtin-fls.h`
- Purpose: builtin-backed `fls` implementation for 32-bit integers.
- Important symbols: inline `fls(unsigned int x)` using `__builtin_clz`.
- Dependencies/integration: returns 1-based bit position like standard `fls`.
- Risks/study notes: explicitly handles zero by returning 0 before calling the builtin.

## `sources/bpf-next/include/asm-generic/bitops/const_hweight.h`
- Purpose: compile-time and mixed-mode population-count helpers.
- Important symbols: `__const_hweight{8,16,32,64}`, runtime-selecting `hweight*`, constant-enforcing `HWEIGHT*`, and width-invariant `HWEIGHT`.
- Dependencies/integration: combines compiler constant detection with architecture/runtime hweight backends.
- Risks/study notes: macro-heavy and can be surprising in type promotion contexts; the `BUILD_BUG_ON_ZERO` pattern is used to force constant-only usage in `HWEIGHT*`.

## `sources/bpf-next/include/asm-generic/bitops/ext2-atomic-setbit.h`
- Purpose: ext2-specific atomic bit helper aliases built on little-endian test-and-set/clear bitops.
- Important symbols: `ext2_set_bit_atomic`, `ext2_clear_bit_atomic`.
- Dependencies/integration: intended for filesystems using ext2 bitmap semantics.
- Risks/study notes: ignores the `lock` parameter entirely because it assumes true atomic bitops are available.

## `sources/bpf-next/include/asm-generic/bitops/ext2-atomic.h`
- Purpose: spinlock-based ext2 atomic bitmap helpers for environments lacking sufficient atomic bitops.
- Important symbols: lock-taking `ext2_set_bit_atomic` and `ext2_clear_bit_atomic`.
- Dependencies/integration: relies on `spin_lock()` and little-endian non-atomic helpers.
- Risks/study notes: much heavier than atomic-instruction versions and only as correct as the caller’s lock discipline.

## `sources/bpf-next/include/asm-generic/bitops/ffs.h`
- Purpose: generic portable implementation of `ffs`.
- Important symbols: `generic_ffs(int x)` and default `#define ffs(x) generic_ffs(x)`.
- Dependencies/integration: overrideable by architectures or builtin headers.
- Risks/study notes: returns 1-based positions and 0 for zero, matching libc semantics rather than `__ffs`.

## `sources/bpf-next/include/asm-generic/bitops/ffz.h`
- Purpose: helper to find the first zero bit in a word.
- Important symbols: `#define ffz(x) __ffs(~(x))`.
- Dependencies/integration: depends entirely on the chosen `__ffs` backend.
- Risks/study notes: undefined if no zero exists, so callers must ensure the word is not all ones.
