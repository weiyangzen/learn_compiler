## `sources/bpf-next/drivers/firmware/psci/psci.c`
- Purpose: core Arm PSCI firmware glue for CPU power, suspend, restart/poweroff, DT/ACPI discovery, and optional SMCCC/hibernate/debugfs integration.
- Important symbols: global `psci_ops`, `invoke_psci_fn`, `psci_conduit`, `resident_cpu`; version-specific wrappers like `psci_0_1_*`, `psci_0_2_*`; feature flags `psci_cpu_suspend_feature`, `psci_system_reset2_supported`, `psci_system_off2_hibernate_supported`.
- Configuration/probing: `psci_dt_init()` matches `arm,psci*` compatibles and chooses `psci_0_1_init`, `psci_0_2_init`, or `psci_1_0_init`; `psci_acpi_init()` forces PSCI 0.2+ for ACPI. Conduit comes from DT `"method"` or ACPI helpers.
- Dependencies/integration: uses SMCCC (`arm_smccc_smc/hvc`), suspend/cpuidle, restart/poweroff hooks, KVM hypervisor feature init via `kvm_init_hyp_services()`, and platform suspend ops.
- Risks: many paths trust firmware return values and capabilities; resident Trusted OS handling is critical because bad `CPU_OFF` on the TOS CPU is treated as fatal; version/conduit mismatch or bad DT properties abort initialization.
- Study notes: good entry points are `psci_probe()`, `psci_0_2_set_functions()`, and the suspend path split between `psci_cpu_suspend_enter()` and `psci_system_suspend_enter()`.

## `sources/bpf-next/drivers/firmware/psci/psci_checker.c`
- Purpose: late-init self-test module for PSCI hotplug and cpuidle/suspend behavior.
- Important symbols: `psci_ops_check()`, `down_and_up_cpus()`, `hotplug_tests()`, `suspend_tests()`, worker `suspend_test_thread()`, completions `suspend_threads_started/done`.
- Dependencies/integration: consumes exported `psci_ops` and `psci_tos_resident_on()`, uses CPU hotplug (`remove_cpu`/`add_cpu`), cpuidle driver state tables, timers, and per-CPU kthreads pinned to online CPUs.
- Behavior: hotplug tests validate expected error codes for last CPU and TOS-resident CPU; suspend tests iterate cpuidle states `1..state_count-1` for `NUM_SUSPEND_CYCLE` rounds and classify full suspend vs shallower state vs error.
- Risks: assumes initcall-time exclusivity over hotplug/cpuidle activity; suspend tests only work where cpuidle exists and may be noisy on platforms with unusual timer-broadcast behavior; errors are aggregated but not deeply diagnosed.
- Study notes: this is validation code, not runtime control logic. Read it alongside `psci.c` to understand expected PSCI semantics from the kernel side.

## `sources/bpf-next/drivers/firmware/qcom/Kconfig`
- Purpose: Kconfig surface for Qualcomm firmware drivers: SCM, TZ memory allocator, and QSEECOM/UEFI secure app support.
- Important options: `QCOM_SCM`, `QCOM_TZMEM`, allocator choice `QCOM_TZMEM_MODE_GENERIC` vs `QCOM_TZMEM_MODE_SHMBRIDGE`, `QCOM_QSEECOM`, `QCOM_QSEECOM_UEFISECAPP`.
- Dependencies: `QCOM_SCM` selects `QCOM_TZMEM`; `QCOM_TZMEM` selects `GENERIC_ALLOCATOR`; QSEECOM requires built-in `QCOM_SCM=y`; UEFI secure app client also depends on `EFI`.
- Integration role: allocator mode changes ABI expectations for buffers passed into TrustZone; SHM Bridge mode explicitly requires TZMem-backed buffers for all TrustZone-facing buffers.
- Risks: the help text makes allocator mode semantically significant, not just an implementation choice; enabling QSEECOM without matching firmware/app support only yields probe-time no-op behavior from code.

## `sources/bpf-next/drivers/firmware/qcom/Makefile`
- Purpose: build wiring for Qualcomm firmware drivers.
- Important mappings: `qcom-scm-objs := qcom_scm.o qcom_scm-smc.o qcom_scm-legacy.o`; separate modules/objects for `qcom_tzmem`, `qcom_qseecom`, and `qcom_qseecom_uefisecapp`.
- Integration role: `qcom_scm` is a composite object spanning generic API plus both SMC conventions; QSEECOM pieces are layered on top rather than merged into SCM build products.
- Study notes: object split reflects architecture boundaries clearly: transport (`qcom_scm-smc.c`, `qcom_scm-legacy.c`), API/orchestration (`qcom_scm.c`), allocator (`qcom_tzmem.c`), and client drivers.

## `sources/bpf-next/drivers/firmware/qcom/qcom_qseecom.c`
- Purpose: lightweight platform driver that discovers known SEE apps and exposes them as auxiliary devices.
- Important symbols: `struct qseecom_app_desc`, `qseecom_client_register()`, `qseecom_client_release()`, `qcom_qseecom_apps[]`, `qcom_qseecom_probe()`.
- Dependencies/integration: depends on `qcom_scm_qseecom_app_get_id()` to resolve app IDs and on the auxiliary bus for handing off app-specific client logic.
- Behavior: for each supported app name, probe asks TrustZone for an app ID; missing apps are silently skipped (`-ENOENT` becomes success), present apps become `struct qseecom_client` auxiliary devices.
- Risks: the supported-app table is static and tiny here; app discovery and device lifetime are cleanly devm-managed, but any app-specific behavior lives elsewhere.
- Study notes: this file is intentionally thin; most interesting protocol work is in `qcom_scm.c` and `qcom_qseecom_uefisecapp.c`.

## `sources/bpf-next/drivers/firmware/qcom/qcom_qseecom_uefisecapp.c`
- Purpose: client driver for Qualcomm’s `uefisecapp`, translating Linux `efivar` operations into QSEECOM request/response buffers.
- Important symbols: packed request/response structs for `GET_VARIABLE`, `SET_VARIABLE`, `GET_NEXT_VARIABLE`, `QUERY_VARIABLE_INFO`; alignment helpers like `qcuefi_buf_align_fields()` and `__reqdata_offs()`; global singleton `__qcuefi`; exported `efivar_operations`.
- Dependencies/integration: depends on auxiliary `qseecom_client`, QSEECOM send primitive `qcom_qseecom_app_send()`, EFI core (`efivars_register()`), and `qcom_tzmem` pools because request/response buffers must be TrustZone-shareable and, per comments, sometimes contiguous in one DMA block.
- Behavior: builds tightly packed/aligned command buffers, validates names/sizes, maps uefisecapp status to EFI status, and registers itself as the system efivar backend once probed.
- Risks: this is ABI-sensitive reverse-engineered code. Alignment, contiguous allocation, and exact command IDs/field sizes matter. The single global `__qcuefi` means only one active backend is supported. Errors frequently collapse to `EFI_DEVICE_ERROR`.
- Study notes: the comments around alignment and combined request/response allocation are the key to understanding why the buffer-building macros dominate the file.

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm-legacy.c`
- Purpose: legacy Qualcomm SCM transport using older command/response shared-memory layout plus SMC invocation.
- Important symbols: `struct scm_legacy_command`, `struct scm_legacy_response`, `scm_legacy_call()`, `scm_legacy_call_atomic()`, helper `__scm_legacy_do()`.
- Dependencies/integration: used by `qcom_scm.c` when convention probing selects `SMC_CONVENTION_LEGACY`; relies on DMA-mapped coherent buffers and `qcom_scm_remap_error()`.
- Behavior: non-atomic path allocates a contiguous command+response block, fills 32-bit little-endian args, maps it for DMA, invokes secure world, then polls `rsp->is_complete` and copies up to `MAX_QCOM_SCM_RETS`.
- Risks: legacy ABI is 32-bit oriented (`__le32` arguments/results), assumes polling on `is_complete`, and uses a global mutex for serialization. Atomic mode hard-limits to 5 args / 3 return values.
- Study notes: compare this file with `qcom_scm-smc.c`; the contrast shows the migration from mailbox-style shared buffers to SMCCC-style register/ext-arg calling.

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm-smc.c`
- Purpose: modern Qualcomm SCM transport over SMCCC SMC calls, including waitqueue and retry handling.
- Important symbols: `__scm_smc_call()`, `__scm_smc_do()`, `__scm_smc_do_quirk()`, `__scm_smc_do_quirk_handle_waitq()`, `scm_get_wq_ctx()`, `fill_wq_resume_args()`.
- Dependencies/integration: consumes `qcom_scm_desc`, `qcom_scm_convention`, `qcom_tzmem` pools for external argument buffers, and waitqueue completion helpers implemented in `qcom_scm.c`.
- Behavior: first four args are passed in registers, extras go in a TZMem buffer whose physical address is placed in the last register; non-atomic calls serialize with a mutex, handle Qualcomm A6 quirk, resume from `QCOM_SCM_WAITQ_SLEEP`, and retry `QCOM_SCM_V2_EBUSY`.
- Risks: correctness depends on exact convention (`ARM_32` vs `ARM_64`), correct endianness for ext-arg buffers, and working waitqueue interrupt plumbing; atomic calls skip mutex/waitqueue flow and cannot sleep.
- Study notes: this is the transport layer most other Qualcomm firmware features ultimately ride on.

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm.c`
- Purpose: main Qualcomm SCM driver and exported API surface for boot, PAS, memory assignment, crypto/ICE, QSEECOM, QTEE, waitqueues, download mode, and platform-device bring-up.
- Important symbols: global `__scm`, convention probe `__get_convention()`, top-level dispatchers `qcom_scm_call()` / `_atomic()`, huge family of exported APIs (`qcom_scm_pas_*`, `qcom_scm_assign_mem`, `qcom_scm_ice_*`, `qcom_scm_qseecom_*`, `qcom_scm_qtee_*`, etc.), `qcom_scm_probe()`.
- Dependencies/integration: depends on clocks, interconnect, reserved memory, `qcom_tzmem`, reset-controller framework, OF IRQ plumbing, SMCCC transport backends, and optionally QSEECOM/QTEE/Gunyah watchdog child devices.
- Behavior: probe enables TZMem, creates a mempool, discovers waitqueue support/IRQ, publishes `__scm` with release/acquire ordering, then initializes optional subsystems. Runtime APIs wrap secure calls with the needed clock/bandwidth votes and buffer preparation.
- QSEECOM path: includes serialized non-reentrant SCM calls, version probing, machine allowlist, platform-device creation, app ID lookup, and app send support.
- Risks: this file is highly stateful and central. Many APIs assume `__scm` is initialized; some branches silently degrade by availability probing. Security-sensitive paths manipulate raw physical addresses, memory ownership, wrapped keys, or boot/shutdown state. The allowlist comment explicitly admits incomplete QSEECOM reentrancy support.
- Study notes: read in layers: probe/setup first, then `qcom_scm_call*`, then one API family at a time. The PAS and QSEECOM sections are especially ABI-heavy.

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm.h`
- Purpose: internal Qualcomm SCM transport/API header shared by the driver split.
- Important symbols: `enum qcom_scm_convention`, `struct qcom_scm_desc`, `struct qcom_scm_res`, `QCOM_SCM_ARGS(...)` encoding macro, service/command ID constants, error constants, `qcom_scm_remap_error()`.
- Dependencies/integration: bridges `qcom_scm.c`, `qcom_scm-smc.c`, `qcom_scm-legacy.c`, and `qcom_tzmem.c`; exposes transport entry points and waitqueue helpers.
- ABI role: `qcom_scm_desc` is the canonical call descriptor; `arginfo` packs argument count and per-argument direction/type metadata into the SMCCC encoding consumed by firmware.
- Risks: service/command IDs and `arginfo` encodings are ABI-critical. Mislabeling RO/RW/VAL or wrong argument count would corrupt secure calls.

## `sources/bpf-next/drivers/firmware/qcom/qcom_tzmem.c`
- Purpose: allocator for TrustZone-shareable memory, with optional SHM Bridge tagging/registration.
- Important symbols: `struct qcom_tzmem_pool`, `struct qcom_tzmem_area`, `struct qcom_tzmem_chunk`, `qcom_tzmem_pool_new/free`, `qcom_tzmem_alloc/free`, `qcom_tzmem_to_phys`, `qcom_tzmem_enable`, SHM Bridge helpers behind `CONFIG_QCOM_TZMEM_MODE_SHMBRIDGE`.
- Dependencies/integration: built on coherent DMA allocations, `gen_pool`, a global radix tree mapping virtual allocations to pool/chunk metadata, and optionally SCM SHM Bridge calls.
- Behavior: pools can be static, multiplicative-growth, or on-demand. Each area is DMA-coherent and optionally registered as an SHM Bridge region. Allocations are page-aligned and tracked globally so callers can recover physical addresses later.
- Risks: `qcom_tzmem_dev` is global and single-instance; `qcom_tzmem_to_phys()` linearly scans tracked chunks; freeing a pool with live chunks only warns. SHM Bridge mode has an explicit machine blacklist, so allocator semantics vary by config and platform.
- Study notes: this allocator is not generic kernel memory; it encodes TrustZone sharing constraints and is tightly coupled to the SCM driver lifecycle.

## `sources/bpf-next/drivers/firmware/qcom/qcom_tzmem.h`
- Purpose: tiny private header exposing only `qcom_tzmem_enable()` to sibling implementation files.
- Integration role: keeps most allocator internals out of generic firmware-facing headers; public API likely lives in the external include path referenced by other C files.
- Study notes: this file matters mostly as a visibility boundary, not for logic.

## `sources/bpf-next/drivers/firmware/qemu_fw_cfg.c`
- Purpose: exposes QEMU `fw_cfg` firmware configuration entries in sysfs and optionally supports command-line-instantiated fw_cfg devices and DMA writes for vmcoreinfo.
- Important symbols: I/O globals (`fw_cfg_reg_ctrl/data/dma`), `fw_cfg_read_blob()`, `fw_cfg_write_blob()`, `fw_cfg_do_platform_probe()`, sysfs entry machinery (`fw_cfg_sysfs_entry`, `fw_cfg_register_file()`, `fw_cfg_build_symlink()`), command-line parser under `CONFIG_FW_CFG_SYSFS_CMDLINE`.
- Dependencies/integration: platform driver with OF/ACPI match, optional ACPI global lock, sysfs kobjects/ksets, VMCOREINFO/DMA support, and firmware top-level kobject under `/sys/firmware/qemu_fw_cfg`.
- Behavior: maps IO/MMIO window, validates `"QEMU"` signature, reads file directory entry `FW_CFG_FILE_DIR`, creates `/by_key/<select>` kobjects with metadata plus `raw` bin attribute, and best-effort `/by_name/...` symlink tree.
- Risks: heavy global state means only one device is supported. The path-building logic tolerates malformed names but may trigger sysfs warnings on collisions. DMA support assumes physical addressing without IOMMU protection and only exists when revision flags and register mapping allow it.
- Study notes: the file is half transport/probing and half sysfs object management; the latter is the larger maintenance surface.

## `sources/bpf-next/drivers/firmware/raspberrypi.c`
- Purpose: Raspberry Pi firmware property-channel driver over mailbox, plus discovery of companion hwmon/clock devices.
- Important symbols: `struct rpi_firmware`, synchronous transaction path `rpi_firmware_transaction()`, exported helpers `rpi_firmware_property_list()` and `rpi_firmware_property()`, lifetime APIs `rpi_firmware_get()/put()`.
- Dependencies/integration: mailbox framework, DMA-coherent buffers for mailbox payloads, DT lookup by `"raspberrypi,bcm2835-firmware"`, and consumer-facing exported symbols in `soc/bcm2835/raspberrypi-firmware.h`.
- Behavior: constructs a firmware packet with header and trailing end tag, sends it on mailbox channel 8, waits up to one second, copies results back, and optionally registers `raspberrypi-hwmon` and `raspberrypi-clk` platform devices.
- Risks: transactions serialize through a global mutex; payloads are allocated with `GFP_ATOMIC` in `property_list()`. Timeout handling only warns once. Global `rpi_hwmon`/`rpi_clk` pointers imply single-instance assumptions.
- Study notes: this is a simple synchronous RPC wrapper; the exported get/put interface is the main reuse point for other drivers.

## `sources/bpf-next/drivers/firmware/samsung/Kconfig`
- Purpose: enables the Samsung Exynos ACPM mailbox protocol driver.
- Important option: `EXYNOS_ACPM_PROTOCOL`, gated by `ARCH_EXYNOS || COMPILE_TEST` and `MAILBOX`.
- Integration role: this is the feature gate for the ACPM transport plus its PMIC/DVFS helper objects.
- Study notes: no finer-grained suboptions are visible here; ACPM feature surface is all-or-nothing in this subset.

## `sources/bpf-next/drivers/firmware/samsung/Makefile`
- Purpose: build composition for ACPM protocol support.
- Important mapping: `acpm-protocol.o` aggregates `exynos-acpm.o`, `exynos-acpm-pmic.o`, and `exynos-acpm-dvfs.o`.
- Integration role: transport/core plus PMIC and DVFS helpers are built as one module/object, matching the single Kconfig switch.

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm-dvfs.c`
- Purpose: ACPM DVFS helper layer for set/get clock rate requests over ACPM mailbox transport.
- Important symbols: bitfields `ACPM_DVFS_ID`, `ACPM_DVFS_REQ_TYPE`; helpers `acpm_dvfs_init_set_rate_cmd()`, `acpm_dvfs_init_get_rate_cmd()`, public `acpm_dvfs_set_rate()` / `acpm_dvfs_get_rate()`.
- Dependencies/integration: builds `struct acpm_xfer` messages and delegates to `acpm_do_xfer()` from the ACPM core; rates are encoded in kHz (`HZ_PER_KHZ` conversions).
- Risks: protocol format is implicit in magic word positions (`cmd[0..3]`); `get_rate` returns `0` on transport failure, which can collapse error vs valid zero-rate semantics.
- Study notes: short file; the only real logic is command packing and unit conversion.

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm-dvfs.h`
- Purpose: internal prototypes for ACPM DVFS helpers.
- Important API: `acpm_dvfs_set_rate()` and `acpm_dvfs_get_rate()`.
- Integration role: consumed by `exynos-acpm.c` to populate the exported ACPM ops table.

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm-pmic.c`
- Purpose: ACPM PMIC helper layer for register read/write/update and bulk operations.
- Important symbols: bitfields for channel/type/register and return/mask/value/function fields; `enum exynos_acpm_pmic_func`; helpers for command init; public ops `acpm_pmic_read_reg`, `bulk_read`, `write_reg`, `bulk_write`, `update_reg`.
- Dependencies/integration: uses shared `acpm_do_xfer()` transport and interprets returned status via `acpm_pmic_to_linux_err()`.
- Behavior: commands are 4-word packets, with bulk transfers packing up to 8 bytes across `cmd[2]` and `cmd[3]`.
- Risks: fixed `ACPM_PMIC_BULK_MAX_COUNT` and positional packing make this protocol brittle to firmware changes; Linux error mapping is sparse and unknown firmware statuses become `-EIO`.
- Study notes: bulk packing helpers (`acpm_pmic_set_bulk/get_bulk`) are the main protocol detail to remember.

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm-pmic.h`
- Purpose: internal prototypes for ACPM PMIC helpers.
- Important API: read/write/update plus bulk read/write functions parameterized by ACPM channel, PMIC type/register/channel, and data buffers.
- Integration role: wired into ACPM core ops setup in `exynos-acpm.c`.

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm.c`
- Purpose: main Samsung Exynos ACPM mailbox protocol driver, handling shared-memory queue discovery, request/response sequencing, and consumer handle export.
- Important symbols: shared-memory descriptors `struct acpm_shmem` / `acpm_chan_shmem`, runtime structures `acpm_chan`, `acpm_info`, sequence handling bitmap `bitmap_seqnum`, transport `acpm_do_xfer()`, consumer getter `devm_acpm_get_by_node()`, probe `acpm_probe()`.
- Dependencies/integration: depends on SRAM/shared memory described by DT `shmem`, Exynos mailbox API, platform child population, and the helper layers for DVFS/PMIC ops. Also registers a platform device for ACPM clocks named from match data.
- Behavior: probe maps SRAM, reads channel metadata from a fixed/initdata offset, requests mailbox channels, allocates per-seqnum RX staging buffers, and exposes function pointers via `acpm->handle.ops`. Runtime TX assigns unique 6-bit sequence numbers and polls RX queues until the matching response is drained or timed out.
- Risks: only polling completion is supported; interrupt-mode channels return `-EOPNOTSUPP`. Queue management is subtle: sequence reuse, RX draining, and saved out-of-order responses all depend on correct firmware semantics. `mbox_request_channel(cl, 0)` is used for every ACPM channel instance, so mailbox side indexing assumptions are external.
- Study notes: the queue model is the heart of the file. Read `acpm_prepare_xfer()`, `acpm_get_rx()`, and `acpm_wait_for_queue_slots()` together.

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm.h`
- Purpose: internal ACPM transport header.
- Important symbols: `struct acpm_xfer` describing TX/RX buffers and ACPM channel ID, plus `acpm_do_xfer()`.
- Integration role: common contract used by PMIC/DVFS helper files to talk to the ACPM core transport.

## `sources/bpf-next/drivers/firmware/smccc/Kconfig`
- Purpose: Kconfig controls for generic Arm SMCCC support, discovery, and optional SOC_ID sysfs exposure.
- Important options: `HAVE_ARM_SMCCC`, `HAVE_ARM_SMCCC_DISCOVERY`, `ARM_SMCCC_SOC_ID`.
- Dependencies: discovery depends on `ARM_PSCI_FW`; SOC_ID selects `SOC_BUS`.
- Integration role: these settings gate the generic SMCCC runtime in `smccc.c`, KVM hypervisor feature discovery, and SoC identification via firmware.

## `sources/bpf-next/drivers/firmware/smccc/Makefile`
- Purpose: build wiring for generic SMCCC support.
- Important mapping: `smccc.o` and `kvm_guest.o` under discovery; `soc_id.o` when `ARM_SMCCC_SOC_ID` is enabled.
- Integration role: shows the split between base runtime, KVM-hypervisor discovery, and optional sysfs SoC registration.

## `sources/bpf-next/drivers/firmware/smccc/kvm_guest.c`
- Purpose: discovers KVM hypervisor SMCCC vendor services and optionally target CPU implementation metadata.
- Important symbols: bitmap `__kvm_arm_hyp_services`, `kvm_init_hyp_services()`, `kvm_arm_hyp_service_available()`, ARM64-only `kvm_arm_target_impl_cpu_init()`.
- Dependencies/integration: uses SMCCC vendor hypervisor UUID/calls, PSCI version encoding macros for version parsing, and arch hooks `kvm_arch_init_hyp_services()` / `cpu_errata_set_target_impl()`.
- Behavior: if hypervisor UUID matches KVM, queries feature bitmap, publishes it, and on ARM64 optionally allocates per-target CPU implementation descriptors from memblock based on vendor-discovered counts/records.
- Risks: feature discovery is early-init and immutable; ARM64 target CPU path trusts firmware counts and record format, though it does validate version major and success returns.
- Study notes: this is guest-side discovery only; it does not implement the services themselves.

## `sources/bpf-next/drivers/firmware/smccc/smccc.c`
- Purpose: generic SMCCC runtime state: negotiated version/conduit, TRNG availability, SOC_ID discovery, hypervisor UUID checks, and child device creation.
- Important symbols: globals `smccc_version`, `smccc_conduit`, `smccc_trng_available`, `smccc_soc_id_version/revision`; `arm_smccc_version_init()`, `arm_smccc_1_1_get_conduit()`, `arm_smccc_get_version()`, `arm_smccc_hypervisor_has_uuid()`.
- Dependencies/integration: initialized from PSCI (`psci_init_smccc()` in this subset); uses architecture TRNG probe and optionally registers a `smccc_trng` platform device.
- Behavior: once SMCCC version/conduit are known, probes TRNG and `ARCH_SOC_ID` support for SMCCC >= 1.2, caching results for later consumers.
- Risks: global singleton state assumes one system-wide SMCCC context; `arm_smccc_hypervisor_has_uuid()` depends on working 1.1-style invoke support.
- Study notes: this file is small but central because PSCI and SOC_ID code depend on the cached version/conduit.

## `sources/bpf-next/drivers/firmware/smccc/soc_id.c`
- Purpose: registers a `soc_bus` device describing firmware-reported SoC ID and revision via SMCCC `ARCH_SOC_ID`.
- Important symbols: JEP106 parsing macros, ARM64 helper `smccc_soc_name_init()` fetching optional name string from SMCCC 1.6-style extended response, module init/exit `smccc_soc_init()/smccc_soc_exit()`.
- Dependencies/integration: consumes cached values from `smccc.c`, registers `struct soc_device`, and formats family/soc_id/revision strings for sysfs.
- Behavior: only runs when SMCCC >= 1.2 and `ARCH_SOC_ID` is implemented; on ARM64 it also tries to fetch a human-readable SoC name across registers `a1..a17`.
- Risks: name parsing depends on correct NUL termination/padding from firmware; invalid version/revision returns abort init. Static string buffers are fixed-size and formatted once at init.
- Study notes: useful as a consumer example of the generic SMCCC discovery state established earlier by PSCI/SMCCC init.
