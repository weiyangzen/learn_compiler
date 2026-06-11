## `sources/bpf-next/drivers/soundwire/intel.c`
- Purpose: baseline Intel SoundWire master implementation for older SHIM/ALH generations. It handles link power, SHIM register sequencing, PDI/ALH programming, ASoC DAI lifecycle, and debugfs exposure, then exports `sdw_intel_cnl_hw_ops`.
- Important symbols/config:
  - Register wait helpers: `intel_wait_bit()`, `intel_clear_bit()`, `intel_set_bit()`.
  - SHIM ownership/state: `intel_shim_glue_to_master_ip()`, `intel_shim_master_ip_to_glue()`, `intel_shim_init()`, wake helpers, sync helpers.
  - Link PM: `intel_link_power_up()` computes `SYNCPRD`/clock source from `prop->mclk_freq` and `SDW_SHIM_LCAP_MLCS_MASK`; `intel_link_power_down()` mirrors teardown.
  - PCM/DAI path: `intel_pdi_init()`, `intel_pdi_get_ch_cap()`, `intel_pdi_shim_configure()`, `intel_pdi_alh_configure()`, `intel_hw_params()/prepare()/hw_free()/trigger()`, `intel_register_dai()`.
  - Debugfs lets users dump registers and override bus `m_data_mode` / `s_data_mode`, explicitly tainting the kernel.
- Dependencies/integration:
  - Built around `struct sdw_intel`, `struct sdw_cdns`, `struct sdw_bus`, ALSA SoC DAI ops, and Intel platform callbacks in `link_res->ops`.
  - Uses SoundWire core stream APIs (`sdw_stream_add_master/remove_master`) and Cadence helpers (`sdw_cdns_*`).
  - Consumed through the hw-ops table rather than directly.
- Risks:
  - Several controller assumptions are hard-coded: 10 PDIs in debugfs, PDI 2 channel-count workaround, ALH ID mapping gaps.
  - Link power sequencing depends on shared `shim_mask`/`shim_lock`; unbalanced calls are only logged.
  - `intel_hw_params()` informs DSP before `sdw_stream_add_master()` completes, so partial failures can leave external state needing recovery.
  - Debugfs writes mutate runtime bus parameters behind kernel policy.
- Study notes: this file is the reference for pre-ACE2x Intel flow: shared SHIM ownership, ALH stream numbering, and the ASoC bridge between Intel DSP callbacks and generic SoundWire stream management.

## `sources/bpf-next/drivers/soundwire/intel.h`
- Purpose: local Intel SoundWire header defining per-link state, vendor property structs, MMIO helpers, hw-op dispatch wrappers, and shared bus-management prototypes.
- Important symbols/config:
  - `struct sdw_intel_link_res` is the central per-link resource bundle: MMIO windows, interrupt, shared SHIM lock/mask, platform ops, link mask, `hdac_bus`, etc.
  - `struct sdw_intel` embeds `struct sdw_cdns`, link instance, startup flag, BPT context, and optional debugfs dentry.
  - `struct sdw_intel_prop` holds ACE2x vendor-specific timing/clock-stop fields.
  - Wrapper macros/functions: `SDW_INTEL_CHECK_OPS`, `SDW_INTEL_OPS`, `sdw_intel_*()` inline dispatchers.
- Dependencies/integration:
  - Bridges generic drivers to generation-specific `sdw_intel_hw_ops`.
  - Shared by classic Intel, ACE2x, auxdevice, and init code.
- Risks:
  - Many wrappers silently return `-ENOTSUPP` or `false`; callers must handle missing hw hooks correctly.
  - `link_res` centralizes shared state across links, so invalid lifetime/ownership would affect most code paths.
- Study notes: read this first to understand what state every Intel source file expects and which operations are generation-overridable.

## `sources/bpf-next/drivers/soundwire/intel_ace2x.c`
- Purpose: Lunar Lake / ACE2x-specific Intel SoundWire ops. It replaces classic SHIM handling with HDaudio-EML helpers, adds BPT support, ACE2x-specific PDI discovery, and exports `sdw_intel_lnl_hw_ops`.
- Important symbols/config:
  - BPT path: `intel_ace2x_bpt_open_stream()`, `intel_ace2x_bpt_send_async()`, `intel_ace2x_bpt_wait()`, `intel_ace2x_bpt_close_stream()`.
  - Vendor SHIM init: `intel_shim_vs_init()` programs `ACTMCTL` fields from `bus->vendor_specific_prop`; `intel_shim_vs_set_clock_source()` updates `LVSCTL`.
  - Link PM/sync: `intel_link_power_up/down()`, `intel_sync_arm()`, `intel_sync_go[_unlocked]()`, `intel_check_cmdsync_unlocked()`.
  - DAI path resembles `intel.c` but skips direct SHIM/ALH register programming, relying on callbacks and HDaudio side effects.
  - Extra hooks: `intel_program_sdi()` and `intel_get_link_count()`.
- Dependencies/integration:
  - Heavy dependency on `sound/hda-mlink.h`, `sound/hda-sdw-bpt.h`, and `hdac_bus_eml_*` helpers.
  - Still uses Cadence/SoundWire core for stream graph management and PDI allocation.
- Risks:
  - BPT setup is intricate: DMA bandwidth, padding, fake frames for reads, and cleanup paths are easy to break.
  - `intel_prepare()` unconditionally calls `intel_params_stream()` even outside resume recovery, so DSP callback correctness matters.
  - `intel_pdi_init()` sets `pcm_out` from `SDW_SHIM2_PCMSCAP_ISS`; if intentional it is unusual, if not it is a likely bug hotspot.
- Study notes: compare this file against `intel.c` to see what changed in ACE2x: SHIM ownership moved to HDaudio EML, BPT was added, and PCM SHIM programming largely disappeared from the generic flow.

## `sources/bpf-next/drivers/soundwire/intel_ace2x_debugfs.c`
- Purpose: ACE2x-specific debugfs register dump and runtime data-mode overrides.
- Important symbols/config:
  - `intel_reg_show()` dumps generic SHIM2 registers, vendor-specific SHIM registers, wake registers, `ACTMCTL`, and optional microphone privacy register `PVCCS`.
  - `intel_set_m_datamode()` / `intel_set_s_datamode()` mirror the classic Intel debug knobs and taint the kernel.
  - Public entry points: `intel_ace2x_debugfs_init()` / `intel_ace2x_debugfs_exit()`.
- Dependencies/integration:
  - Consumed via `intel.h` wrappers and wired into `sdw_intel_lnl_hw_ops`.
  - Reuses Cadence debugfs init.
- Risks:
  - Uses a fixed-size text buffer and raw register dumps; useful for diagnostics but not concurrency-safe against hardware state changes.
  - Runtime data-mode mutation bypasses normal stream setup rules.
- Study notes: this is mostly a generation-specific replacement for the debugfs block embedded in `intel.c`.

## `sources/bpf-next/drivers/soundwire/intel_auxdevice.c`
- Purpose: Intel SoundWire manager driver on the auxiliary bus. It binds one link device, sets master ops, performs startup, handles wake events, and owns runtime/system PM transitions.
- Important symbols/config:
  - Module params: `sdw_md_flags` controls PM/multilink testing flags per link byte; `sdw_mclk_divider` overrides ACPI clock.
  - Device-number policy: wake-capable peripherals are identified either from firmware or `wake_capable_list` and assigned from a separate IDA range.
  - Property loading: `sdw_master_read_intel_prop()` reads Intel ACPI properties, including `intel-sdw-ip-clock`, `intel-quirk-mask`, and ACE2x timing properties.
  - `sdw_intel_ops` supplies core SoundWire master callbacks plus Intel-specific bank switch and optional BPT hooks.
  - Lifecycle: `intel_link_probe()`, `intel_link_startup()`, `intel_link_remove()`, PM callbacks, and `intel_link_process_wakeen_event()`.
- Dependencies/integration:
  - Sits between auxiliary-device enumeration (`intel_init.c`) and per-generation hw ops (`intel.h` dispatch).
  - Uses Cadence bus helpers, SoundWire core registration, runtime PM, and fwnode/ACPI property parsing.
- Risks:
  - `intel_prop_read()` ignores the return from `sdw_master_read_intel_prop()`, so Intel-specific property failures do not abort probe.
  - PM behavior is quirk-heavy: teardown vs bus-reset vs plain clock-stop paths are split across system and runtime suspend/resume.
  - Startup does not check the return of `intel_link_startup()` in `intel_init.c`; failures there would be easy to miss at the controller level.
- Study notes: this file is the operational center for Intel links once auxiliary devices exist. It is where generic SoundWire bus ops get connected to Intel Cadence hardware.

## `sources/bpf-next/drivers/soundwire/intel_auxdevice.h`
- Purpose: small public header for the Intel auxiliary-link driver.
- Important symbols/config:
  - Declares `intel_link_startup()`, `intel_link_process_wakeen_event()`, `intel_resume_child_device()`.
  - Defines `struct sdw_intel_link_dev` containing the `auxiliary_device` plus `sdw_intel_link_res`.
  - Provides `auxiliary_dev_to_sdw_intel_link_dev()`.
- Dependencies/integration:
  - Used by `intel_init.c` for link device allocation and by the auxdriver implementation.
- Risks:
  - Very little logic here; correctness depends on consistent embedding/lifetime assumptions.
- Study notes: this is the type glue between the controller-level init library and the per-link auxiliary driver.

## `sources/bpf-next/drivers/soundwire/intel_bus_common.c`
- Purpose: shared Intel/Cadence bus sequencing for start/stop and bank switching across generations.
- Important symbols/config:
  - Startup variants: `intel_start_bus()`, `intel_start_bus_after_reset()`, `intel_start_bus_after_clock_stop()`.
  - Stop path: `intel_stop_bus()` optionally enters Cadence clock-stop, disables interrupts, powers links down, then toggles SHIM wake.
  - Bank switch helpers: `intel_pre_bank_switch()` arms sync for multi-link; `intel_post_bank_switch()` triggers `SYNCGO` only if any master still has `CMDSYNC` set.
- Dependencies/integration:
  - Called through hw-op wrappers from auxdevice PM and from SoundWire stream reconfiguration.
  - Uses Cadence primitives for reset, init, config update, clock restart/stop, interrupt control, and delayed enumeration work.
- Risks:
  - Error handling can leave mixed hardware state, especially if power-down succeeds after interrupt disable but wake programming fails.
  - `intel_post_bank_switch()` assumes shared SHIM state across masters and that only the first eligible master will issue `SYNCGO`.
- Study notes: this file is the shared protocol layer between generic stream/bank-switch logic and generation-specific SHIM implementations.

## `sources/bpf-next/drivers/soundwire/intel_init.c`
- Purpose: controller-level init library that fans out one Intel controller into per-link auxiliary devices, tracks them in `sdw_intel_ctx`, and provides exported probe/startup/exit/wake entry points.
- Important symbols/config:
  - `intel_link_dev_register()` builds each `sdw_intel_link_dev`, fills `link_res` differently for legacy vs `res->ext` platforms, then registers the auxiliary device.
  - `sdw_intel_probe_controller()` allocates context, creates one link device per enabled bit in `link_mask`, links `cdns`, and builds a flat peripheral array from all bus slave lists.
  - `sdw_intel_startup_controller()` calls `intel_link_startup()` per link and pins parent runtime PM if clock-stop quirks are absent.
  - Exported APIs: `sdw_intel_probe()`, `sdw_intel_startup()`, `sdw_intel_exit()`, `sdw_intel_process_wakeen_event()`, `sdw_intel_thread()`.
- Dependencies/integration:
  - Consumer-facing library for higher-level Intel audio drivers that already discovered resources in `struct sdw_intel_res`.
  - Depends on auxiliary bus, runtime PM, and the link auxdriver.
- Risks:
  - `sdw_intel_startup_controller()` ignores the return value of `intel_link_startup()`.
  - Probe allocates/links devices before collecting `link->cdns`; partial failures require careful unwind.
  - Manual allocation is deliberate, so callers must pair exports correctly to avoid leaks.
- Study notes: this is not the hardware driver itself; it is the controller orchestration layer that manufactures the per-link devices the auxdriver binds to.

## `sources/bpf-next/drivers/soundwire/irq.c`
- Purpose: generic SoundWire IRQ-domain support for mapping per-slave interrupt lines into Linux IRQs.
- Important symbols/config:
  - `sdw_irq_create()` creates a linear IRQ domain sized by `SDW_FW_MAX_DEVICES`.
  - `sdw_irq_map()` binds the bus-provided `irq_chip`, marks nested threaded IRQs, and disables probing.
  - `sdw_irq_create_mapping()` creates a mapping for `slave->index` and registers automatic disposal with devres.
- Dependencies/integration:
  - Requires `bus->irq_chip` and `bus->domain`; intended for bus implementations that expose nested IRQs per peripheral.
- Risks:
  - Mapping uses `slave->index`, so upstream correctness of index assignment is essential.
  - Domain creation failure is fatal for IRQ exposure but not described further here.
- Study notes: thin infrastructure file; useful when tracing how peripheral alert/status can become Linux IRQs.

## `sources/bpf-next/drivers/soundwire/irq.h`
- Purpose: IRQ-domain declarations with `CONFIG_IRQ_DOMAIN` stubs.
- Important symbols/config:
  - Declares `sdw_irq_create()`, `sdw_irq_delete()`, `sdw_irq_create_mapping()`.
  - Stubbed no-op versions preserve callers when IRQ domains are disabled.
- Dependencies/integration:
  - Included by generic or controller-specific code that wants optional IRQ-domain support.
- Risks:
  - With IRQ domains disabled, callers get silent no-op behavior; feature expectations must match Kconfig.
- Study notes: purely a conditional API surface.

## `sources/bpf-next/drivers/soundwire/master.c`
- Purpose: Linux device-model wrapper for SoundWire masters plus sysfs property export and generic runtime PM defaults.
- Important symbols/config:
  - Sysfs attributes mirror `bus->prop` fields such as revision, clock-stop modes, max/default clocking, and error threshold.
  - `sdw_master_device_add()` allocates/registers `struct sdw_master_device`, attaches it to `sdw_bus_type`, stores shortcuts in `bus`, and enables autosuspend PM.
  - `sdw_master_device_del()` disables PM and unregisters the device.
- Dependencies/integration:
  - Used by `sdw_bus_master_add()` paths in controller drivers such as Intel and Qualcomm.
- Risks:
  - Property arrays (`clk_freq`, `clk_gears`) are printed directly from `bus->prop`; validity depends on property parsing completing first.
- Study notes: mostly device-model plumbing; the most relevant behavior is that every bus gets a visible `sdw-master-<controller>-<link>` device with standard sysfs.

## `sources/bpf-next/drivers/soundwire/mipi_disco.c`
- Purpose: generic parser for MIPI DisCo firmware properties for masters and slaves.
- Important symbols/config:
  - `sdw_master_read_prop()` reads link child-node properties such as supported clock-stop modes, frequencies, gears/scales, default frame parameters, and error threshold.
  - `sdw_slave_read_prop()` reads peripheral capabilities, port lists, DP0 properties, DPn properties, and lane mappings.
  - Helpers: `sdw_slave_read_dp0()`, `sdw_slave_read_dpn()`, `sdw_slave_read_lane_mapping()`, boolean property adapters.
- Dependencies/integration:
  - Used directly by bus drivers or wrapped/extended by platform-specific `read_prop` callbacks such as Intel’s.
  - Relies on generic `device_property_*` / `fwnode_property_*` accessors.
- Risks:
  - Several allocation/error paths return without always dropping child-node refs immediately.
  - Property names are spec-driven and strict; malformed firmware yields partial capabilities.
  - `wake_capable` is derived by negating `"mipi-sdw-wake-up-unavailable"`, which is easy to misread.
- Study notes: this file defines the firmware contract most other code assumes. Understanding `bus->prop` and `slave->prop` starts here.

## `sources/bpf-next/drivers/soundwire/qcom.c`
- Purpose: Qualcomm SoundWire master driver with MMIO/AHB register access, interrupt handling, port allocation/configuration, DAI registration, and runtime PM/clock-stop handling.
- Important symbols/config:
  - Large register/bitfield table abstracts multiple hardware versions; `qcom_swrm_data` selects defaults and register layout via DT compatible.
  - Core transport ops: `qcom_swrm_xfer_msg()`, FIFO wait/read/write helpers, broadcast handling, enumeration/status parsing, and IRQ handlers.
  - Port/stream side: `qcom_swrm_compute_params()`, port programming callbacks, `qcom_swrm_stream_alloc_ports()`, ASoC DAI ops.
  - Probe/runtime PM: `qcom_swrm_probe()`, `qcom_swrm_init()`, `swrm_runtime_suspend()/resume()`.
- Dependencies/integration:
  - Implements generic `sdw_master_ops` and `sdw_master_port_ops`.
  - Consumes DT properties (`qcom,*`), regmap or MMIO, clocks/resets, and SoundWire core master/stream APIs.
- Risks:
  - Complex version branching across v1.3/v1.5/v1.6/v1.7/v2.0/v3.1 layouts.
  - FIFO command matching relies on rolling command IDs and retry/flush behavior; subtle desync bugs are possible.
  - Port allocation uses shared bitmaps and some implicit numbering fallback (`i` growth through slave ports), so mixed topologies deserve scrutiny.
  - Several error paths log and continue after hardware anomalies, especially in IRQ handling.
- Study notes: this is a full non-Intel controller implementation and a good contrast with Intel’s Cadence-backed model. It owns more of the bus protocol directly.

## `sources/bpf-next/drivers/soundwire/slave.c`
- Purpose: SoundWire slave device creation and firmware discovery via ACPI or DT.
- Important symbols/config:
  - `sdw_slave_add()` allocates/registers `struct sdw_slave`, sets device naming from controller/link/manufacturer/part/class/unique IDs, initializes completions/locks, and calls SDCA discovery before `device_register()`.
  - ACPI discovery: `sdw_acpi_find_slaves()` plus duplicate checking that may ignore unique IDs if firmware provides only duplicate-compatible devices.
  - DT discovery: `sdw_of_find_slaves()` parses `compatible` and `reg` pairs into `sdw_slave_id`.
- Dependencies/integration:
  - Used by bus enumeration flows after the master device exists.
  - Integrates with SDCA helpers and slave debugfs/sysfs.
- Risks:
  - ACPI duplicate handling is O(N²) and intentionally brute-force.
  - Device naming and matching semantics depend on whether unique IDs are trustworthy.
  - `sdw_slave_add()` inserts into `bus->slaves` before device registration; unwind must stay consistent.
- Study notes: this file is about Linux device instantiation, not bus traffic. It defines how discovered peripherals become `struct device`s.

## `sources/bpf-next/drivers/soundwire/stream.c`
- Purpose: generic SoundWire stream state machine and bus/port programming logic for masters and slaves.
- Important symbols/config:
  - Global frame geometry tables: `sdw_rows[]`, `sdw_cols[]`, with index helpers.
  - Port programming: `sdw_program_slave_port_params()`, `_sdw_program_slave_port_params()`, `sdw_program_master_port_params()`.
  - Stream state transitions: `sdw_prepare_stream()`, `sdw_enable_stream()`, `sdw_disable_stream()`, `sdw_deprepare_stream()` and their internal `_sdw_*` helpers.
  - Bank switching: `sdw_bank_switch()`, `sdw_ml_sync_bank_switch()`, `do_bank_switch()` with optional multilink deferred transfer.
  - Runtime graph management: allocation/configuration/free of `sdw_stream_runtime`, `sdw_master_runtime`, `sdw_slave_runtime`, and per-port runtimes; public add/remove master/slave APIs.
- Dependencies/integration:
  - This is the core logic controller drivers plug into through `sdw_master_ops`, `sdw_master_port_ops`, `compute_params`, and low-level read/write helpers.
  - ALSA helpers `sdw_startup_stream()` / `sdw_shutdown_stream()` bridge PCM substreams to SoundWire streams.
- Risks:
  - State machine is strict; wrong call ordering returns `-EINVAL`.
  - Multilink bank switch holds multiple bus locks and message locks; ordering is carefully chosen to avoid deadlock.
  - Some restore/error handling only restores the last copied `bus->params`, so failures during multi-bus prepare deserve close reading.
  - BPT exclusivity is enforced via per-bus stream refcounts.
- Study notes: this is the most important generic file for understanding SoundWire behavior. Controller drivers mostly supply transport-specific hooks; stream.c orchestrates configuration, bank switching, prepare/enable/disable/deprepare, and runtime object ownership.

## `sources/bpf-next/drivers/soundwire/sysfs_local.h`
- Purpose: internal sysfs declarations shared by SoundWire device/sysfs code.
- Important symbols/config:
  - Externs for `sdw_slave_status_attr_groups` and `sdw_attr_groups`.
  - Declares `sdw_slave_sysfs_dpn_init()`.
- Dependencies/integration:
  - Included by slave/sysfs code and any device-registration path that needs these attribute groups.
- Risks:
  - No logic here; issues would be mismatched declarations/definitions.
- Study notes: purely an internal header.

## `sources/bpf-next/drivers/soundwire/sysfs_slave.c`
- Purpose: sysfs implementation for SoundWire slave devices and their advertised DisCo properties.
- Important symbols/config:
  - Root attributes include `modalias`; `dev-properties` exports core slave capability fields.
  - `dp0` group is conditionally visible when `slave->prop.dp0_prop` exists.
  - Status group exposes human-readable attachment state and device number, with `"UNATTACHED"`/`"RESERVED"` intentionally capitalized.
  - Exported group arrays: `sdw_attr_groups[]` and `sdw_slave_status_attr_groups[]`.
- Dependencies/integration:
  - Consumed by `slave.c` during device registration.
  - Reads directly from `slave->prop` populated by firmware parsing and runtime enumeration.
- Risks:
  - Sysfs output assumes property pointers and counts remain valid for device lifetime.
  - Device number shows `"N/A"` only for `UNATTACHED`; other anomalous states still print numeric values.
- Study notes: good reference for which parsed slave properties are considered user-visible/stable enough to expose through sysfs.
