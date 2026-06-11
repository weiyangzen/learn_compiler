## `sources/bpf-next/drivers/platform/x86/acerhdf.c`
- Purpose: legacy Acer/Gateway/Packard Bell thermal/fan platform driver; reads EC temperature registers and optionally takes fan control away from BIOS through the thermal framework.
- Key symbols/config: `bios_tbl[]` maps DMI vendor/product/BIOS prefixes to EC register layout and fan commands; module params `kernelmode`, `fanon`, `fanoff`, `interval`, `force_bios`, `force_product`; `trips[]` exposes one active trip plus a critical trip and forces `bang_bang` governor via `acerhdf_zone_params`.
- Dependencies/integration: uses DMI matching, ACPI EC `ec_read/ec_write`, a synthetic `platform_device`, `thermal_zone_device_register_with_trips()`, and a `thermal_cooling_device` named `acerhdf-fan`; init path is `check_hardware -> register_platform -> register_thermal`.
- Risks/study notes: hardware support is table-driven and aborts on unknown BIOS strings; manual EC writes are model-specific and potentially fragile; `acerhdf_check_param()` is called from custom `interval` param setter and mutates global trip thresholds at runtime; thermal registration error paths return `-EINVAL` on `IS_ERR()` without preserving the original PTR error.

## `sources/bpf-next/drivers/platform/x86/adv_swbutton.c`
- Purpose: simple ACPI software-button driver for Advantech hardware exposing one input key.
- Key symbols/config: HID `AHC0310`; ACPI notify events `0x85`/`0x86` map to `KEY_PROG1` press/release; per-device state is `struct adv_swbutton` with `input_dev` plus physical path buffer.
- Dependencies/integration: allocates an input device with `devm_input_allocate_device()`, installs an ACPI notify handler in probe, enables wakeup with `device_init_wakeup()`, and matches through `button_device_ids[]`.
- Risks/study notes: only one key and two notify values are supported; unsupported events are debug-only; remove path only unregisters the notify handler because devm handles input/device memory lifetime.

## `sources/bpf-next/drivers/platform/x86/amd/Kconfig`
- Purpose: top-level AMD x86 platform-driver menu wiring subdirectories and standalone features.
- Key symbols/config: includes `hsmp`, `pmf`, `pmc`, `hfi` sub-Kconfig files; defines `AMD_3D_VCACHE`, `AMD_WBRF`, and `AMD_ISP_PLATFORM`.
- Dependencies/integration: all entries are ACPI-gated except where submenus add more constraints; `AMD_ISP_PLATFORM` additionally depends on `I2C` and `X86_64`.
- Risks/study notes: this file only exposes build-time policy; behavior of features is elsewhere, but it establishes that several AMD drivers are intended to be optional modules.

## `sources/bpf-next/drivers/platform/x86/amd/Makefile`
- Purpose: build map for AMD platform drivers.
- Key symbols/config: `CONFIG_AMD_3D_VCACHE -> x3d_vcache.o`, `CONFIG_AMD_WBRF -> wbrf.o`, `CONFIG_AMD_ISP_PLATFORM -> amd_isp4.o`; subdirectories `pmc/`, `hsmp/`, `pmf/`, `hfi/`.
- Dependencies/integration: mirrors the Kconfig split and defines final object names/modules.
- Risks/study notes: useful when tracing which config symbol owns a given object or module name.

## `sources/bpf-next/drivers/platform/x86/amd/amd_isp4.c`
- Purpose: platform glue for AMD ISP4 camera systems that lack sufficient ACPI description; it synthesizes software nodes and instantiates the sensor I2C client.
- Key symbols/config: hardcoded support for OV05C10 (`AMDISP_OV05C10_HID`, addr `0x10`); `amd_isp4_nodes[]` builds a 10-node fwnode graph connecting ISP endpoint and sensor endpoint; `struct amdisp_platform_info` describes board info plus swnode set.
- Dependencies/integration: ACPI match data selects `ov05c10_platform_config`; `software_node_register_node_group()` creates fwnodes; an I2C bus notifier watches adapters named `AMDISP_I2C_ADAP_NAME` and calls `i2c_new_client_device()` when the ISP adapter appears.
- Risks/study notes: sensor support is currently single-model and index-sensitive (`src->swnodes[6]` assumed to be the camera node); adapter matching by string name is brittle; locking only protects one client instance, not broader graph lifetime.

## `sources/bpf-next/drivers/platform/x86/amd/hfi/Kconfig`
- Purpose: build-time gate for AMD heterogeneous-core hardware feedback support.
- Key symbols/config: `AMD_HFI` depends on `ACPI`, `CPU_SUP_AMD`, and `SCHED_MC_PRIO`.
- Dependencies/integration: explicitly tied to scheduler support for per-core priority/ITMT-like behavior.
- Risks/study notes: feature is bool-only here, so it is built-in rather than modular when enabled.

## `sources/bpf-next/drivers/platform/x86/amd/hfi/Makefile`
- Purpose: build rules for the AMD HFI driver.
- Key symbols/config: `CONFIG_AMD_HFI` builds `amd_hfi.o` from `hfi.o`.
- Dependencies/integration: single-source module/object.
- Risks/study notes: minimal, but confirms `hfi.c` is the sole implementation unit.

## `sources/bpf-next/drivers/platform/x86/amd/hfi/hfi.c`
- Purpose: AMD HFI runtime driver that parses a PCC/PCCT shared-memory ranking table, maps APIC IDs to CPUs, programs workload-class MSRs, and feeds scheduler priorities.
- Key symbols/config: `struct amd_shmem_info` describes firmware-shared ranking data; per-CPU `struct amd_hfi_cpuinfo` stores APIC ID, class count, IPCC scores, and perf/efficiency values; `AMD_HETERO_CPUID_27` is used to size class arrays; debugfs file `class_capabilities` dumps parsed classes.
- Dependencies/integration: depends on ACPI PCCT/PCC, CPPC-related headers, per-CPU storage, CPU hotplug (`cpuhp_setup_state`), scheduler hooks `sched_set_itmt_support()`/`sched_set_itmt_core_prio()`, and AMD feature bits `X86_FEATURE_AMD_HTR_CORES` plus `X86_FEATURE_AMD_WORKLOAD_CLASS`.
- Risks/study notes: metadata parsing is dense and index math in `amd_hfi_fill_metadata()` is the main area to scrutinize; driver registers a synthetic `platform_device` in init before the platform driver; cleanup only removes debugfs, so hotplug state lifetime is worth checking elsewhere; failure conditions often abort before partial state rollback beyond devm-managed allocations.

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/Kconfig`
- Purpose: config menu for AMD HSMP common code plus ACPI and legacy platform transports.
- Key symbols/config: hidden core symbol `AMD_HSMP`; selectable frontends `AMD_HSMP_ACPI` and `AMD_HSMP_PLAT`, both `select AMD_HSMP`; ACPI frontend depends on `ACPI`.
- Dependencies/integration: separates transport/probing strategy from the shared HSMP mailbox logic.
- Risks/study notes: both frontends can be enabled, so common code must tolerate either path controlling global state.

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/Makefile`
- Purpose: build layout for HSMP shared code, hwmon extension, and the two transport frontends.
- Key symbols/config: `hsmp_common.o` from `hsmp.o` plus optional `hwmon.o`; `AMD_HSMP_PLAT -> amd_hsmp.o` from `plat.o`; `AMD_HSMP_ACPI -> hsmp_acpi.o` from `acpi.o`.
- Dependencies/integration: common mailbox/miscdevice layer is always shared when either transport selects `AMD_HSMP`.
- Risks/study notes: object split makes `hsmp.h`/`hsmp.c` the central ABI for the frontend files.

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/acpi.c`
- Purpose: ACPI-based HSMP frontend that discovers mailbox MMIO/register offsets from `_CRS` and `_DSD`, validates the interface, and exposes sysfs/bin attributes per socket.
- Key symbols/config: `acpi_hsmp_uuid` identifies the expected `_DSD` schema; `hsmp_read_acpi_dsd()` extracts `MsgIdOffset`, `MsgArgOffset`, `MsgRspOffset`; attribute helpers decode packed mailbox responses into bandwidth, firmware version, frequency limits, etc.
- Dependencies/integration: fills `hsmp_pdev->sock[]` from shared `get_hsmp_pdev()`, uses `hsmp_test()`, `hsmp_cache_proto_ver()`, optional `hsmp_get_tbl_dram_base()`, `hsmp_create_sensor()`, and registers a single misc device once across sockets.
- Risks/study notes: parsing assumes a very specific `_DSD` package shape and exact property names; global `hsmp_pdev` means multi-instance behavior is centralized, not per-platform-device; sysfs visibility of the metric table depends on protocol version 6.

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/hsmp.c`
- Purpose: transport-agnostic HSMP core that validates mailbox messages, serializes access per socket, implements the miscdevice ioctl ABI, and exposes helpers to other HSMP components.
- Key symbols/config: `__hsmp_send_message()` performs the mailbox protocol with timeout/status decoding; `validate_message()` checks `hsmp_msg_desc_table` metadata from the arch header; exported helpers include `hsmp_send_message()`, `hsmp_msg_get_nargs()`, `hsmp_test()`, `hsmp_metric_tbl_read()`, `hsmp_get_tbl_dram_base()`, and `hsmp_cache_proto_ver()`.
- Dependencies/integration: relies on `struct hsmp_socket::amd_hsmp_rdwr` supplied by ACPI or platform transport, uses per-socket semaphores for mailbox serialization, and registers misc node `hsmp`.
- Risks/study notes: common global `hsmp_pdev` is shared across frontends; ioctl permissions are derived from file open mode and whether a message is GET vs SET; metric-table reads require exact buffer sizing and a prior protocol/DRAM-address setup.

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/hsmp.h`
- Purpose: shared HSMP internal interface and core state definitions.
- Key symbols/config: `struct hsmp_mbaddr_info`, `struct hsmp_socket`, `struct hsmp_plat_device`; constants for device names, ACPI HID, protocol-visible metric-table filename, and driver version.
- Dependencies/integration: bridges frontend files, common core, and optional hwmon layer; conditionally declares `hsmp_create_sensor()` depending on `CONFIG_HWMON`.
- Risks/study notes: `struct hsmp_plat_device` is intentionally global/shared; transport abstraction is the `amd_hsmp_rdwr` callback.

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/hwmon.c`
- Purpose: optional hwmon facade over HSMP socket power telemetry and power-cap control.
- Key symbols/config: only `hwmon_power_*` attributes are implemented; writes send `HSMP_SET_SOCKET_POWER_LIMIT`, reads use `HSMP_GET_SOCKET_POWER*`; values are converted between HSMP mW and hwmon uW via `MICROWATT_PER_MILLIWATT`.
- Dependencies/integration: registered from frontend init through `hsmp_create_sensor()`, with socket index passed via `dev_set_drvdata()` payload.
- Risks/study notes: only one sensor class is exposed; write support is limited to power cap; typo `hsmp_hwmon_is_visble` is cosmetic.

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/plat.c`
- Purpose: legacy non-ACPI HSMP frontend using SMN/PCI mailbox access and a synthetic platform device.
- Key symbols/config: fixed SMN offsets (`SMN_HSMP_*`), special `SMN_HSMP_MSG_ID_F1A_M0H` handling for family 0x1A model <= 0x0F, static sysfs bin-attribute groups `socket0`..`socket7` for metrics tables.
- Dependencies/integration: uses `amd_smn_hsmp_rdwr()`, `amd_num_nodes()` for socket count, shared helpers from `hsmp.c`, and auto-registers via `device_initcall`.
- Risks/study notes: platform path is explicitly for backward compatibility and exits early if ACPI HSMP is present; max-socket sysfs layout is compile-time-fixed to 8; global `hsmp_pdev` state again means one driver instance controls all sockets.

## `sources/bpf-next/drivers/platform/x86/amd/pmc/Kconfig`
- Purpose: config for the AMD PMC suspend/S0i3 driver and optional MP2 STB support.
- Key symbols/config: `AMD_PMC` depends on `ACPI`, `PCI`, `RTC_CLASS`, `AMD_NODE`, and `SUSPEND`; `AMD_MP2_STB` depends on `AMD_PMC` and defaults to it.
- Dependencies/integration: positions PMC as notebook-oriented S2Idle support, with MP2 STB as a debug extension.
- Risks/study notes: debug facilities are built into the main driver path when configured, not isolated in a separate stack.

## `sources/bpf-next/drivers/platform/x86/amd/pmc/Makefile`
- Purpose: build map for the AMD PMC driver.
- Key symbols/config: `amd-pmc.o` is composed of `pmc.o`, `pmc-quirks.o`, `mp1_stb.o`, and optionally `mp2_stb.o`.
- Dependencies/integration: shows MP1 STB is core to PMC while MP2 STB is conditional.
- Risks/study notes: useful for locating suspend logic vs trace-buffer helpers.

## `sources/bpf-next/drivers/platform/x86/amd/pmc/mp1_stb.c`
- Purpose: MP1 Smart Trace Buffer support, exposing debugfs readers for direct FIFO reads and newer spill-to-DRAM formats.
- Key symbols/config: module params `enable_stb` and `dump_custom_stb`; v1 path reads `FIFO_SIZE` words from `AMD_STB_PMI_0`; v2 path uses SMU S2D messages, DRAM mapping, and an optional enhanced firmware reporting mode.
- Dependencies/integration: called from PMC core through `amd_stb_s2d_init()`, uses `amd_pmc_send_cmd()` with alternate message-port offsets, registers debugfs `stb_read`.
- Risks/study notes: message-port switching (`dev->msg_port = MSG_PORT_S2D`) is stateful and must be restored; several SMU commands ignore return values when fetching physical address pieces; data handling differs sharply between older FIFO and newer ring/DRAM modes.

## `sources/bpf-next/drivers/platform/x86/amd/pmc/mp2_stb.c`
- Purpose: MP2-based STB dump path for previous-boot data using a dedicated PCI device and DMA buffer.
- Key symbols/config: command/response bitfield structs model the MP2 protocol; `amd_mp2_process_cmd()` validates magic/length, allocates coherent DMA memory, issues command `VALID_MSG`, and copies the dump into `mp2->stbdata`; debugfs entry is `stb_read_previous_boot`.
- Dependencies/integration: initialized/deinitialized from PMC core, uses BAR2 MMIO, DMA coherent memory, `readl_poll_timeout()`, and `pcim_*` helpers.
- Risks/study notes: `filp->private_data` points to cached dump memory and data is reused across opens once captured; supported sizes are only 2 KiB or 16 KiB; failure path depends on devres-group cleanup in `amd_mp2_stb_deinit()`.

## `sources/bpf-next/drivers/platform/x86/amd/pmc/pmc-quirks.c`
- Purpose: DMI-driven PMC platform workarounds for suspend/resume firmware bugs.
- Key symbols/config: `struct quirk_entry` currently carries `s2idle_bug_mmio` and `spurious_8042`; `fwbug_list[]` maps many Lenovo/ASUS/Framework/etc. systems to one of three quirk presets.
- Dependencies/integration: PMC core calls `amd_pmc_quirks_init()` during probe and `amd_pmc_process_restore_quirks()` after resume; NVMe-related workaround clears a bit in FCH scratch MMIO.
- Risks/study notes: quirk matching is entirely DMI-string based; `disable_8042_wakeup` defaults on Cezanne and may be overridden by quirks; this file is policy-heavy and likely to grow with platform reports.

## `sources/bpf-next/drivers/platform/x86/amd/pmc/pmc.c`
- Purpose: main AMD PMC driver handling SMU messaging, S0i3/LPS0 callbacks, debugfs/sysfs diagnostics, and STB/MP2 extensions.
- Key symbols/config: global `struct amd_pmc_dev pmc`; `amd_pmc_send_cmd()` is the core mailbox helper with response-code decoding; `amd_pmc_s2idle_prepare/check/restore()` implement the ACPI LPS0 hooks; debugfs exposes `smu_fw_info`, `s0ix_stats`, and `amd_pmc_idlemask`.
- Dependencies/integration: probes from ACPI IDs, validates root PCI device IDs, reads SMU base address via SMN, registers `acpi_register_lps0_dev()`, uses RTC and serio for workarounds, and hands off STB support to `mp1_stb.c`/`mp2_stb.c`.
- Risks/study notes: many paths are CPU-ID specific; SMU logging and deepest-state validation are best-effort and often ignore intermediate command failures; suspend/resume behavior depends on firmware quirks and optional RTC adjustment for Cezanne.

## `sources/bpf-next/drivers/platform/x86/amd/pmc/pmc.h`
- Purpose: shared PMC definitions for SMU/trace-buffer messaging, metrics layout, CPU IDs, and device state.
- Key symbols/config: register offsets for PMC and FCH, response codes, `struct amd_pmc_dev`, `struct smu_metrics`, and STB-related structs `amd_mp2_dev`/`stb_arg`.
- Dependencies/integration: consumed by `pmc.c`, both STB helper files, and quirks code.
- Risks/study notes: CPU-ID constants drive many switch statements; `struct smu_metrics` layout is ABI-sensitive because firmware writes directly into mapped memory.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/Kconfig`
- Purpose: config for AMD PMF and optional verbose debugging.
- Key symbols/config: `AMD_PMF` depends on `ACPI`, `PCI`, `POWER_SUPPLY`, `AMD_NODE`, `TEE`, `AMDTEE`, `AMD_SFH_HID`, `HAS_IOMEM`; selects `ACPI_PLATFORM_PROFILE`. `AMD_PMF_DEBUG` enables extra logging.
- Dependencies/integration: signals PMF is tightly coupled to ACPI, SMU MMIO, power-supply notifications, SFH sensors, and TEE-backed Smart PC features.
- Risks/study notes: dependency chain is large, so probe failures can reflect missing ecosystem components rather than PMF logic alone.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/Makefile`
- Purpose: build map for PMF core and feature submodules.
- Key symbols/config: `amd-pmf.o` aggregates `core.o`, `acpi.o`, `sps.o`, `auto-mode.o`, `cnqf.o`, `tee-if.o`, and `spc.o`.
- Dependencies/integration: shows PMF is a multi-feature monolith with ACPI, policy, and TEE pieces linked together.
- Risks/study notes: absent files here (`sps.o`, `tee-if.o`) are important for full behavior but not visible in this work item.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/acpi.c`
- Purpose: ACPI method wrapper layer for APMF/APTS calls, interface discovery, notification handling, heartbeat logic, and Smart PC BIOS-input event capture.
- Key symbols/config: `apmf_if_call()` and `apts_if_call()` evaluate ACPI methods; `apmf_if_verify_interface()` caches supported functions/version/notifications; handlers `apmf_event_handler`, `_v1`, `_v2` process SBIOS requests and custom BIOS inputs into a ring buffer.
- Dependencies/integration: called from PMF core during init/deinit; relies on `supported_func` gating before feature use; interacts with Smart PC through `amd_pmf_invoke_cmd_enact()`, Auto Mode/CnQF through SBIOS request structs, and heartbeat delivery through delayed work or v2 event calls.
- Risks/study notes: object-shape validation is careful but still assumes packed ACPI buffers begin with a size field; v1/v2 notification handling differs materially; there are multiple mutex domains (`update_mutex`, `cb_mutex`, `cbi_mutex`) to separate policy updates from BIOS-input buffering.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/auto-mode.c`
- Purpose: Auto Mode policy engine that transitions between Quiet/Balanced/Performance profiles based on moving-average socket power and BIOS-provided thresholds.
- Key symbols/config: global `config_store`; `amd_pmf_load_defaults_auto_mode()` fills transition constants, power floors, STT/SPL/SPPT/FPPT limits, and fan IDs from `struct apmf_auto_mode`; `amd_pmf_trans_automode()` advances timers and applies the highest-priority satisfied transition.
- Dependencies/integration: consumes periodic metrics collected by PMF core, writes limits through `amd_pmf_send_cmd()`, and optionally updates BIOS fan index through `apmf_update_fan_idx()`.
- Risks/study notes: configuration is global/static, so behavior is singleton-style; transition ordering encodes priority; `AUTO_PERFORMANCE_ON_LAP` is a special mode toggled later by `amd_pmf_update_2_cql()` rather than a fully independent threshold set.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/cnqf.c`
- Purpose: dynamic slider/CnQF policy engine that adjusts platform thermals for AC/DC and four modes (Quiet/Balance/Performance/Turbo) using BIOS-provided timing/power-floor tables.
- Key symbols/config: global `config_store`; `amd_pmf_load_defaults_cnqf()` loads `apmf_dyn_slider_output` for AC and/or DC, populates `mode_set` and `trans_param`; sysfs toggle `cnqf_enable` controls whether the engine is active.
- Dependencies/integration: uses PMF core metrics sampling, `amd_pmf_get_power_source()`, platform profile state, and `amd_pmf_send_cmd()`/`apmf_update_fan_idx()` to apply limits.
- Risks/study notes: only acts when platform profile is balanced, otherwise it defers to manual user profile selection; per-source config is stored for both AC and DC; transition logic accumulates total power over time windows rather than simple instantaneous readings.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/core.c`
- Purpose: main PMF device driver that discovers SMU MMIO, initializes ACPI/feature layers, manages metrics-table polling, handles power-source notifications, and exposes PMF NPU metrics export.
- Key symbols/config: `amd_pmf_send_cmd()` is the PMF SMU mailbox helper; `amd_pmf_init_metrics_table()` allocates a DRAM buffer and schedules periodic `amd_pmf_get_metrics()` work; module params `metrics_table_loop_ms`, `force_load`, and `smart_pc_support` steer sampling and feature enablement.
- Dependencies/integration: ACPI IDs select supported platforms; root PCI device and SMN registers provide the PMF base address; `apmf_acpi_init()`, `amd_pmf_init_sps()`, `amd_pmf_init_auto_mode()`, `amd_pmf_init_cnqf()`, and Smart PC init are orchestrated here; suspend/resume reprogram DRAM buffer addresses and heartbeat events.
- Risks/study notes: feature enablement is layered and mutually influential, especially Smart PC vs Auto Mode/CnQF; metrics polling mutates shared state under `update_mutex`; PMF exports `amd_pmf_get_npu_data()` to other kernel consumers and depends on CPU-specific metrics-table layout.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/pmf.h`
- Purpose: central PMF internal header defining ACPI function IDs, SMU command IDs, metrics structures, policy/TA structs, and device state.
- Key symbols/config: `struct amd_pmf_dev` aggregates locks, buffers, work items, ACPI request snapshots, platform-profile state, TEE state, and Smart PC ring buffer; large packed structs model ACPI/firmware payloads such as `apmf_*`, `smu_pmf_metrics*`, and TA shared memory.
- Dependencies/integration: shared across PMF core, ACPI glue, Auto Mode, CnQF, and Smart PC layers.
- Risks/study notes: many structs are firmware/TA ABI surfaces and must remain layout-stable; this header also reveals unsupported/hidden parts of the PMF stack (`sps`, `tee-if`) that are referenced but not visible here.

## `sources/bpf-next/drivers/platform/x86/amd/pmf/spc.c`
- Purpose: Smart PC input-population layer for the PMF trusted-application policy engine.
- Key symbols/config: `amd_pmf_populate_ta_inputs()` collects lid state, AC/DC source, SMU metrics, battery data, platform profile mapping, SFH sensor data, and custom BIOS inputs into `struct ta_pmf_enact_table`; ring-buffer consumption is handled by `amd_pmf_get_custom_bios_inputs()`.
- Dependencies/integration: reads PMF metrics buffer via `amd_pmf_send_cmd()`, battery data from power-supply class, lid state from ACPI button code, and SFH sensor data via `amd_get_sfh_info()`; custom BIOS input semantics depend on PMF interface version and data captured in `acpi.c`.
- Risks/study notes: Smart PC custom BIOS inputs are split across two non-contiguous arrays in the TA struct, so helper mapping is easy to get wrong; battery helper loops over `"BATT"` and `"BAT0"` and returns the last successful property value; visible code assumes Smart PC/TA consumers understand units and enum mappings exactly.
