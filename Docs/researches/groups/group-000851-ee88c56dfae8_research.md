## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-sysparm.c`
- Purpose: exposes PAPR system-parameter get/set support via in-kernel helpers `papr_sysparm_get()` / `papr_sysparm_set()` and a misc device `/dev/papr-sysparm` with `PAPR_SYSPARM_IOC_GET` / `PAPR_SYSPARM_IOC_SET`.
- Key symbols/config: `struct papr_sysparm_buf` length is stored big-endian; `papr_sysparm_buf_can_submit()` rejects oversize payloads before RTAS; `papr_sysparm_buf_clamp_length()` sanitizes firmware-returned lengths before copying back to callers.
- Dependencies/integration/risk: depends on RTAS tokens, `rtas_work_area_alloc()`, and uaccess helpers; init only registers if `RTAS_FN_IBM_GET_SYSTEM_PARAMETER` exists. User ABI is `struct papr_sysparm_io_block`; notable behavior is that GET copies a full `PAPR_SYSPARM_MAX_OUTPUT` buffer back to userspace regardless of returned length, and RTAS status codes are translated to Linux errno.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-vpd.c`
- Purpose: implements `/dev/papr-vpd`, where `PAPR_VPD_IOC_CREATE_HANDLE` snapshots VPD for a user-supplied location code into an fd-backed immutable blob for later reads.
- Key symbols/config: `rtas_ibm_get_vpd()` wraps `ibm,get-vpd`, handling retry/busy states and sequence progression; `vpd_sequence_begin/end/fill_work_area()` adapt that call pattern to the generic `papr_rtas_sequence` blob generator.
- Dependencies/integration/risk: relies on `papr-rtas-common.h`, `papr_rtas_setup_file_interface()`, shared `rtas_ibm_get_vpd_lock`, and 4K RTAS work areas. Main safety points are location-code termination validation, single-sequence serialization, and a WARN path if firmware claims it wrote past the work-area size.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr_platform_attributes.c`
- Purpose: builds `/sys/firmware/papr/energy_scale_info/<id>/{desc,value,value_desc}` from `H_GET_ENERGY_SCALE_INFO`.
- Key symbols/config: on-demand `papr_get_attr()` fetches one attribute every read; boot-time `papr_init()` fetches all attributes, allocates one `papr_group` per returned ID, and conditionally omits `value_desc` if empty. Sizes are derived from packed hypervisor structs `h_energy_scale_info_hdr` and `energy_scale_attribute`.
- Dependencies/integration/risk: depends on `plpar_hcall_norets()`, `firmware_has_feature(FW_FEATURE_ENERGY_SCALE_INFO)`, sysfs/kobject APIs, and `firmware_kobj`. Risks visible in code: repeated hcalls per read, manual buffer growth/retry logic, some failure paths collapse to `-ENOMEM`, and `esi_buf_size` recalculation uses `CURR_MAX_ESI_ATTRS * max_esi_attrs`, which is worth re-checking when studying sizing.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr_scm.c`
- Purpose: large PAPR Storage Class Memory driver that binds hypervisor SCM regions, exposes them as NVDIMMs/regions, supports metadata ioctls, PAPR PDSMs, health/perf sysfs, poison handling, and optional perf PMU integration.
- Key symbols/config: `struct papr_scm_priv` holds DRC identity, bind state, NVDIMM bus/region objects, health cache, dirty-shutdown counter, perf-stat sizing, and injection mask; binding flows through `drc_pmem_bind()/unbind()/query_n_bind()`, metadata via `H_SCM_{READ,WRITE}_METADATA`, health via `H_SCM_HEALTH`, perf via `H_SCM_PERFORMANCE_STATS`, and ioctl/PDSM dispatch through `papr_scm_ndctl()` plus `papr_scm_service_pdsm()`.
- Dependencies/integration/risk: tightly coupled to `libnvdimm`, OF properties (`ibm,my-drc-index`, block geometry, GUID, flags), machine-check notifier flow, and Power hypervisor hcalls. Visible risks/study notes: arithmetic on `blocks * block_size` is called out once as a potential overflow, `pdsm_cmd_desc()` uses `if (cmd >= 0 || cmd < ARRAY_SIZE(...))` which makes the bounds check effectively always true for nonnegative enums, metadata read/write use direct typed stores from byte buffers, and many operations rely on retry/long-busy loops with hypervisor-specific semantics.

## `sources/bpf-next/arch/powerpc/platforms/pseries/pci.c`
- Purpose: pSeries PCI support glue, mainly final platform fixups plus SR-IOV PE mapping support when `CONFIG_PCI_IOV` is enabled.
- Key symbols/config: SR-IOV path builds `pe_map_bar_entry` arrays, calls RTAS `RTAS_FN_IBM_OPEN_SRIOV_MAP_PE_NUMBER`, records resulting PE numbers in `pci_dn->pe_num_map`, and installs `ppc_md.pcibios_sriov_enable/disable` in `pSeries_final_fixup()`. Non-SR-IOV logic includes Winbond IDE quirk handling and root-bridge link-speed parsing from `ibm,pcie-link-speed-stats`.
- Dependencies/integration/risk: depends on OF `pci_dn`, RTAS data buffer locking, PHB BUID/config address helpers, and generic PCI fixup infrastructure. Study notes: `pseries_associate_pes()` overwrites one entry per VF while iterating BARs, so firmware interface expectations matter; resource probing uses OF speed properties rather than config-space training state.

## `sources/bpf-next/arch/powerpc/platforms/pseries/pci_dlpar.c`
- Purpose: dynamic PHB add/remove support for PCI hotplug/DLPAR on pSeries.
- Key symbols/config: `init_phb_dynamic()` registers NUMA nodes if needed, allocates a `pci_controller`, sets up RTAS/OF ranges/MSI/IOMMU/EEH, scans the PHB, and finishes bus addition; `remove_phb_dynamic()` tears that back down after ensuring the root bus has no children/devices.
- Dependencies/integration/risk: integrates with EEH, MSI domain management, IOMMU registration, deferred host-bridge release, and the root-bridge prepare callback in `pci.c/setup.c`. Main constraints are strict emptiness requirements on removal and reliance on deferred freeing through `pcibios_free_controller_deferred()`.

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks-secvar.c`
- Purpose: plugs PLPKS-backed secure-variable operations into the platform secvar layer, selecting static vs dynamic key-management mode.
- Key symbols/config: `plpks_get_variable()` / `plpks_set_variable()` convert UTF-8 names to UTF-16LE `plpks_var` names, use `plpks_read_os_var()` / `plpks_signed_update_var()`, and treat the first 8 bytes of write payload as big-endian signed-update flags. Mode detection comes from firmware variable `SB_VERSION`, and exported format strings are synthesized as `ibm,plpks-sb-vN`.
- Dependencies/integration/risk: depends on `asm/secvar.h`, `asm/plpks.h`, UTF conversion, and `set_secvar_ops()`. Study notes: write path preserves PLPKS-specific error codes while read path normalizes most failures to `-EIO`; variable allowlists differ between static and dynamic modes.

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks-sysfs.c`
- Purpose: publishes PLPKS configuration under `/sys/firmware/plpks/config`.
- Key symbols/config: macro `PLPKS_CONFIG_ATTR` generates read-only sysfs attributes for version, object sizes, storage usage, supported policies, signed-update algorithms, and wrapping features; `plpks_config_create_softlink()` optionally links this config subtree elsewhere.
- Dependencies/integration/risk: depends entirely on getters in `plpks.c` and `firmware_kobj`; init runs only if `plpks_is_available()`. Code is straightforward, with lifetime centered on two kobjects and one attribute group.

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks.c`
- Purpose: core POWER LPAR Platform KeyStore implementation, including config discovery, password/auth handling, object read/write/remove, signed updates, wrapping/unwrap support, and kexec password handoff.
- Key symbols/config: global cached config fields (`version`, `maxobjsize`, `supportedpolicies`, `wrappingfeatures`, etc.) are populated by `_plpks_get_config()`; object identity is encoded by `construct_label()`, authorization by `construct_auth()`, and most hypervisor status handling funnels through `pseries_status_to_err()`. Public entry points include `plpks_{read,write,remove}_*`, `plpks_signed_update_var()`, `plpks_gen_wrapping_key()`, `plpks_wrap_object()`, `plpks_unwrap_object()`, and FDT helpers for preserving the OS password across kexec.
- Dependencies/integration/risk: depends on many PAPR hcalls (`H_PKS_*`), memblock/FDT early boot hooks, endian helpers, and firmware feature checks. Risks/study notes: many buffers must not cross page boundaries and are over-allocated/aligned manually; busy-loop handling varies by call; wrap/unwrap size math is local policy (`+/- 1024`) rather than firmware-derived; and correctness of secure-variable callers depends on label/auth conventions here.

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks_sed_ops.c`
- Purpose: bridges Linux SED Opal key storage to PLPKS objects.
- Key symbols/config: `plpks_init_var()` maps key names into PLPKS label/component conventions, including a special mangled label for `opal-boot-pin`; `sed_read_key()` reads `struct plpks_sed_object_data`, while `sed_write_key()` rewrites that structure then removes and recreates the object.
- Dependencies/integration/risk: depends on PLPKS availability and `linux/sed-opal-key.h`. Study notes: payload format is fixed-width and endian-tagged; write path does not visibly bound-check `keylen` against `data.key[32]`, so callers’ length discipline matters.

## `sources/bpf-next/arch/powerpc/platforms/pseries/pmem.c`
- Purpose: handles pSeries persistent-memory hotplug events by DRC index, attaching or detaching OF nodes under the persistent-memory bus.
- Key symbols/config: `dlpar_hp_pmem()` locates the top-level `ibm,persistent-memory` node, validates the hotplug error log, serializes with `lock_device_hotplug()`, then dispatches to `pmem_drc_add_node()` or `pmem_drc_remove_node()`. Add path acquires/configures/attaches the connector; remove path finds the child node by `ibm,my-drc-index`, detaches it, and releases the DRC.
- Dependencies/integration/risk: relies on generic DLPAR helpers, OF reconfig side effects that create/destroy platform devices, and `machine_arch_initcall()` bus probing. Main study point is that device creation/removal is largely delegated to the OF/DLPAR framework.

## `sources/bpf-next/arch/powerpc/platforms/pseries/power.c`
- Purpose: exposes the `auto_poweron` policy knob controlling UPS-related restart behavior.
- Key symbols/config: global `rtas_poweron_auto` is exported elsewhere and surfaced as a sysfs attribute; with `CONFIG_PM` disabled it creates a standalone `/power/auto_poweron`, otherwise it adds the file under the existing PM `power_kobj`.
- Dependencies/integration/risk: small sysfs-only file, but it influences `pseries_power_off()` in `setup.c`. Parsing is minimal `sscanf()`-based and only accepts `0` or `1`.

## `sources/bpf-next/arch/powerpc/platforms/pseries/pseries.h`
- Purpose: central pSeries platform header declaring DLPAR, PCI, RAS, security, RNG, PMEM, and machine-check entry points plus a few exported globals.
- Key symbols/config: exposes `rtas_poweron_auto`, `pseries_pci_controller_ops`, CMO parameters, `pseries_security_flavor`, and conditional stubs for memory hotplug / CPU hotplug / hash-MMU-only helpers.
- Dependencies/integration/risk: this header is the cross-file contract for most of the directory. Study focus should be which initcall-level features are optional by Kconfig and which APIs are expected by `setup.c` and the generic PPC machine descriptor.

## `sources/bpf-next/arch/powerpc/platforms/pseries/pseries_energy.c`
- Purpose: exports hypervisor energy-management hints via sysfs for CPU activate/deactivate recommendations.
- Key symbols/config: `cpu_to_drc_index()` and `drc_index_to_cpu()` translate between logical CPUs and DRC indexes using `/cpus` OF properties; `get_best_energy_list()` and `get_best_energy_data()` issue `H_BEST_ENERGY` in two flag modes to build global and per-CPU hints.
- Dependencies/integration/risk: depends on `FW_FEATURE_BEST_ENERGY`, OF DRC metadata, CPU topology helpers, and per-CPU sysfs device creation. Risks/study notes: parsing `/cpus` properties has legacy and modern branches; global hint list filters based on online state; cleanup assumes creation succeeded for all CPUs once `sysfs_entries` is set.

## `sources/bpf-next/arch/powerpc/platforms/pseries/ras.c`
- Purpose: implements pSeries RAS interrupt handling for hotplug, EPOW/power events, internal hardware errors, and firmware-assisted machine-check decoding/recovery.
- Key symbols/config: IRQ init binds `/event-sources/*` nodes to handlers; hotplug interrupts feed `queue_hotplug_event()`, EPOW interrupts parse RTAS logs into shutdown/warning actions, and error interrupts can power off immediately on fatal severity. Machine-check flow is split between firmware-NMI buffer extraction (`fwnmi_get_errinfo()`), real-mode triage, and virtual-mode translation into `machine_check_event` / `mce_error_info`.
- Dependencies/integration/risk: depends heavily on RTAS log formats, FWNMI support, `local_paca` buffers, `mce.h`, and orderly/emergency poweroff paths. Study notes: error-log parsing is version/section-format sensitive; real-mode handling tries limited recovery for ERAT/SLB cases; and buffer lifetime is delicate because per-CPU MCE storage is intentionally lockless.

## `sources/bpf-next/arch/powerpc/platforms/pseries/reconfig.c`
- Purpose: implements the legacy write-only `/proc/powerpc/ofdt` interface for dynamic OF node/property mutation.
- Key symbols/config: commands are textual (`add_node`, `remove_node`, `add_property`, `remove_property`, `update_property`); helpers parse raw buffers into `struct property` chains and call OF core mutators such as `of_attach_node()`, `of_add_property()`, and `of_update_property()`.
- Dependencies/integration/risk: gated by `security_locked_down(LOCKDOWN_DEVICE_TREE)` and heavily tied to OF internals plus helper code in `of_helpers.h`. Risks are inherent to the interface: ad hoc string parsing, direct device-tree mutation from userspace, limited validation, and special side effects like `slb_set_size()` on certain property names.

## `sources/bpf-next/arch/powerpc/platforms/pseries/rng.c`
- Purpose: wires the hypervisor RNG (`H_RANDOM`) into the platform random-seed hook.
- Key symbols/config: `pseries_get_random_long()` performs the hcall and returns one machine word; `pseries_rng_init()` enables it only if an `ibm,random` compatible OF node exists.
- Dependencies/integration/risk: very small integration file, depending on OF discovery and `ppc_md.get_random_seed`. Failure mode is simply “no seed available”.

## `sources/bpf-next/arch/powerpc/platforms/pseries/rtas-fadump.c`
- Purpose: firmware-assisted dump backend for PowerVM, covering registration, activation discovery, dump processing, CPU-note reconstruction, sysfs/proc reporting hooks, and dump invalidation.
- Key symbols/config: dump layout is carried in `struct rtas_fadump_mem_struct`; `rtas_fadump_init_mem_struct()` builds the section table, `rtas_fadump_register()/unregister()/invalidate()` drive `ibm,configure-kernel-dump`, and `rtas_fadump_process()` validates captured regions then rebuilds ELF CPU notes from RTAS register-save records.
- Dependencies/integration/risk: depends on generic fadump infrastructure (`struct fw_dump`, `fadump_*` helpers), RTAS calls, flat-device-tree properties, and the companion header’s ABI structs/macros. Study notes: section-count math is explicit to satisfy firmware, boot-memory accounting includes hole size separately, and processing tolerates unknown region types for backward compatibility but rejects invalid core dump sections.

## `sources/bpf-next/arch/powerpc/platforms/pseries/rtas-fadump.h`
- Purpose: defines the firmware-assisted dump memory structures, section IDs, limits, and parsing helpers used by `rtas-fadump.c`.
- Key symbols/config: section constants distinguish firmware-owned CPU/HPTE/real-mode regions from OS-defined parameter area; `struct rtas_fadump_mem_struct` is a fixed 10-section v1 layout; register-save parsing uses `rtas_fadump_reg_save_area_header`, `rtas_fadump_reg_entry`, and `RTAS_FADUMP_SKIP_TO_NEXT_CPU`.
- Dependencies/integration/risk: this is ABI-facing layout code, so packing, endian fields, and constants are critical. Worth studying alongside PAPR section-count limits because higher-level code depends on these hard maxima.

## `sources/bpf-next/arch/powerpc/platforms/pseries/rtas-work-area.c`
- Purpose: provides a small allocator for RTAS-addressable work areas, with an early-boot single-buffer fallback and a later genalloc+mempool-backed arena.
- Key symbols/config: arena sizing is fixed at `RTAS_WORK_AREA_MAX_ALLOC_SZ * 2`; allocations serialize through a mutex plus `wait_event()` for FCFS behavior; descriptors come from a mempool, while actual buffers come from a page-aligned reserved arena. Early boot uses one static 4K buffer.
- Dependencies/integration/risk: depends on memblock reservation, `gen_pool`, `mempool`, and RTAS function availability checks in `rtas_work_area_reserve_arena()`. Study notes: oversized requests are only WARNed, not hard-failed in the internal allocator; callers rely on wrapper-side compile-time checks.

## `sources/bpf-next/arch/powerpc/platforms/pseries/setup.c`
- Purpose: main pSeries machine setup file, defining the platform probe/setup/init paths, firmware feature discovery, PHB discovery, security mitigation setup, power-off behavior, exception-mode toggles, and machine descriptor.
- Key symbols/config: major flows include `pSeries_probe()`, `pSeries_setup_arch()`, `pseries_init()`, `fwnmi_init()`, `pSeries_cmo_feature_init()`, `pSeries_discover_phbs()`, and `pseries_setup_security_mitigations()`. It installs many `ppc_md` hooks, manages LPAR-specific behavior, configures radix/hash constraints, DTL buffers, RNG, SR-IOV resource fixups, CPU hotplug hooks, and relocation-on-exception state.
- Dependencies/integration/risk: this is the integration hub for most files in the directory and depends on RTAS, hcalls, OF, PCI, EEH, IOMMU, SMP, security features, kexec, and early memory allocators. Study notes: several platform behaviors are conditional on firmware features; CMO parsing uses `papr_sysparm_get()` on a mutable buffer; and many low-level transitions here are partition-wide or early-boot-only.

## `sources/bpf-next/arch/powerpc/platforms/pseries/smp.c`
- Purpose: pSeries SMP bring-up and IPI logic, including RTAS CPU start, OF spin-loop tracking, per-CPU setup, and optional doorbell-based sibling IPIs.
- Key symbols/config: `smp_startup_cpu()` uses `query-cpu-stopped-state` and `start-cpu`; `smp_pSeries_kick_cpu()` releases secondaries via `paca_ptrs[nr]->cpu_start`; `pSeries_smp_probe()` selects XIVE/XICS hooks and may replace the generic IPI path with `dbell_or_ic_cause_ipi()`.
- Dependencies/integration/risk: depends on RTAS, PACA, XICS/XIVE, VPA init, and CPU feature / KVM guest checks. Study notes: boot-time assumptions differ depending on whether firmware supports query-cpu-stopped-state; doorbells are only used in narrow topologies/guest modes.

## `sources/bpf-next/arch/powerpc/platforms/pseries/suspend.c`
- Purpose: exposes partition hibernation/suspend-to-memory control for LPARs through a `power/hibernate` sysfs node and suspend ops.
- Key symbols/config: userspace writes a stream ID, `pseries_suspend_begin()` polls `H_VASI_STATE` until the partition is in `H_VASI_SUSPENDING`, then `pm_suspend(PM_SUSPEND_MEM)` triggers `rtas_ibm_suspend_me()` through `pseries_suspend_enter()`. Read side reports that the kernel handles DT updates after resume.
- Dependencies/integration/risk: depends on `FW_FEATURE_LPAR`, the power subsystem registration helpers, RTAS suspend call, and `post_mobility_fixup()`. Study point: the user ABI is privileged and string-to-hex parsed, with simple 1-second retry polling on `-EAGAIN`.

## `sources/bpf-next/arch/powerpc/platforms/pseries/svm.c`
- Purpose: secure-VM platform support for pSeries guests, mainly DMA/SWIOTLB handling and memory share/unshare helpers.
- Key symbols/config: `init_svm()` forces SWIOTLB usage and shares the SWIOTLB buffer with the host for secure guests; `set_memory_encrypted()` / `set_memory_decrypted()` translate kernel virtual ranges to ultravisor share-state operations; `dtl_cache_ctor()` shares dispatch-trace-log pages once.
- Dependencies/integration/risk: depends on secure-guest detection, ultravisor APIs, SWIOTLB internals, and DTL allocation hooks from `setup.c`. Main constraints are page alignment and page-tracking for shared DTL buffers.

## `sources/bpf-next/arch/powerpc/platforms/pseries/vas-sysfs.c`
- Purpose: creates sysfs representation of VAS GZIP credit capabilities under a misc device-backed `vas0` hierarchy.
- Key symbols/config: `sysfs_pseries_vas_init()` registers `/sys/devices/virtual/misc/vas/vas0/gzip/{default_capabilities,qos_capabilities}`; `sysfs_add_vas_caps()` adds one capability directory per `vas_cop_feat_caps`; per-entry attributes expose `nr_total_credits`, `nr_used_credits`, and QoS-only `update_total_credits`.
- Dependencies/integration/risk: depends on `vas.h`, miscdevice registration, and `vas_reconfig_capabilties()` for runtime QoS updates. Study notes: kobject type selection is keyed by `caps->descriptor`; store path trusts userspace to supply the hypervisor-announced new credit total and returns `-EINVAL` on any reconfiguration failure.
