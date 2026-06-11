## `sources/bpf-next/include/linux/prefetch.h`
Purpose: generic cache-prefetch API that wraps arch-specific prefetch support behind stable helpers. Key symbols are `prefetch()`, `prefetchw()`, `PREFETCH_STRIDE`, `prefetch_range()`, and `prefetch_page_address()`, with fallbacks to `__builtin_prefetch` or no-op behavior gated by `ARCH_HAS_PREFETCH*` and page-virtual macros. Integration is low-level and arch-facing via `<asm/processor.h>`/`<asm/cache.h>`; main risk is that `prefetch_range()` only compiles into work when `ARCH_HAS_PREFETCH` is set, so callers must treat it strictly as a hint with no semantic effect.

## `sources/bpf-next/include/linux/prime_numbers.h`
Purpose: declares prime helpers and iteration macros for kernel code that needs prime-sized tables or sequences. Important pieces are `is_prime_number()`, `next_prime_number()`, `for_each_prime_number()`, and `for_each_prime_number_from()`, where the macros advance by repeatedly calling `next_prime_number(prime)`. Dependencies are minimal (`<linux/types.h>`); the visible risk is termination correctness, explicitly requiring `max < ULONG_MAX` and `from < max`.

## `sources/bpf-next/include/linux/printk.h`
Purpose: central public interface for kernel logging, console loglevel control, rate limiting, deferred printing, one-shot logging, debug logging, hex dumps, and optional printk indexing metadata. Important symbols include `_printk`, `printk`, `pr_*` macros, `printk_once`, `printk_ratelimited`, `printk_cpu_sync_get_irqsave`, `struct va_format`, `struct pi_entry`, plus many `CONFIG_PRINTK`, `CONFIG_DYNAMIC_DEBUG`, `CONFIG_PRINTK_INDEX`, and `CONFIG_SMP` stubs/fallbacks. Integration role is cross-cutting across nearly all subsystems; major risks are context sensitivity (deferred printing, CPU sync lock caveats, interrupt rules), behavior changes under config stubs, and hidden compile-time behavior in `pr_fmt()` / printk-index metadata emission.

## `sources/bpf-next/include/linux/prmt.h`
Purpose: tiny ACPI PRMT interface wrapper. It exposes `init_prmt()`, `acpi_prm_handler_available()`, and `acpi_call_prm_handler()` when `CONFIG_ACPI_PRMT` is enabled, otherwise stubs return `false` or `-EOPNOTSUPP`. Integration depends on `guid_t` from `<linux/uuid.h>`; study note is that consumers must handle unsupported configurations explicitly.

## `sources/bpf-next/include/linux/proc_fs.h`
Purpose: public procfs creation/removal API plus proc inode operation types and proc mount/superblock metadata. Important symbols are `struct proc_ops`, `struct proc_fs_info`, `proc_create*`, `proc_mkdir*`, `proc_remove`, `pde_data()`, networking-oriented proc creation helpers, and `proc_net_mkdir()`, with large `CONFIG_PROC_FS` stub coverage. Integration spans VFS, seq_file, net, pid namespaces, BPF iterators, and arch hooks; risks are lifetime/removal mismatches, mandatory `proc_lseek` expectations unless using nonseekable helpers, and stub paths where helper calls silently become `NULL`/no-op.

## `sources/bpf-next/include/linux/proc_ns.h`
Purpose: procfs namespace entry abstraction. Core pieces are `struct proc_ns_operations` (get/put/install/owner/get_parent hooks), exported namespace ops instances, namespace inode-number constants, `proc_alloc_inum()`/`proc_free_inum()`, and `get_proc_ns(inode)`. Integration is between procfs and namespace implementations; risk centers on CONFIG-dependent dummy inode allocation and the fact that `inode->i_private` is the namespace carrier ABI here.

## `sources/bpf-next/include/linux/processor.h`
Purpose: generic busy-wait/spin-loop wrapper API layered over arch `cpu_relax()`. Symbols are `spin_begin`, `spin_cpu_relax`, `spin_end`, and `spin_until_cond(cond)` with default no-op wrappers unless arch overrides them. Integration is performance-sensitive low-level polling code; risk is misuse in long/locking loop bodies, which comments explicitly call out as semantically allowed but performance-hostile.

## `sources/bpf-next/include/linux/profile.h`
Purpose: interface for old-style kernel profiling hooks and `/proc/profile` support. Key items are profiling type flags, `prof_on`, `profile_init/setup/tick/hits`, `profile_hit()`, and `create_proc_profile()`, all heavily gated by `CONFIG_PROFILING` and `CONFIG_PROC_FS`. Integration touches timer/profiler paths and procfs; visible risk is that most APIs compile to cheap stubs, so callers must not depend on side effects when profiling is disabled.

## `sources/bpf-next/include/linux/projid.h`
Purpose: type-safe kernel/project-ID conversion layer, analogous to kuid/kgid patterns. Important symbols are `projid_t`, `kprojid_t`, `KPROJIDT_INIT`, `INVALID_PROJID`, `OVERFLOW_PROJID`, comparison/validity helpers, and namespace conversion functions `make_kprojid()` / `from_kprojid*()` with `CONFIG_USER_NS`-specific behavior. Integration is user-namespace aware identity handling; risk is silent overflow munging to `OVERFLOW_PROJID` in non-namespace or fallback paths.

## `sources/bpf-next/include/linux/property.h`
Purpose: large unified firmware/software property API spanning device properties, fwnodes, graph traversal, software nodes, and inline property entry construction. Important pieces include `device_property_*` / `fwnode_property_*`, child/parent iteration macros, reference parsing, `struct property_entry`, `SOFTWARE_NODE_REFERENCE`, `PROPERTY_ENTRY_*` initializers, graph helpers, software-node registration APIs, and endian/compatibility helpers. Integration is broad across DT/ACPI/software-node consumers; risks are reference-lifetime management (`fwnode_handle_put` / scoped macros), compile-time initializer subtleties, and property typing/length correctness in the property-entry macros.

## `sources/bpf-next/include/linux/pruss_driver.h`
Purpose: PRU-ICSS subsystem interface for TI PRUSS users. Important symbols are enums for GPI mux/mode, PRU type, memory IDs, `struct pruss_mem_region`, `struct pruss`, and resource/config APIs like `pruss_get()`, `pruss_request_mem_region()`, and `pruss_cfg_*()`, all stubbed to `-EOPNOTSUPP` when `CONFIG_TI_PRUSS` is off. Integration spans remoteproc, regmap, clocks, and PRU memory management; study note is that the header documents SoC-specific mux exceptions and exposes shared-memory ownership via `mem_in_use`.

## `sources/bpf-next/include/linux/psci.h`
Purpose: ARM PSCI firmware interface declarations. Key items are power-state type macros, ToS/OSI helpers, `struct psci_operations psci_ops`, PSCI 0.1 function ID struct, and DT/ACPI init entry points gated by `CONFIG_ARM_PSCI_FW` and `CONFIG_ACPI`. Integration is with firmware calls via `<linux/arm-smccc.h>`; risk is that availability is configuration- and platform-dependent, so callers must not assume ACPI or DT init hooks exist.

## `sources/bpf-next/include/linux/pse-pd/pse.h`
Purpose: full public API and model for Power Sourcing Equipment controllers, including PoDL and IEEE 802.3 Clause 33 concepts. Important symbols include controller/state structs (`pse_controller_dev`, `pse_controller_ops`, `pse_pi`, `ethtool_pse_control_status`), interrupt mapping via `struct pse_irq_desc`, budget strategies, and ethtool/control registration APIs with `CONFIG_PSE_CONTROLLER` fallbacks. Integration ties device tree, regulators, ethtool netlink/UAPI enums, PHY/netdev paths, IRQ-driven notifications, and work/FIFO handling; risks are large state surface, driver-owned memory for range arrays, and controller/core split responsibilities around budgeting and notification semantics.

## `sources/bpf-next/include/linux/pseudo_fs.h`
Purpose: helper declarations for pseudo-filesystem setup. It defines `struct pseudo_fs_context` carrying super/export/xattr/dentry ops plus magic/flags, and `init_pseudo()` to initialize an `fs_context`. Integration is with VFS mount-time setup; visible study note is that this is a very small glue header and the behavior lives elsewhere.

## `sources/bpf-next/include/linux/psi.h`
Purpose: public entry points for PSI (pressure stall information) accounting, display, polling triggers, and cgroup integration. Important symbols are `psi_disabled`, `psi_system`, `psi_memstall_enter/leave`, `psi_show`, trigger creation/destruction/polling, and cgroup helpers like `psi_cgroup_alloc()` and `cgroup_move_task()` behind `CONFIG_PSI`. Integration crosses scheduler, cgroups, kernfs polling, and seq_file; risk is that disabled builds collapse to stubs, including `cgroup_move_task()` becoming only an RCU pointer assignment.

## `sources/bpf-next/include/linux/psi_types.h`
Purpose: PSI internal data model for tracked task states, resource states, trigger windows, per-CPU accounting, and group-level aggregation. Key definitions are `enum psi_task_count`, `enum psi_res`, `enum psi_states`, `struct psi_group_cpu`, `struct psi_window`, `struct psi_trigger`, and `struct psi_group`, all only present meaningfully under `CONFIG_PSI`. Integration is scheduler/accounting heavy with per-cpu cacheline layout and delayed work; risks are concurrency complexity, state-bit interpretation (`PSI_ONCPU`, `PSI_STATE_RESCHEDULE`), and feature shape changes when IRQ accounting is enabled.

## `sources/bpf-next/include/linux/psp-platform-access.h`
Purpose: exported AMD PSP platform-access mailbox API for non-CCP drivers. Important symbols are `enum psp_platform_access_msg`, packed request buffer headers/requests, and APIs `psp_send_platform_access_msg()`, `psp_ring_platform_doorbell()`, and `psp_check_platform_access_status()`. Integration is low-level firmware IPC; risk is strict packed-wire format and mailbox state errors (`EBUSY`, timeout, recovery) that callers must propagate cleanly.

## `sources/bpf-next/include/linux/psp-sev.h`
Purpose: very large AMD SEV/SEV-SNP public ABI and kernel helper surface. Important content includes policy bitmasks, firmware command enums, many packed command payload structs (`sev_data_*`, `sev_data_snp_*`), feature bits, and `CONFIG_CRYPTO_DEV_SP_PSP`-gated helpers such as `sev_do_cmd()`, guest lifecycle calls, firmware-page helpers, and platform init/status APIs. Integration role is binary/firmware ABI definition for virtualization and security flows; key risks are packed layout correctness, bitfield ABI sensitivity, platform-config stubs returning `-ENODEV`, and the sheer breadth of command-specific structures that must match firmware exactly.

## `sources/bpf-next/include/linux/psp-tee.h`
Purpose: AMD PSP Trusted Execution Environment command interface. It defines `enum tee_cmd_id` and exposes `psp_tee_process_cmd()` / `psp_check_tee_status()` when `CONFIG_CRYPTO_DEV_SP_PSP` is enabled, otherwise returning `-ENODEV`. Integration is another PSP mailbox-facing ABI; risk is that callers must treat device absence and timeout/busy failures as expected runtime outcomes.

## `sources/bpf-next/include/linux/psp.h`
Purpose: common low-level PSP mailbox bit definitions and physical-address translation helper. Key symbols are `__psp_pa(x)` (using SME-aware address translation on x86) plus `PSP_CMDRESP_*`, `PSP_DRBL_MSG`, and `PSP_DRBL_RING` bit definitions. Integration is shared infrastructure for PSP mailbox protocols; study note is that the header explicitly warns some mailboxes have divergent bit meanings and should layer local definitions.

## `sources/bpf-next/include/linux/pstore.h`
Purpose: core persistent-storage frontend/backend API for crash logs and related records. Important symbols are `enum pstore_type_id`, `struct pstore_record`, `struct pstore_info`, backend callback contracts (`open/read/write/erase/...`), registration APIs, frontend flag bits, and ftrace CPU/timestamp encoding helpers. Integration spans kmsg dump, filesystems, platform storage backends, and ftrace; risks include ABI stability of record-type IDs, panic-path buffer constraints, and backend responsibility for allocation/record identification.

## `sources/bpf-next/include/linux/pstore_blk.h`
Purpose: block-device-backed pstore backend registration/config API. It defines `struct pstore_device_info`, registration functions, `struct pstore_blk_config`, and `pstore_blk_get_config()`. Integration layers on `pstore.h` and `pstore_zone.h`; study note is that configuration is explicit about per-frontend sizing and dump-reason limits.

## `sources/bpf-next/include/linux/pstore_ram.h`
Purpose: platform-data definitions for ramoops/persistent RAM backend. Important symbols are `struct persistent_ram_ecc_info`, `RAMOOPS_FLAG_FTRACE_PER_CPU`, and `struct ramoops_platform_data` covering physical memory location, sizes, flags, and ECC config. Integration is platform/board configuration for pstore RAM; risk is that these fields directly shape reserved-memory layout and ECC expectations.

## `sources/bpf-next/include/linux/pstore_zone.h`
Purpose: generic zone-based pstore backend contract. Important items are read/write/erase callback typedefs, `struct pstore_zone_info`, size/alignment expectations, and registration helpers. Integration abstracts storage media behind fixed zones for kmsg/pmsg/console/ftrace; risk is documented semantic meaning of special write errors (`-EBUSY`, `-ENOMSG`) and strict sizing constraints.

## `sources/bpf-next/include/linux/ptdump.h`
Purpose: page-table dumping/checking interface. Key symbols are `struct ptdump_range`, `struct ptdump_state` with per-level callbacks/effective-protection hooks, `ptdump_walk_pgd_level_core()`, `ptdump_walk_pgd()`, `ptdump_check_wx()`, and `debug_checkwx()`. Integration is MM/debug tooling; risk is arch/MM-type dependence and optional `CONFIG_DEBUG_WX` enforcement.

## `sources/bpf-next/include/linux/pti.h`
Purpose: generic wrapper for page-table-isolation init/finalize hooks. If `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION` is enabled it includes `<asm/pti.h>`, otherwise `pti_init()` and `pti_finalize()` are empty inlines. Integration is arch mitigation bootstrap glue; study note is that the real semantics are arch-owned.

## `sources/bpf-next/include/linux/ptp_classify.h`
Purpose: PTP packet classification/parsing/update helpers for networking timestamping. Important symbols are class bitmasks, ports/message-type constants, `struct ptp_header`, `ptp_classify_raw()`, `ptp_parse_header()`, `ptp_get_msgtype()`, checksum-adjusting `ptp_header_update_correction()`, and `ptp_msg_is_sync()`, all stubbed out when `CONFIG_NET_PTP_CLASSIFY` is off. Integration spans skb parsing, UDP/IP/L2 encapsulations, and checksum maintenance; risks are header-offset assumptions, configuration stubs, and subtle checksum/correction-field updates on one-step hardware paths.

## `sources/bpf-next/include/linux/ptp_clock_kernel.h`
Purpose: primary in-kernel API for PTP hardware clocks. Important content includes `struct ptp_clock_request`, `struct ptp_system_timestamp`, large `struct ptp_clock_info` callback contract, event enum/union, helper math (`scaled_ppm_to_ppb`, `adjust_by_scaled_ppm`), and registration/event/index/worker APIs with config-dependent stubs. Integration is broad across PHC drivers, PPS, timecounter, device tree lookup, and optionally vclocks; risks are many callback variants with fallback behavior, locking expectations around pin lookup, and configuration differences between builtin/module/disabled builds.

## `sources/bpf-next/include/linux/ptp_kvm.h`
Purpose: KVM virtual PTP clock arch hooks. It declares init/exit plus `kvm_arch_ptp_get_clock()` and `kvm_arch_ptp_get_crosststamp()`. Integration is tight to KVM and clocksource IDs; study note is that no config stubs are provided here, so inclusion likely assumes arch/provider support elsewhere.

## `sources/bpf-next/include/linux/ptp_mock.h`
Purpose: optional mock PHC interface for virtual network devices. Important symbols are `mock_phc_create()`, `mock_phc_destroy()`, and `mock_phc_index()`, enabled by `CONFIG_PTP_1588_CLOCK_MOCK` and otherwise stubbed. Integration is test/virtualization-facing PHC emulation; risk is that disabled builds silently return `NULL`/`-1`.

## `sources/bpf-next/include/linux/ptp_pch.h`
Purpose: low-level helper prototypes for Intel PCH PTP hardware access. It exposes register-like read/write helpers and station-address setup against `struct pci_dev`. Integration is clearly driver-private-ish PCI helper surface; visible risk is tight hardware coupling with no abstraction beyond raw accessor names.

## `sources/bpf-next/include/linux/ptr_ring.h`
Purpose: lock-based single-producer/single-consumer-optimized pointer FIFO implementation with resize support. Important symbols are `struct ptr_ring`, produce/consume/full/empty helpers in normal/irq/bh/any forms, batching logic, `ptr_ring_unconsume()`, resize helpers, and init/cleanup allocation wrappers using `kvmalloc_array_noprof`. Integration is performance-sensitive queueing infrastructure; major risks are lock-ordering rules (consumer lock nests producer lock during resize), lockless-empty/full caveats, memory-ordering correctness via `smp_wmb`/`READ_ONCE`, and destroy-callback requirements on overflow/cleanup paths.

## `sources/bpf-next/include/linux/ptrace.h`
Purpose: main kernel ptrace interface and helper logic for access checks, event reporting, syscall-stop handling, and arch hooks. Important symbols include ptrace flags/options, `ptrace_may_access()`, event helpers (`ptrace_event*`, `ptrace_report_syscall_*`), task init/release helpers, single-step/block-step arch contracts, and numerous access/read/write entry points. Integration spans signals, seccomp, syscalls, namespaces, and arch register handling; risks are concurrency/RCU subtleties, namespace-sensitive PID reporting, and many arch-overridable behavior points with nontrivial defaults.

## `sources/bpf-next/include/linux/ptrace_api.h`
Purpose: compatibility shim that simply includes `linux/ptrace.h`. Integration role is header-path indirection only; no independent symbols or logic are present.

## `sources/bpf-next/include/linux/purgatory.h`
Purpose: exported symbols required by kexec purgatory code for SHA verification. Important symbols are `struct kexec_sha_region`, `purgatory_sha_regions[KEXEC_SEGMENT_MAX]`, and `purgatory_sha256_digest[SHA256_DIGEST_SIZE]`. Integration is binary/tooling relevant because symbol names and global visibility are explicitly required for kexec symbol lookup.

## `sources/bpf-next/include/linux/pvclock_gtod.h`
Purpose: notifier API for host-to-guest time synchronization updates. It declares `pvclock_gtod_register_notifier()` and `_unregister_notifier()` and documents that notifier `action` indicates whether time was stepped. Integration is timekeeping/virtualization glue; risk is that callbacks must interpret stepped vs non-stepped updates correctly.

## `sources/bpf-next/include/linux/pwm.h`
Purpose: full PWM core consumer/provider API, state model, waveform model, chip/device abstractions, lookup tables, and config-dependent stubs. Important pieces are `struct pwm_state`, `struct pwm_waveform`, `struct pwm_ops`, `struct pwm_chip`, `struct pwm_device`, consumer helpers (`pwm_apply_*`, `pwm_config`, `pwm_enable/disable`), provider registration helpers, and lookup-table support. Integration is broad across OF/fwnode, GPIO, char-dev exposure, and driver callbacks; risks are state-vs-hardware distinctions, atomic vs sleepable application paths, config-disabled fallback behavior, and waveform support only when the chip advertises matching callbacks.

## `sources/bpf-next/include/linux/pwm_backlight.h`
Purpose: platform data contract for the generic PWM backlight driver. Important fields in `struct platform_pwm_backlight_data` include brightness limits/defaults, period, optional level table, delays, and lifecycle/notification callbacks. Integration is board/platform configuration for `pwm_bl`; risk is that policy hooks (`notify`, `notify_after`, `init/exit`) are driver/board owned and can materially affect behavior.

## `sources/bpf-next/include/linux/pwrseq/consumer.h`
Purpose: consumer-facing API for the power sequencing subsystem. It exports `pwrseq_get()/put()`, `devm_pwrseq_get()`, and `pwrseq_power_on/off()` behind `CONFIG_POWER_SEQUENCING`, with `-ENOSYS` stubs otherwise. Integration is device-to-provider binding glue; study note is that callers must gracefully handle subsystem absence.

## `sources/bpf-next/include/linux/pwrseq/provider.h`
Purpose: provider registration/configuration API for power sequencing devices. Important symbols are `pwrseq_power_state_func`, `pwrseq_match_func`, `struct pwrseq_unit_data`, `struct pwrseq_target_data`, `struct pwrseq_config`, registration helpers, and `pwrseq_device_get_drvdata()`. Integration models dependency-ordered units and named targets; risks are dependency ordering correctness, NULL-terminated array conventions, and post-enable callback semantics occurring after lock release.

## `sources/bpf-next/include/linux/pxa168_eth.h`
Purpose: platform-data definition for the PXA168 Ethernet driver. Important fields are port/PHY selection, fixed speed/duplex vs autonegotiation, `phy_interface_t`, queue-size overrides, and a board-specific `init()` callback. Integration is old-style board/platform configuration; risk is that invalid fixed-link settings or queue overrides directly affect driver behavior.

## `sources/bpf-next/include/linux/pxa2xx_ssp.h`
Purpose: extensive register/bit definition and helper API for PXA-family SSP controllers and descendants. Important content includes register offsets, many SoC-specific bitfields/threshold macros, `enum pxa_ssp_type`, `struct ssp_device`, low-level read/write/enable/disable helpers, and optional request/free APIs under `CONFIG_PXA_SSP`. Integration is hardware-driver facing and ABI/tooling relevant at the register level; risks are SoC variation, large macro surface with overlapping meanings, and config stubs returning `NULL` for controller acquisition.

## `sources/bpf-next/include/linux/qat/qat_mig_dev.h`
Purpose: Intel QAT VF migration-device interface. Important symbols are `struct qat_mig_dev` with saved state/setup buffers and sizes, plus lifecycle APIs such as `qat_vfmig_create/init/open/suspend/save_state/load_state/destroy`. Integration is virtualization/migration support tied to PCI VFs and accelerator parent state; risk is that setup/state buffer sizing is externally significant and must match producer/consumer expectations exactly.
