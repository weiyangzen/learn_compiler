## `sources/bpf-next/arch/powerpc/kernel/rtas-proc.c`
- Purpose: exposes legacy `/proc/powerpc/rtas/*` controls for pSeries RTAS services: progress display, RTC read/write, scheduled power-on time, tone frequency/volume, sensor dump, and the user RTAS RMO buffer descriptor.
- Important symbols: `proc_rtas_init()` gates everything on `machine_is(pseries)` and an OF `rtas` node; `parse_number()` normalizes decimal user input; `ppc_rtas_*_show/write()` are the proc handlers; `ppc_rtas_find_all_sensors()` reads `rtas-sensors`; `ppc_rtas_process_sensor()` maps raw sensor tokens/states into text.
- Dependencies: heavy reliance on OF properties (`rtas-sensors`, `ibm,sensor-*`), `rtas_call()`, `rtas_function_token()`, `rtas_progress()`, `rtc_time64_to_tm()`, and `RTAS_USER_REGION_SIZE`/`rtas_rmo_buf`.
- Integration role: this is a user-visible diagnostic/control shim on top of the generic RTAS core in `rtas.c`; sensor decoding also depends on firmware-specific token conventions and location-code strings.
- Risks: global mutable state (`power_on_time`, `progress_led`, tone settings, cached `sensors`) is unsynchronized; several writes trust RTAS return semantics and only log on failure; sensor parsing assumes `len / 8` fits `MAX_SENSORS`; `/dev/mem` exposure via `rmo_buffer` pushes concurrency and safety to userspace.
- Study notes: compare with `rtas.c` for the actual call semantics and with device-tree documentation for `rtas-sensors`/`ibm,sensor-*`; the proc interface is old-style and mostly pass-through, not policy-heavy.

## `sources/bpf-next/arch/powerpc/kernel/rtas-rtc.c`
- Purpose: wraps RTAS time-of-day services for boot-time clock read, runtime RTC read, and RTC write.
- Important symbols: `rtas_get_boot_time()` spins during early boot with `udelay()`; `rtas_get_rtc_time()` retries with `msleep()` unless in interrupt context; `rtas_set_rtc_time()` writes `RTAS_FN_SET_TIME_OF_DAY`.
- Dependencies: `rtas_call()`, `rtas_busy_delay_time()`, `get_tb()`, `tb_ticks_per_usec`, `mktime64()`, `in_interrupt()`, and `rtc_time`.
- Integration role: provides the arch RTC bridge used by timekeeping/boot code instead of exposing raw RTAS call patterns everywhere.
- Risks: timeout is fixed at 5 seconds; `rtas_set_rtc_time()` logs errors but always returns `0` unless it hit interrupt-context retry refusal, so callers do not get strong failure signaling; interrupt-context read returns zeroed `rtc_tm`.
- Study notes: contrast with `rtas_busy_delay()` in `rtas.c` to see why this file uses custom retry loops; boot path intentionally busy-waits before schedulers and timekeeping are fully available.

## `sources/bpf-next/arch/powerpc/kernel/rtas.c`
- Purpose: central RTAS subsystem: function-token registry, firmware call serialization/entry, retry helpers, error-log fetching, userspace `sys_rtas`, power/sensor/indicator helpers, reboot/poweroff hooks, and early RTAS initialization.
- Important symbols: `struct rtas_function` and `rtas_function_table[]` encode known RTAS methods, syscall allowlisting, buffer-shape filters, and per-function sequence locks; `rtas_call()` is the synchronized main API; `rtas_call_unlocked()` is for explicit exceptions; `rtas_busy_delay[_time]()` formalize busy/extended-delay handling; `block_rtas_call()` constrains `sys_rtas`; `rtas_initialize()` discovers `/rtas` and allocates the userspace RMO buffer.
- Dependencies: OF tree, memblock, xarray, spinlocks/mutexes, security lockdown hooks, tracepoints, platform power management, RTAS entry assembly, and pSeries error logging.
- Integration role: everything else in this subset depends on it, either through token lookup, common call marshaling, retry semantics, the RMO user buffer, or platform termination hooks.
- Risks: concurrency is subtle: most RTAS calls serialize on `rtas_lock`, while some methods additionally require per-function mutexes to prevent interleaved sequences; `sys_rtas` remains high-risk and is defended via token allowlists plus RMO-range checks; error handling mixes RTAS status codes and Linux errno conventions; early-boot and real-mode cases intentionally bypass some safety features.
- ABI/tooling notes: token lookup is binary-search-based, so `rtas_function_table` ordering is correctness-critical; visible code includes two designated initializers that appear malformed (`[RTAS_FNIDX__IBM_RECEIVE_HVPIPE_MSG] {` and `[RTAS_FNIDX__IBM_SEND_HVPIPE_MSG] {` missing `=`), which is a direct compile-risk in the shown source.
- Study notes: read this together with `rtas_entry.S`, `rtasd.c`, and `rtas_flash.c`; those files are consumers of the locking, retry, and RMO conventions defined here.

## `sources/bpf-next/arch/powerpc/kernel/rtas_entry.S`
- Purpose: low-level real-mode entry/return path for invoking firmware RTAS from C.
- Important symbols: `_GLOBAL(enter_rtas)` on both PPC32 and PPC64; PPC64 also exposes `__enter_rtas` and `rtas_return_loc`; code saves volatile machine state, switches to RTAS-required real-mode context, jumps via SRR0/SRR1, then restores kernel state.
- Dependencies: `struct rtas` layout offsets, PACA/thread fields, exception macros, MMU/MSR semantics, and the C-side `enter_rtas(__pa(args))` contract from `rtas.c`.
- Integration role: this is the ABI boundary between kernel RTAS marshaling (`struct rtas_args`) and firmware execution.
- Risks: correctness depends on exact register-save sets, MSR construction, endian fixups, and physical addressing; PPC64 comments note RTAS may clobber upper register halves, making save/restore scope critical; tracing and lock assertions in `rtas.c` assume this path preserves the intended call invariants.
- Study notes: pair with `do_enter_rtas()` in `rtas.c`; PPC64 explicitly keeps `MSR_RI` semantics in mind for NMI/MCE survivability and stores transient state in PACA because RTAS clobbers stack/MSR.

## `sources/bpf-next/arch/powerpc/kernel/rtas_flash.c`
- Purpose: kernel module providing procfs-driven firmware flash upload, validation, management, and reboot-time application via RTAS flash methods.
- Important symbols: `flash_block_list` models the uploaded image in RTAS-sized 4K chunks; `rtas_flash_write()` accumulates chunk pages; `flash_list_valid()` sanity-checks the assembled image; `validate_flash()` and `manage_flash()` call `ibm,validate-flash-image` and `ibm,manage-flash-image`; `rtas_flash_firmware()` translates the list to firmware format and invokes `ibm,update-flash-64-and-reboot`.
- Dependencies: RTAS tokens/calls, `rtas_data_buf` and `rtas_data_buf_lock`, procfs, reboot hook `rtas_flash_term_hook`, and event-scan shutdown via `rtas_cancel_event_scan()`.
- Integration role: plugs into `rtas.c` termination flow so a staged image gets applied only during `SYS_RESTART`; also uses the shared RTAS data buffer for validation and the progress display.
- Risks: firmware flashing is inherently high-stakes; module mutates linked lists in place just before reboot and intentionally sets `rtas_firmware_flash_list = NULL` early because rollback is hard; proc writes are only loosely structured; data/address fields are rewritten to big-endian physical RTAS format, so type-size assumptions matter.
- Study notes: the proc manifest table (`rtas_flash_files[]`) is the main interface map; watch the distinction between local virtual assembly-time structures and the final RTAS wire format with 64-bit big-endian physical addresses.

## `sources/bpf-next/arch/powerpc/kernel/rtas_pci.c`
- Purpose: provides RTAS-backed PCI config-space access and PHB setup for PowerPC platforms that use firmware-mediated config transactions.
- Important symbols: `rtas_pci_dn_read_config()` / `_write_config()` perform the actual RTAS calls; `config_access_valid()` enforces standard vs extended config-space availability; `rtas_pci_ops` wires into generic PCI; `init_pci_config_tokens()` caches token lookups; `rtas_setup_phb()` assigns ops/buid and runs Python bridge workarounds.
- Dependencies: `struct pci_dn`, PHB `buid`, `rtas_call()`, EEH state checks, OF address parsing, and generic PCI bus ops.
- Integration role: this is the firmware-backed PCI transport beneath platform PHBs; other PCI layers see normal `pci_ops`.
- Risks: RTAS failures collapse to generic `PCIBIOS_DEVICE_NOT_FOUND`, which can hide firmware-specific causes; access beyond 256 bytes depends on `pci_ext_config_space`; Python workaround uses hardcoded MMIO offsets and model matching.
- Study notes: the `buid` split path distinguishes generic RTAS PCI config calls from IBM-specific ones; EEH-blocked config cycles are refused before RTAS is touched.

## `sources/bpf-next/arch/powerpc/kernel/rtasd.c`
- Purpose: RTAS event scanning/logging daemon infrastructure, bridging firmware event logs to kernel logs, NVRAM, and `/proc/powerpc/rtas/error_log`.
- Important symbols: `pSeries_log_error()` is the central ingest path; `do_event_scan()` repeatedly invokes `event-scan`; `rtas_event_scan()` is the delayed-work scheduler that rotates across CPUs and optionally enables surveillance after first pass; `rtas_log_read()` exposes a ring buffer to userspace.
- Dependencies: `rtas_call()`, `rtas_get_error_log_max()`, NVRAM helpers, workqueues, procfs, CPU topology, and RTAS error-log parsing macros from headers.
- Integration role: persistent RTAS platform event handling lives here; `rtas_flash.c` explicitly cancels this worker before flashing to avoid lockup issues.
- Risks: multiple global counters/buffers (`rtas_log_buf`, `error_log_cnt`, `logging_enabled`) rely on spinlock discipline; event-scan loop treats `error == 0` as “event returned” and anything else as stop/skip; PRRN events are specially ignored; buffer sizing depends on firmware-provided max log size.
- Study notes: there are two output modes, full hex dump vs summary, controlled by boot param `rtasmsgs=`; surveillance watchdog support is opt-in via `surveillance=` and depends on `rtas_set_indicator()`.

## `sources/bpf-next/arch/powerpc/kernel/secure_boot.c`
- Purpose: detects PowerPC secure-boot and trusted-boot enablement from firmware device-tree nodes/properties.
- Important symbols: `get_ppc_fw_sb_node()` matches `ibm,secureboot*`; `is_ppc_secureboot_enabled()` checks `os-secureboot-enforcing` then falls back to root `ibm,secure-boot`; `is_ppc_trustedboot_enabled()` similarly checks `trusted-enabled` or `ibm,trusted-boot`; `arch_get_secureboot()` is the arch hook.
- Dependencies: OF matching and property reads, `str_enabled_disabled()`, and generic secure-boot API hooks.
- Integration role: provides arch-specific policy state to generic kernel secure-boot consumers.
- Risks: emits `pr_info()` on each query, so repeated calls can spam logs; fallback semantics are firmware-contract-specific (`secureboot > 1`, `trustedboot > 0`) and not validated beyond property existence.
- Study notes: the function prefers the firmware security node over the root-node legacy properties, which suggests migration across firmware generations.

## `sources/bpf-next/arch/powerpc/kernel/security.c`
- Purpose: manages PowerPC CPU side-channel mitigation state, runtime toggles, sysfs/debugfs reporting, and text patching for speculation/L1D flush barriers.
- Important symbols: `setup_barrier_nospec()`, `setup_spectre_v2()`, `setup_stf_barrier()`, `setup_count_cache_flush()`, `setup_rfi_flush()`, `setup_entry_flush()`, `setup_uaccess_flush()` initialize mitigation families; `cpu_show_*()` export vulnerability strings; `toggle_branch_cache_flush()` and `update_branch_cache_flush()` patch branch flush sequences; many `early_param()` handlers disable specific mitigations.
- Dependencies: security feature bits (`SEC_FTR_*`), runtime instruction patching, per-CPU PACA data, debugfs, static keys, and platform capability detection.
- Integration role: this is the PowerPC architecture mitigation controller consulted during boot and by `/sys/devices/system/cpu/vulnerabilities/*` style reporting.
- Risks: behavior depends on layered inputs from firmware feature bits, CPU feature tables, and command-line overrides; runtime patching paths are delicate and architecture-specific; fallback L1D flush area allocation must be correct to avoid fatal early exceptions.
- Study notes: the code distinguishes “feature exists”, “mitigation enabled”, and “reporting string”; many mitigations are not per-task, so PRCTL reporting is intentionally limited.

## `sources/bpf-next/arch/powerpc/kernel/secvar-ops.c`
- Purpose: one-time registration point for the platform/backend implementation of secure variable operations.
- Important symbols: global `secvar_ops __ro_after_init`; `set_secvar_ops()` installs it and refuses replacement with `-EBUSY`.
- Dependencies: `struct secvar_operations` from `asm/secvar.h`, `WARN_ON_ONCE()`.
- Integration role: tiny glue layer between backend secure-variable providers and the sysfs frontend in `secvar-sysfs.c`.
- Risks: no removal/unregister path; initialization ordering matters because consumers assume a stable pointer after setup.
- Study notes: `__ro_after_init` shows the design intent: mutable only during boot, then frozen.

## `sources/bpf-next/arch/powerpc/kernel/secvar-sysfs.c`
- Purpose: exports secure variables under `/sys/firmware/secvar` with format metadata, per-variable size/data views, and update write paths.
- Important symbols: top-level `format_show()` and per-variable `size_show()`, `data_read()`, `update_write()`; `add_var()` instantiates one kobject per variable; `secvar_sysfs_load()` enumerates dynamically via `get_next()`, otherwise `secvar_sysfs_load_static()` uses `var_names`; `secvar_sysfs_init()` builds the hierarchy.
- Dependencies: `secvar_ops` backend methods (`format`, `get`, `set`, `max_size`, optional `get_next`/`var_names`), kobjects/ksets/sysfs, and `plpks_config_create_softlink()`.
- Integration role: user-facing secure-boot variable management frontend; decouples backend storage format from sysfs exposure.
- Risks: sysfs write buffers are capped by `PAGE_SIZE`, and the code only warns if backend `max_size` exceeds that; data reads allocate the whole variable size per request; initialization fails hard if backend ops are missing or inconsistent.
- Study notes: the sysfs shape is fixed by attribute groups: each variable kobject gets `size`, binary `data`, and binary `update`; `/sys/firmware/secvar/config` softlink is already flagged deprecated in logs.

## `sources/bpf-next/arch/powerpc/kernel/setup-common.c`
- Purpose: shared 32/64-bit architecture setup: machine probing, CPU map construction, reboot/poweroff/halt flows, panic notifiers, cache-coherency sanity checks, `/proc/cpuinfo` emission, and major boot orchestration in `setup_arch()`.
- Important symbols: global `ppc_md` machine descriptor; `probe_machine()` selects platform callbacks from linker-collected descriptors; `setup_arch()` sequences DT unflattening, RTAS init, machine probe, CPU maps, MMU setup, interrupt stacks, paging, and mitigation setup; `smp_setup_cpu_maps()` populates possible/present CPU topology; `machine_restart()/power_off()/halt()` are generic control paths.
- Dependencies: device tree, RTAS init, memblock, panic notifier chain, many arch subsystems (`xmon`, MMU, SMP, iommu, KASAN, MCE, KLP, etc.).
- Integration role: this is the main high-level arch bootstrap for PowerPC after very-early setup hands off to generic kernel init.
- Risks: extremely order-sensitive; many later subsystems assume earlier steps have established `ppc_md`, CPU maps, `rtas.dev`, stack/PACA state, and MMU context; some paths differ substantially under `CONFIG_SMP`, `CONFIG_PPC64`, and platform firmware features.
- Study notes: this file is the best top-down map of PowerPC boot sequencing in this subset; use it as the navigation hub when studying `setup_32.c`, `setup_64.c`, RTAS, and mitigation initialization.

## `sources/bpf-next/arch/powerpc/kernel/setup.h`
- Purpose: shared internal setup header declaring boot/setup helpers used across `setup-common.c`, `setup_32.c`, and `setup_64.c`.
- Important symbols: declarations for `initialize_cache_info()`, `irqstack_early_init()`, `check_smt_enabled()`, `setup_tlb_core_data()`, `exc_lvl_early_init()`, `emergency_stack_init()`, `ppc64_bolted_size()`, `kvm_cma_reserve()`, and TAU helpers.
- Dependencies: mostly config-guarded stubs keyed by `CONFIG_PPC32`, `CONFIG_PPC64`, `CONFIG_SMP`, `CONFIG_BOOKE`, etc.
- Integration role: keeps shared setup code from depending directly on 32/64-bit-specific compilation units.
- Risks: correctness depends on config guards matching actual implementation availability; stubs intentionally erase behavior on unsupported configs.
- Study notes: use this as the minimal interface contract between common setup sequencing and arch-width-specific implementations.

## `sources/bpf-next/arch/powerpc/kernel/setup_32.c`
- Purpose: 32-bit early machine/boot setup, cache defaults, interrupt/emergency stack allocation, low-level patching, and platform init glue.
- Important symbols: `machine_init()` performs very-early relocation-safe setup, feature keys, early ioremap, device-tree parse, MMU init, and kdump trampoline setup; `ppc_setup_l2cr()` / `ppc_setup_l3cr()` parse boot args; `irqstack_early_init()`, `emergency_stack_init()`, and `exc_lvl_early_init()` allocate per-CPU stacks; `setup_power_save()` wires idle methods.
- Dependencies: feature fixups, early DT/MMU/ioremap code, memblock, platform `ppc_md`, and BookE/Book3S config splits.
- Integration role: supplies the 32-bit implementations called from `setup-common.c` through `setup.h`.
- Risks: early patching and MMU sequencing happen before normal kernel services are ready; stack allocation assumptions differ depending on `CONFIG_VMAP_STACK` and BookE exception levels; command-line L2/L3 cache controls directly program SPRs.
- Study notes: compared to `setup_64.c`, this file is much smaller because 32-bit lacks PACA-heavy boot flow and many 64-bit exception/MMU complexities.

## `sources/bpf-next/arch/powerpc/kernel/setup_64.c`
- Purpose: 64-bit early boot core: temporary/real PACA setup, CPU feature discovery, exception configuration, cache-info parsing, per-CPU area setup, stack allocation under bolted/RMO constraints, SMT enable policy, and secondary CPU release.
- Important symbols: `early_setup()` is the 64-bit entrypoint before normal `setup_arch()`; `configure_exceptions()` handles AIL/endian/SCV constraints; `cpu_ready_for_interrupts()` finalizes LPCR/HFSCR/PACA MSR state; `initialize_cache_info()` parses cache nodes; `ppc64_bolted_size()` defines no-fault linear-mapping limits; `setup_per_cpu_areas()` initializes percpu first chunks.
- Dependencies: PACA, hypervisor/OPAL/pseries hooks, DT CPU features, MMU mode, feature fixups, kdump, percpu allocator, and firmware feature detection.
- Integration role: this file provides most of the 64-bit architectural substrate that common setup later builds on.
- Risks: many operations occur before full virtual memory and generic infrastructure are available; emergency/machine-check stacks must satisfy real-mode and sub-4G constraints on some platforms; SCV support is dynamically suppressed in some KVM/pseries/hash combinations.
- Study notes: the most important conceptual split is between `early_setup()`/`early_setup_secondary()` and later `setup_arch()`; 64-bit boot is PACA- and firmware-mode-driven in ways not present on 32-bit.

## `sources/bpf-next/arch/powerpc/kernel/signal.c`
- Purpose: common PowerPC signal-delivery/resume logic plus FP/VSX state copy helpers and transactional-memory-aware signal stack handling.
- Important symbols: `copy_fpr_*`, `copy_vsx_*`, and TM variants marshal thread FP/VSX/checkpointed state; `get_sigframe()` computes aligned signal-frame placement; `check_syscall_restart()` implements restart rules for syscall traps and SCV; `do_signal()` performs actual delivery; `do_notify_resume()` handles pending user-mode work; `get_tm_stackpointer()` switches to checkpointed SP during active TM transactions.
- Dependencies: generic signal core, usercopy, PowerPC trap/syscall helpers, breakpoints, rseq, livepatch, uprobes, and TM support macros.
- Integration role: bridges generic Linux signal logic with PowerPC register conventions, restart semantics, and TM/VSX state layouts.
- Risks: restart behavior differs between classic syscall trap and SCV; TM handling is subtle because writing a signal frame onto speculative stack memory would corrupt rollback semantics; hardware breakpoints must be re-enabled around delivery.
- Study notes: the TM-specific stack-pointer logic is the most architecture-specific part; it explains why signal delivery on PowerPC must sometimes use checkpointed rather than current GPR1.

## `sources/bpf-next/arch/powerpc/kernel/signal.h`
- Purpose: shared declarations and usercopy helper macros for PowerPC signal implementation across 32/64-bit code paths.
- Important symbols: `get_sigframe()`, `handle_signal32()`, `handle_rt_signal32()`, `handle_rt_signal64()`, `signal_fault()`; `__get_user_sigset()` and `unsafe_get_user_sigset()`; a large set of `unsafe_copy_*` macros for FPR/VSX/TM state; fallback inline stubs when features are disabled.
- Dependencies: config gates for VSX, FPU, TM, PPC64; task/thread register layout; unsafe usercopy macro conventions.
- Integration role: provides the low-level per-feature register marshalling primitives used by signal frame construction/restoration code.
- Risks: macro-heavy code is easy to misuse; correctness depends on config combinations and exact register-array layout; one visible macro uses `failed` as the label in `unsafe_copy_ckfpr_from_user()` instead of the macro parameter name, which is a compile/expansion risk if not matched by callers.
- Study notes: this header encodes the feature matrix for signal-state copying more than policy; read it alongside `signal.c` and the 32/64-bit signal-frame builders not shown here.
