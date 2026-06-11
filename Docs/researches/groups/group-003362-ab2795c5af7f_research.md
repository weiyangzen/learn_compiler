## `sources/bpf-next/drivers/tee/qcomtee/qcomtee_object.h`
- Purpose: public object model for Qualcomm TEE object IPC. It defines object kinds, argument encoding, invoke context state, callback-object ops, refcount helpers, and iterator macros used by the rest of `qcomtee`.
- Important symbols: `enum qcomtee_object_type`, `enum qcomtee_arg_type`, `QCOMTEE_ARGS_PER_TYPE`, `QCOMTEE_ARGS_MAX`, `struct qcomtee_arg`, `struct qcomtee_object_invoke_ctx`, `struct qcomtee_object_operations`, `struct qcomtee_object`, `qcomtee_object_do_invoke()`, `qcomtee_object_user_init()`, `qcomtee_object_get()/put()`.
- Dependencies/integration: depends on generic TEE types such as `struct tee_context` and `struct tee_shm`; this header is the contract between QTEE transport/marshalling code, callback-object hosting in the kernel, and userspace-supplicant object bridging.
- Risks/study notes: argument arrays are sentinel-terminated with `QCOMTEE_ARG_TYPE_INV`, so malformed arrays can overrun scans; ownership rules are subtle, especially for callback (`CB`) input/output objects and async notification paths; `NULL_QCOMTEE_OBJECT` is encoded as literal `0`, so null-object handling is explicit rather than implicit.

## `sources/bpf-next/drivers/tee/qcomtee/shm.c`
- Purpose: allocates per-invocation inbound/outbound message buffers for QCOMTEE and supplies a dynamic `tee_shm_pool` implementation backed by Qualcomm TZ memory bridge registration.
- Important symbols: `MAX_OUTBOUND_BUFFER_SIZE`=`4 KiB`, `MAX_INBOUND_BUFFER_SIZE`=`4 MiB`, `qcomtee_msg_buffers_alloc()/free()`, `qcomtee_shm_register()/unregister()`, `pool_ops`, `qcomtee_shm_pool_alloc()`.
- Dependencies/integration: uses `tee_shm_alloc_priv_buf()`, `tee_dyn_shm_alloc_helper()`, and Qualcomm-specific `qcom_tzmem_shm_bridge_create/delete()`; buffer sizing depends on QCOMTEE message layout helpers such as `qcomtee_msg_buffer_args()` and alignment helper `qcomtee_msg_offset_align()`.
- Risks/study notes: inbound sizing is bounded but entirely argument-driven, so large IB/OB sets fail with `-EINVAL`; outbound callback buffer is hard-capped at 4 KiB; both buffers are zeroed because QTEE assumes unused bytes are zero.

## `sources/bpf-next/drivers/tee/qcomtee/user_obj.c`
- Purpose: implements “user objects” backed by a userspace supplicant, including request queueing, request selection/submission, and conversion between QCOMTEE object args and generic TEE ioctl params.
- Important symbols: `struct qcomtee_user_object`, `struct qcomtee_ureq`, request states `QCOMTEE_REQ_*`, `ureq_enqueue()/dequeue()/select()`, `qcomtee_user_object_dispatch()`, `qcomtee_user_object_notify()`, `qcomtee_user_param_to_object()/from_object()`, `qcomtee_user_object_select()/submit()`.
- Dependencies/integration: hangs off per-context `qcomtee_context_data` request lists/IDR and completion objects; bridges callback-object dispatch into `TEE_IOC_SUPPL_RECV` / `TEE_IOC_SUPPL_SEND`; relies on helper conversions like `qcomtee_objref_from_arg()` and `qcomtee_objref_to_arg()`.
- Risks/study notes: request lifetime is intentionally tricky because invoking threads and supplicants may die independently; `empty_ureq` keeps request IDs reserved after mid-flight aborts; argument order for OB/OO responses must match QTEE’s transport expectations exactly; release notifications are best-effort and silently dropped if queueing fails.

## `sources/bpf-next/drivers/tee/tee_core.c`
- Purpose: core TEE subsystem char-device, ioctl marshalling layer, device/context lifetime management, client UUID generation, and the `tee` bus for in-kernel client drivers.
- Important symbols: `teedev_open()/close_context()`, `teedev_ctx_get()/put()`, `tee_session_calc_client_uuid()`, ioctl handlers for `TEE_IOC_*`, `tee_device_alloc()/register()/unregister()`, `tee_client_open_context()` and related client APIs, `tee_bus_type`.
- Dependencies/integration: all concrete TEE drivers plug in through `struct tee_desc` ops; user ABI conversion centers on `struct tee_ioctl_*`, `struct tee_param`, shared-memory ID lookup, and optional supplicant ops; creates `/dev/tee*` and `/dev/teepriv*`.
- Risks/study notes: correctness depends on careful unwind of shared-memory refs and session handles on every ioctl error path; login handling explicitly blocks kernel-only login methods from userspace; the file contains three similar invoke paths (`open_session`, `invoke`, `object_invoke`) with near-duplicate marshalling logic, so ABI changes need synchronized edits.

## `sources/bpf-next/drivers/tee/tee_heap.c`
- Purpose: integrates TEE-protected memory pools with DMA-BUF heaps and also provides a static protected-memory pool implementation.
- Important symbols: `struct tee_dma_heap`, `tee_dma_heap_alloc()`, `tee_device_register_dma_heap()`, `tee_device_put_all_dma_heaps()`, `tee_heap_update_from_dma_buf()`, `tee_protmem_static_pool_alloc()`, `protmem_pool_ops_static`.
- Dependencies/integration: conditional on `CONFIG_TEE_DMABUF_HEAPS`; sits between generic DMA-heap/DMA-BUF APIs and TEE protected-memory pool ops (`alloc/free/update_shm/destroy_pool`); used by `tee_shm_register_fd()` to turn DMA-BUF-backed memory into `tee_shm`.
- Risks/study notes: lifetime is shared across `tee_device`, heap registration, DMA-BUF exports, and per-buffer attachments, so the `kref`/mutex/shutdown logic is central; heap names are ABI-like strings (`protected,secure-video`, etc.); static pools assume page-aligned, valid PFNs and translate pool offsets directly into physical addresses.

## `sources/bpf-next/drivers/tee/tee_private.h`
- Purpose: small internal header for shared-memory internals not exposed in the public TEE API.
- Important symbols: `struct tee_shm_dmabuf_ref`, `tee_shm_get_fd()`, `tee_shm_alloc_user_buf()`, `tee_shm_register_user_buf()`, `tee_heap_update_from_dma_buf()`.
- Dependencies/integration: included by core SHM/pool/heap implementations; the `tee_shm_dmabuf_ref` wrapper is the private shape used when a `tee_shm` represents a registered DMA-BUF fd.
- Risks/study notes: this file is intentionally minimal, so most behavior is defined by its consumers; changes here ripple into both generic TEE SHM code and protected-memory heap support.

## `sources/bpf-next/drivers/tee/tee_shm.c`
- Purpose: central shared-memory implementation for the TEE subsystem, covering pool-backed buffers, registered userspace/kernel buffers, DMA memory, DMA-BUF registration, fd export, mmap, and refcounted lifetime.
- Important symbols: `tee_shm_alloc_user_buf()`, `tee_shm_alloc_kernel_buf()`, `tee_shm_alloc_priv_buf()`, `tee_shm_alloc_dma_mem()`, `tee_shm_register_user_buf()`, `tee_shm_register_kernel_buf()`, `tee_shm_register_fd()`, `tee_dyn_shm_alloc_helper()/free_helper()`, `tee_shm_get_from_id()`, `tee_shm_put()`.
- Dependencies/integration: relies on `tee_device` IDR and mutex for handle tracking, pool ops for actual allocation/registration, anon inode fds for userspace handles, and optional DMA-heap integration through `tee_heap_update_from_dma_buf()`.
- Risks/study notes: multiple SHM modes (`POOL`, `DYNAMIC`, `DMA_BUF`, `DMA_MEM`, `USER_MAPPED`, `PRIV`) share one release path, so flag correctness is critical; `tee_shm_put()` removes IDR entries before final release to avoid refcount resurrection; mmap deliberately rejects user-registered and DMA-BUF-backed SHM.

## `sources/bpf-next/drivers/tee/tee_shm_pool.c`
- Purpose: generic reserved-memory-backed `tee_shm_pool` using `gen_pool`.
- Important symbols: `pool_op_gen_alloc()/free()/destroy_pool()`, `tee_shm_pool_alloc_res_mem()`.
- Dependencies/integration: used by TEE drivers that have a pre-reserved physically contiguous shared-memory area; integrates with generic `tee_shm` allocation helpers via `struct tee_shm_pool_ops`.
- Risks/study notes: allocation rounds size up to the chosen alignment/min alloc order and clears `TEE_SHM_DYNAMIC`, so callers must trust `shm->size`, not the original request; reserved region must be page-aligned in both virtual and physical address space.

## `sources/bpf-next/drivers/tee/tstee/Kconfig`
- Purpose: Kconfig entry for the Arm Trusted Services TEE client driver.
- Important symbols/config: `CONFIG_ARM_TSTEE`, `tristate`, dependency on `ARM_FFA_TRANSPORT`.
- Dependencies/integration: enables the `tstee` driver only when FF-A transport support exists; help text frames it as a userspace-facing wrapper around Trusted Services secure partitions.
- Risks/study notes: this is a thin build gate, but it encodes an architectural dependency: no FF-A transport, no Trusted Services TEE access.

## `sources/bpf-next/drivers/tee/tstee/Makefile`
- Purpose: build glue for the `tstee` driver.
- Important symbols/config: `arm-tstee-objs := core.o`, `obj-$(CONFIG_ARM_TSTEE) = arm-tstee.o`.
- Dependencies/integration: one-object module; all runtime behavior lives in `core.c`.
- Risks/study notes: no conditional subobjects here, so protocol, pool, and probe logic are all concentrated in a single compilation unit.

## `sources/bpf-next/drivers/tee/tstee/core.c`
- Purpose: Arm Trusted Services TEE driver over FF-A direct messaging, with session tracking, service discovery, invoke path, FF-A shared-memory handoff, and registration as a generic TEE device.
- Important symbols: FF-A direct arg helpers, `tstee_open()/release()`, `tstee_open_session()/close_session()`, `tstee_invoke_func()`, `tstee_shm_register()/unregister()`, `tstee_check_rpc_compatible()`, `tstee_probe()/remove()`, `tstee_ops`, `tstee_desc`.
- Dependencies/integration: depends on FF-A device ops (`sync_send_receive`, `memory_share`, `memory_reclaim`), generic TEE core registration, a dynamic SHM pool built on `tee_dyn_shm_alloc_helper()`, and the ABI constants in `tstee_private.h`.
- Risks/study notes: invoke ABI is narrow and implicit here: `param[0].u.value.a/b` are treated as `shm_id` and request length with no local attr/arity validation; service compatibility is gated only by protocol version check; the driver implements pool-backed sharing but does not advertise generic `shm_register` ops in `tstee_ops`, so only the paths wired through its internal pool are obviously supported from this file.

## `sources/bpf-next/drivers/tee/tstee/tstee_private.h`
- Purpose: private ABI/constants header for the Trusted Services RPC protocol carried over FF-A.
- Important symbols: `TS_RPC_UUID`, `TS_RPC_PROTOCOL_VERSION`, control-register packing macros, management opcodes (`GET_VERSION`, `RETRIEVE_MEM`, `RELINQ_MEM`, `SERVICE_INFO`), service call field indexes, `struct tstee`, `struct ts_session`, `struct ts_context_data`.
- Dependencies/integration: consumed entirely by `tstee/core.c`; the header maps the 5 FF-A direct-message argument slots to TS RPC protocol fields and embeds a docs URL for the ABI.
- Risks/study notes: these indexes and bitfield macros are effectively wire-format definitions; protocol version is hardcoded to `1`, so future TS RPC revisions will require explicit negotiation updates.

## `sources/bpf-next/drivers/thermal/Kconfig`
- Purpose: top-level thermal subsystem configuration, covering framework core, governors, hwmon/OF support, test/debug features, and a large set of platform drivers.
- Important symbols/config: `THERMAL`, governor choice via `THERMAL_DEFAULT_GOV_*`, framework features like `THERMAL_NETLINK`, `THERMAL_HWMON`, `THERMAL_OF`, cooling integrations like `CPU_FREQ_THERMAL`, `CPU_IDLE_THERMAL`, `DEVFREQ_THERMAL`.
- Dependencies/integration: this file is the build-time feature matrix for the entire thermal tree, including submenus for vendor families and conditional inclusion of child `Kconfig` files.
- Risks/study notes: defaults matter a lot here, especially default governor and hwmon exposure; several options are security/operationally sensitive (`THERMAL_EMULATION`, debugfs/testing); driver behavior elsewhere often assumes corresponding framework options are enabled.

## `sources/bpf-next/drivers/thermal/Makefile`
- Purpose: build composition for thermal core, governors, cooling devices, and platform-driver subdirectories.
- Important symbols/config: `thermal_sys-y`, conditional object lists for netlink/debugfs/hwmon/OF/governors/cooling drivers, and `obj-y` / `obj-$()` entries for vendor directories and standalone drivers.
- Dependencies/integration: ties Kconfig symbols to concrete object files; `thermal_sys.o` is built from multiple core units, while many platform families are always descended into via `obj-y`.
- Risks/study notes: conditional linkage here determines what framework callbacks are actually present at runtime; `CFLAGS_thermal_core.o` and `CFLAGS_gov_power_allocator.o` inject local include paths that matter for private thermal headers.

## `sources/bpf-next/drivers/thermal/airoha_thermal.c`
- Purpose: Airoha EN7581 thermal driver that reads an ADC-backed diode sensor, translates raw values into temperatures, programs monitor thresholds, and handles threshold interrupts.
- Important symbols: large EN7581 register map, conversion macros `TEMP_TO_RAW` / `RAW_TO_TEMP`, `struct airoha_thermal_priv`, `airoha_thermal_get_temp()`, `airoha_thermal_set_trips()`, `airoha_thermal_irq()`, setup helpers for ADC calibration and monitor programming.
- Dependencies/integration: uses a syscon regmap for SCU-side ADC muxing plus MMIO for thermal-monitor registers; registers as an OF thermal-zone sensor and triggers thermal core updates from IRQs.
- Risks/study notes: two suspicious code points are visible: `airoha_thermal_set_trips()` clamps `low` using `high` as input, and `airoha_thermal_setup_monitor()` writes `EN7581_FILT_INTERVAL` twice where the second field appears intended for `EN7581_SEN_INTERVAL`; calibration falls back to an uncalibrated mode if EFUSE data is absent.

## `sources/bpf-next/drivers/thermal/amlogic_thermal.c`
- Purpose: Amlogic G12/A1 thermal sensor driver with SoC-specific calibration constants and efuse-derived trim handling.
- Important symbols: calibration structs `amlogic_thermal_soc_calib_data` / `amlogic_thermal_data`, conversion routine `amlogic_thermal_code_to_millicelsius()`, `amlogic_thermal_initialize()/enable()/disable()`, DT match table for CPU/DDR variants.
- Dependencies/integration: depends on MMIO regmap, secure AO syscon for trim data, a clock, and the OF thermal framework; enables hwmon exposure via `devm_thermal_add_hwmon_sysfs()`.
- Risks/study notes: this driver only exposes temperature reads, not hardware trip programming or IRQ handling; calibration validity is mandatory and probe fails if efuse version bits do not indicate supported trim data; the temperature formula in the file header is the key study anchor.

## `sources/bpf-next/drivers/thermal/armada_thermal.c`
- Purpose: multi-generation Marvell Armada thermal driver supporting legacy single-sensor devices and newer syscon-based multi-channel sensors with optional overheat IRQ handling.
- Important symbols: `struct armada_thermal_data` per-SoC descriptors, SoC init functions (`armadaxp_init`, `armada380_init`, etc.), channel switching via `armada_select_channel()`, temperature conversion in `armada_read_sensor()`, overheat interrupt configuration and threaded handler.
- Dependencies/integration: integrates with syscon/regmap, OF thermal zones, optional critical-trip-based IRQ support, and legacy non-syscon DT bindings; one descriptor table drives formulas, register offsets, validity bits, and interrupt registers.
- Risks/study notes: this file has substantial binding-compatibility complexity; on multi-channel hardware only the first thermal zone with a critical trip becomes the hardware overheat interrupt source, so other critical trips are ignored by the IRQ path; channel switching is serialized and validity-polled because the hardware has measurable source-switch latency.

## `sources/bpf-next/drivers/thermal/broadcom/Kconfig`
- Purpose: Kconfig menu for Broadcom thermal drivers.
- Important symbols/config: `BCM2711_THERMAL`, `BCM2835_THERMAL`, `BRCMSTB_THERMAL`, `BCM_NS_THERMAL`, `BCM_SR_THERMAL`, with architecture and framework dependencies.
- Dependencies/integration: each symbol maps to one of the Broadcom driver sources in the sibling directory; some require `THERMAL_OF`, some `MFD_SYSCON`, some only basic platform support.
- Risks/study notes: defaults differ by platform family (`default y` or `default ARCH_*` for some symbols), so build enablement may vary across Broadcom targets without explicit user selection.

## `sources/bpf-next/drivers/thermal/broadcom/Makefile`
- Purpose: build glue for Broadcom thermal drivers.
- Important symbols/config: one object per config symbol, mapping directly to `bcm2711_thermal.o`, `bcm2835_thermal.o`, `brcmstb_thermal.o`, `ns-thermal.o`, `sr-thermal.o`.
- Dependencies/integration: mirrors the Kconfig entries one-to-one.
- Risks/study notes: no shared local library object, so each driver is independent and pulls common helpers only from parent thermal headers.

## `sources/bpf-next/drivers/thermal/broadcom/bcm2711_thermal.c`
- Purpose: Broadcom BCM2711 AVS RO temperature reader using syscon regmap and thermal-zone slope/offset properties.
- Important symbols: `AVS_RO_TEMP_STATUS`, validity/data masks, `struct bcm2711_thermal_priv`, `bcm2711_get_temp()`, OF match for `"brcm,bcm2711-thermal"`.
- Dependencies/integration: parent node must be a syscon; the driver registers one OF thermal zone and then exposes hwmon via `thermal_add_hwmon_sysfs()`.
- Risks/study notes: conversion is deliberately simple (`temp = slope * code + offset`) and depends on DT calibration data; probe assumes the parent of the device node is the right syscon provider.

## `sources/bpf-next/drivers/thermal/broadcom/bcm2835_thermal.c`
- Purpose: Raspberry Pi/Broadcom BCM2835-family thermal driver, normally reading firmware-configured hardware but able to program the block if disabled.
- Important symbols: TSENS control/status registers, `bcm2835_thermal_adc2temp()/temp2adc()`, `bcm2835_thermal_get_temp()`, optional debugfs register dump, OF matches for BCM2835/2836/2837.
- Dependencies/integration: needs an MMIO region and enabled clock, registers as an OF thermal zone, and explicitly adds hwmon sysfs; debugfs is used for raw register inspection.
- Risks/study notes: hardware initialization path only uses the critical trip temperature when the block was previously disabled, so broader trip support is not configured here; clock-rate warnings are advisory rather than fatal; debugfs teardown is manual in `.remove()`.

## `sources/bpf-next/drivers/thermal/broadcom/brcmstb_thermal.c`
- Purpose: Broadcom STB AVS TMON driver with temperature reads plus optional low/high threshold interrupt handling on supported variants.
- Important symbols: AVS TMON registers, trip metadata table `avs_tmon_trips[]`, conversion helpers `avs_tmon_code_to_temp()/temp_to_code()`, `brcmstb_get_temp()`, `brcmstb_set_trips()`, IRQ thread `brcmstb_tmon_irq_thread()`, process-node parameter tables for 8nm/16nm/28nm.
- Dependencies/integration: OF thermal-zone sensor; some compatibles expose only `.get_temp`, while the 28nm path wires `.set_trips` for low/high temperature interrupt use.
- Risks/study notes: interrupt handling disables whichever edge fired until thermal core reprograms trips; the interrupt path reports the latched interrupt temperature rather than a fresh sample, which is intentional; conversion clamps to non-negative temperatures in `brcmstb_get_temp()`.

## `sources/bpf-next/drivers/thermal/broadcom/ns-thermal.c`
- Purpose: minimal Northstar thermal reader for Broadcom iProc systems.
- Important symbols: `PVTMON_CONTROL0`, `PVTMON_STATUS`, mode-selection bits, `ns_thermal_get_temp()`.
- Dependencies/integration: maps the device tree MMIO resource with `of_iomap()`, registers a single OF thermal zone, and uses thermal-zone slope/offset calibration for raw-code conversion.
- Risks/study notes: no explicit sample-validity handling is visible; resource management is partly manual (`of_iomap()` / `iounmap()` rather than devm); every temperature read also ensures the monitor is in temperature mode.

## `sources/bpf-next/drivers/thermal/broadcom/sr-thermal.c`
- Purpose: Stingray multi-sensor thermal driver reading fixed temperature registers for up to six TMONs.
- Important symbols: `SR_TMON_TEMP_BASE(id)`, `SR_TMON_MAX_LIST`, `struct sr_tmon`, `struct sr_thermal`, `sr_get_temp()`, `brcm,tmon-mask` property parsing.
- Dependencies/integration: uses a memory resource mapped with `devm_memremap()`, then registers one OF thermal zone per enabled TMON bit.
- Risks/study notes: temperatures are read directly with no calibration or validity checks in this file; probe clears each enabled temperature register to zero before use, implying a hardware contract not explained here; `crit_temp` and `max_crit_temp` fields are present but unused in the visible code.

## `sources/bpf-next/drivers/thermal/cpufreq_cooling.c`
- Purpose: generic CPU-frequency-based cooling device that maps thermal cooling states to cpufreq limits, optionally with Energy Model power accounting for `power_allocator`.
- Important symbols: `struct cpufreq_cooling_device`, `cpufreq_get_max_state()/get_cur_state()/set_cur_state()`, `__cpufreq_cooling_register()`, `of_cpufreq_cooling_register()`, `freq_qos_request`, and the power helpers guarded by `CONFIG_THERMAL_GOV_POWER_ALLOCATOR`.
- Dependencies/integration: ties thermal cooling devices to cpufreq policies, freq QoS constraints, optionally Energy Model perf domains, and CPU idle/load statistics; OF registration requires a CPU node with `#cooling-cells`.
- Risks/study notes: power estimation is heuristic and based on recent load rather than true unconstrained demand; the non-EM fallback requires a sorted frequency table and rejects unsorted policies; load tracking differs sharply between SMP and !SMP builds.

## `sources/bpf-next/drivers/thermal/cpuidle_cooling.c`
- Purpose: cooling device built on idle injection, representing thermal state as a 0..100% injected-idle ratio.
- Important symbols: `struct cpuidle_cooling_device`, `cpuidle_cooling_runtime()`, `cpuidle_cooling_get_*_state()`, `cpuidle_cooling_set_cur_state()`, `__cpuidle_cooling_register()`, `cpuidle_cooling_register()`.
- Dependencies/integration: depends on `idle_inject`, a cpuidle driver `cpumask`, and child DT nodes named `thermal-idle`; registers cooling devices through `thermal_of_cooling_device_register()`.
- Risks/study notes: runtime is derived from a fixed idle duration and the requested ratio, so behavior is quantized by that base duration; the registration loop stops on first failure, which can leave later CPUs without cooling devices; no unregister companion is visible in this file.

## `sources/bpf-next/drivers/thermal/da9062-thermal.c`
- Purpose: PMIC junction-temperature driver for DA9062/DA9061 that converts a one-shot overtemperature IRQ into periodic thermal polling until the condition clears.
- Important symbols: polling bounds/defaults, `struct da9062_thermal`, delayed work `da9062_thermal_poll_on()`, IRQ handler `da9062_thermal_irq_handler()`, one HOT trip at `125C`, `thermal_zone_device_register_with_trips()`.
- Dependencies/integration: depends on the DA9062 MFD core/regmap, a named platform IRQ `"THERMAL"`, workqueues, and the thermal core.
- Risks/study notes: exposed temperature is binary in practice here: `0` or `125000` mC, not a continuous sensor reading; `pp_tmp` is a global static, so probe-time DT override is shared across all instances; IRQ is disabled during the hot period and re-enabled only after polling observes recovery.

## `sources/bpf-next/drivers/thermal/db8500_thermal.c`
- Purpose: DB8500 thermal integration built around PRCMU hot/cold threshold interrupts, synthesizing an interpolated temperature because no direct temperature read API is available.
- Important symbols: `db8500_thermal_points[]`, `struct db8500_thermal_zone`, `db8500_thermal_update_config()`, low/high IRQ handlers, `db8500_thermal_get_temp()`.
- Dependencies/integration: depends on PRCMU APIs (`prcmu_config_hotmon`, `prcmu_start_temp_sense`, etc.), two named IRQs, and an OF thermal zone sensor.
- Risks/study notes: the reported temperature is intentionally fake/interpolated between threshold points, so consumers must not treat it as an exact measurement; thermal state advances only on IRQ boundary crossings; suspend/resume resets monitoring back to the lowest threshold band.
