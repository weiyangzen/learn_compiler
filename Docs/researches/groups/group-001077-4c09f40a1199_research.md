## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-bus.c`
- Purpose: core Freescale/NXP Management Complex bus implementation. It registers `fsl_mc_bus_type`, instantiates MC objects as Linux devices, manages the root DPRC container, DMA/IOMMU setup, sysfs bus controls, and root platform-driver probe/remove.
- Important symbols: `struct fsl_mc`, `struct fsl_mc_addr_translation_range`, `fsl_mc_bus_match()`, `fsl_mc_dma_configure()`, `fsl_mc_device_add()/remove()`, `fsl_mc_get_endpoint()`, `fsl_mc_bus_probe()`, exported `fsl_mc_bus_type` and per-object `device_type`s.
- Dependencies/integration: depends heavily on MC command helpers from `fsl-mc-private.h` (`dprc_*`, `mc_send_command`, `fsl_create_mc_io`), Linux device model, OF/ACPI DMA config, MSI/IOMMU infrastructure, and platform resources for the root MC portal/registers.
- Risks/study notes: object type support is string-table driven in `fsl_mc_get_device_type()`, so unknown firmware object types fail hard. MMIO region translation has several firmware-compatibility workarounds, especially for missing `base_address` and child DPRC portal base calculation. Bus-wide `autorescan_show()` writes into one buffer across `bus_for_each_dev()`, so semantics depend on root-DPRC enumeration rather than explicit aggregation.

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-msi.c`
- Purpose: MSI domain glue for fsl-mc devices. It computes per-device MSI hwirqs, writes programmed MSI messages back into MC firmware, locates the correct MSI domain, and allocates/frees Linux IRQs through generic MSI domains.
- Important symbols: `fsl_mc_domain_calc_hwirq()`, `__fsl_mc_msi_write_msg()`, `fsl_mc_msi_create_irq_domain()`, `fsl_mc_find_msi_domain()`, `fsl_mc_msi_domain_alloc_irqs()`.
- Dependencies/integration: sits between Linux MSI/irqdomain APIs and DPRC firmware calls `dprc_set_irq()` / `dprc_set_obj_irq()`. OF path uses `of_msi_map_get_device_domain()` fallback to parent domain; ACPI path uses IORT.
- Risks/study notes: the hwirq scheme bakes readability into numbering (`icid * 10000 + msi_index`), so uniqueness depends on ICID uniqueness. `fsl_mc_msi_write_msg()` assumes the bus DPRC’s `irq_resources` array is indexed by `msi_index`; that ownership mapping is important to trace in allocator code not shown here.

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-private.h`
- Purpose: private ABI for the fsl-mc bus implementation. It defines MC/DPRC/DPMCP command encodings, response/request layouts, bus-private structs, resource-pool structures, UAPI helpers, and internal function prototypes.
- Important symbols: command macros (`DPMNG_CMDID_GET_VERSION`, `DPRC_CMDID_*`, `OBJ_CMDID_*`), on-wire structs like `dprc_rsp_get_obj_region`, bus structs `fsl_mc_bus`, `fsl_mc_resource_pool`, `fsl_mc_uapi`, and helpers such as `fsl_mc_device_add()`, `fsl_create_mc_io()`, `fsl_mc_find_msi_domain()`.
- Dependencies/integration: includes public `<linux/fsl/mc.h>` types and extends them with firmware wire formats and bus internals used across all `drivers/bus/fsl-mc/*` units.
- Risks/study notes: this file is both protocol description and internal API surface. The packed wire-layout structs are binary-tooling relevant: any field/endianness mismatch would break firmware communication. Minimal supported API versions (`DPRC_MIN_VER_*`, `DPMCP_MIN_VER_*`) are central compatibility gates.

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-uapi.c`
- Purpose: userspace passthrough for selected MC commands via a misc device attached to a root DPRC. It validates commands, enforces limited capability checks, and forwards them through an MC portal.
- Important symbols: `struct fsl_mc_cmd_desc`, `fsl_mc_accepted_cmds[]`, `fsl_mc_command_check()`, `fsl_mc_uapi_send_command()`, file ops `fsl_mc_uapi_dev_open/release/ioctl()`, `fsl_mc_uapi_create_device_file()`.
- Dependencies/integration: uses `mc_cmd_hdr_read_cmdid()`, `mc_send_command()`, root-DPRC portal allocation/free (`fsl_mc_portal_allocate/free()`), miscdevice registration, and Linux capability checks (`CAP_NET_ADMIN`).
- Risks/study notes: security model is allowlist-based, not generic. Validation checks command ID mask/value, trailing garbage bytes, token presence, optional module ID range, and capability bits. Study the accepted-command table first; it defines the effective user ABI more than the ioctl number does. Portal sharing is serialized by `local_instance_in_use` plus a mutex.

## `sources/bpf-next/drivers/bus/fsl-mc/mc-io.c`
- Purpose: lifecycle management for `struct fsl_mc_io`, the mapped MC portal object used to issue firmware commands, including dynamic DPMCP-backed portal allocation from a resource pool.
- Important symbols: `fsl_create_mc_io()`, `fsl_destroy_mc_io()`, `fsl_mc_portal_allocate()`, `fsl_mc_portal_free()`, plus private `fsl_mc_io_set_dpmcp()/unset_dpmcp()`.
- Dependencies/integration: depends on DPMCP open/close commands, devm-managed memory/io mapping, MC bus resource allocator (`fsl_mc_resource_allocate/free()`), and Linux device links for consumer tracking.
- Risks/study notes: `fsl_mc_portal_allocate()` assumes `regions[0]` on a DPMCP is the usable portal MMIO region. Version gating on DPMCP is strict. Portal free returns the underlying `FSL_MC_POOL_DPMCP` resource, so any leaked `mc_io` leaks scarce firmware portal capacity.

## `sources/bpf-next/drivers/bus/fsl-mc/mc-sys.c`
- Purpose: low-level portal I/O engine for sending MC commands and polling for completion, with separate preemptible vs atomic wait paths.
- Important symbols: `mc_write_command()`, `mc_read_response()`, `mc_send_command()`, `mc_cmd_hdr_read_cmdid()`, `mc_status_to_error()`, timeout constants.
- Dependencies/integration: operates directly on `struct fsl_mc_command` and mapped portal memory from `fsl_mc_io`; all higher-level MC object APIs funnel through `mc_send_command()`.
- Risks/study notes: serialization is per-portal via mutex or raw spinlock depending on `FSL_MC_IO_ATOMIC_CONTEXT_PORTAL`. Endianness handling is intentionally double-converted around MMIO helpers. Timeout and polling behavior are fixed at 15s with busy/udelay in atomic mode, so this is a latency-sensitive core path.

## `sources/bpf-next/drivers/bus/fsl-mc/obj-api.c`
- Purpose: generic open/close/reset wrappers for MC objects keyed by object-type strings.
- Important symbols: `fsl_mc_get_open_cmd_id()`, `fsl_mc_obj_open()`, `fsl_mc_obj_close()`, `fsl_mc_obj_reset()`.
- Dependencies/integration: uses command IDs from `fsl-mc-private.h`, `mc_encode_cmd_header()`, and `mc_send_command()`. This is a convenience layer above the raw command transport.
- Risks/study notes: supported object types are hardcoded in `fsl_mc_get_open_cmd_id()`. Unknown strings return `-ENODEV`; adding a new MC object type requires updating both this table and the device-type mapping in `fsl-mc-bus.c`.

## `sources/bpf-next/drivers/bus/hisi_lpc.c`
- Purpose: Hisilicon LPC host controller driver providing indirect logical PIO access and child-device enumeration for OF and ACPI systems.
- Important symbols: `struct hisi_lpc_dev`, `wait_lpc_idle()`, `hisi_lpc_target_in/out()`, `hisi_lpc_comm_*()` logic_pio ops, ACPI helpers `hisi_lpc_acpi_probe()` and child fixups.
- Dependencies/integration: integrates with `logic_pio`, platform MMIO resources, OF child population, ACPI child enumeration, and platform-device creation for IPMI and 8250 UART children.
- Risks/study notes: all hardware accesses are serialized by `cycle_lock`, because multi-register programming plus status polling must be atomic. ACPI path includes firmware-specific fixups for bogus `0x3fff` end addresses. Stream-vs-single I/O behavior depends on `FG_INCRADDR_LPC`, which changes timeout expectations substantially.

## `sources/bpf-next/drivers/bus/imx-aipstz.c`
- Purpose: initializes i.MX AIPSTZ bridge access-control registers to a platform default, restores them after runtime resume, and populates child platform devices.
- Important symbols: `struct imx_aipstz_config`, `imx_aipstz_apply_default()`, `imx_aipstz_probe()`, runtime PM ops, `imx8mp_aipstz_default_cfg`.
- Dependencies/integration: uses MMIO register writes, OF match data to supply default config, runtime PM, and `of_platform_populate()` with `"simple-bus"` matching.
- Risks/study notes: only `mpr0` is initialized in the visible default config; all OPACR fields default to zero via static initialization, which may be intentional policy. Error propagation in `devm_platform_get_and_ioremap_resource()` path is flattened to `-ENOMEM` rather than `PTR_ERR`, which may hide the real probe cause.

## `sources/bpf-next/drivers/bus/imx-weim.c`
- Purpose: WEIM/EIM controller setup for several i.MX generations. It programs chip-select timing registers from device-tree child nodes, optional burst-clock modes, and dynamically populates child devices.
- Important symbols: `struct imx_weim_devtype`, `weim_timing_setup()`, `imx_weim_gpr_setup()`, `weim_parse_dt()`, OF dynamic notifier `of_weim_notify`.
- Dependencies/integration: driven entirely by OF data (`ranges`, `fsl,weim-cs-timing`, `reg`), clock enable, MMIO writes, optional syscon GPR programming on imx50/imx6q-class hardware.
- Risks/study notes: chip-select timing conflicts are explicitly rejected if multiple child nodes try to program the same CS differently. The `ranges`→GPR mapping uses literal values that read as octal constants (`05`, `033`, etc.), worth checking carefully when auditing intent. Dynamic OF reconfiguration is supported, so runtime node add/remove matters here.

## `sources/bpf-next/drivers/bus/intel-ixp4xx-eb.c`
- Purpose: configures the Intel IXP4xx expansion bus controller from DT child nodes by programming per-chipselect timing/size registers and then populating children.
- Important symbols: `struct ixp4xx_eb`, `ixp4xx_exp_setup_chipselect()`, `ixp4xx_exp_setup_child()`, `ixp4xx_exp_probe()`, property table `ixp4xx_exp_tim_props[]`.
- Dependencies/integration: relies on syscon/regmap access to shared expansion-bus registers, DT child `reg` tuples, and optional speed/fuse reads on IXP43x.
- Risks/study notes: one child can span multiple chipselect windows; recursion in `ixp4xx_exp_setup_chipselect()` handles this by carving 16MB strides. Property parsing is permissive and leaves boot defaults intact unless overridden, so board behavior can depend on firmware defaults. The probe has no explicit remove path because it mainly programs persistent controller state and populates OF children.

## `sources/bpf-next/drivers/bus/mhi/Kconfig`
- Purpose: top-level Kconfig aggregator for MHI bus support.
- Important symbols/config: it simply sources `drivers/bus/mhi/host/Kconfig` and `drivers/bus/mhi/ep/Kconfig`.
- Dependencies/integration: host and endpoint feature selection is delegated entirely to the subtrees.
- Study notes: there is no direct config symbol here; the file is purely menu composition.

## `sources/bpf-next/drivers/bus/mhi/Makefile`
- Purpose: top-level build wiring for MHI host and endpoint stacks.
- Important symbols/config: `obj-$(CONFIG_MHI_BUS) += host/`, `obj-$(CONFIG_MHI_BUS_EP) += ep/`.
- Dependencies/integration: build inclusion is split cleanly by host vs endpoint config symbols.
- Study notes: there is no shared object at this layer; common code is header-only (`common.h`).

## `sources/bpf-next/drivers/bus/mhi/common.h`
- Purpose: shared protocol/header definitions for both MHI host and endpoint implementations: register offsets, field masks, TRE/event constructors, context layouts, and state/packet enums.
- Important symbols: register constants (`MHICTRL`, `BHIE_*`), TRE macros (`MHI_TRE_CMD_*`, `MHI_TRE_EV_*`, `MHI_TRE_DATA_*`), context structs (`mhi_event_ctxt`, `mhi_chan_ctxt`, `mhi_cmd_ctxt`, `mhi_ring_element`), enums for packet types and event completion codes.
- Dependencies/integration: this is the binary/protocol contract layer consumed by both `mhi/host/*` and `mhi/ep/*`.
- Risks/study notes: this file is ABI-critical. Many helpers encode/decode specific bit positions and little-endian formats; any divergence between host and endpoint use would corrupt ring interpretation. `mhi_state_str()` is generated from macro lists and is reused across debug/state handling.

## `sources/bpf-next/drivers/bus/mhi/ep/Kconfig`
- Purpose: configuration entry for the MHI endpoint stack.
- Important symbols/config: `CONFIG_MHI_BUS_EP` tristate with help text describing endpoint-side protocol implementation.
- Dependencies/integration: enables the `drivers/bus/mhi/ep/` subtree.
- Study notes: no secondary debug or transport options are defined here; those appear to be controller-driver concerns elsewhere.

## `sources/bpf-next/drivers/bus/mhi/ep/Makefile`
- Purpose: build definition for the MHI endpoint core.
- Important symbols/config: `mhi_ep.o` is composed from `main.o`, `mmio.o`, `ring.o`, `sm.o`.
- Dependencies/integration: all endpoint functionality is built into one module/object when `CONFIG_MHI_BUS_EP` is enabled.
- Study notes: the split maps cleanly to orchestration, MMIO helpers, ring handling, and state machine.

## `sources/bpf-next/drivers/bus/mhi/ep/internal.h`
- Purpose: private endpoint-core header. It defines endpoint MMIO offsets, interrupt register layout, internal ring/channel structs, and internal function prototypes.
- Important symbols: endpoint register aliases (`EP_MHICTRL`, `CHDB_LOWER_n()`), `struct mhi_ep_ring`, `struct mhi_ep_chan`, `enum mhi_ep_ring_type`, prototypes for ring/MMIO/state helpers.
- Dependencies/integration: layers endpoint-specific addressing and software structures on top of shared `../common.h` definitions.
- Risks/study notes: `mhi_ep_ring` is the key runtime object: it tracks cached host-ring content, DB offsets, interrupt moderation work, and started state. Many workers in `main.c` assume these fields are valid once `mhi_ep_ring_start()` has run.

## `sources/bpf-next/drivers/bus/mhi/ep/main.c`
- Purpose: main MHI endpoint bus implementation. It registers controllers and client drivers, drives host-facing state transitions, processes command/channel rings, creates per-channel MHI devices, and handles IRQ/workqueue orchestration.
- Important symbols: `mhi_ep_register_controller()/unregister_controller()`, `mhi_ep_power_up()/power_down()`, `mhi_ep_irq()`, `mhi_ep_send_event()` and completion helpers, `mhi_ep_process_cmd_ring()`, `mhi_ep_create_device()`, exported queue helpers like `mhi_ep_queue_skb()`.
- Dependencies/integration: uses MMIO/ring/state helpers from sibling files, Linux bus/device APIs, async read/write callbacks supplied by the transport controller, and the shared MHI protocol macros.
- Risks/study notes: channel pairing is hardcoded as UL even / DL odd, and device creation assumes adjacent channels share a name. There is heavy workqueue-based concurrency with `state_lock`, `event_lock`, per-channel locks, and a list spinlock; understanding which path owns `ring->rd_offset` vs `mhi_chan->rd_offset` is important. Error handling often degrades to SYS_ERR and host reset recovery rather than local repair.

## `sources/bpf-next/drivers/bus/mhi/ep/mmio.c`
- Purpose: endpoint-side MMIO accessor and interrupt-control layer.
- Important symbols: `mhi_ep_mmio_read/write/masked_*()`, interrupt mask helpers, `mhi_ep_mmio_get_*_base()`, `mhi_ep_mmio_get_db()`, `mhi_ep_mmio_init()`, `mhi_ep_mmio_reset()`.
- Dependencies/integration: called by endpoint core and ring code to discover host-programmed context bases, doorbells, and controller state.
- Risks/study notes: interrupt mask semantics are unusual: writing `1` enables and `0` disables. The file maintains software copies of channel interrupt masks/status in `mhi_cntrl->chdb[]`; later interrupt processing depends on those cached masks matching hardware writes.

## `sources/bpf-next/drivers/bus/mhi/ep/ring.c`
- Purpose: host-ring caching and endpoint ring bookkeeping for command, channel, and event rings.
- Important symbols: `mhi_ep_ring_start()`, `mhi_ep_update_wr_offset()`, `mhi_ep_ring_add_element()`, `mhi_ep_ring_reset()`, `mhi_ep_ring_addr2offset()`.
- Dependencies/integration: depends on transport callbacks (`read_sync`, `write_sync`), MMIO DB reads, context structures from cached host memory, and delayed work for event-ring interrupt moderation.
- Risks/study notes: ring caches are local mirrors of host memory, so correctness depends on `mhi_ep_cache_ring()` tracking wraparound accurately. Free-space calculation in `mhi_ep_ring_add_element()` is central to event production. Event rings are write-only from the endpoint perspective, so `__mhi_ep_cache_ring()` intentionally skips caching them.

## `sources/bpf-next/drivers/bus/mhi/ep/sm.c`
- Purpose: endpoint MHI state machine transitions and validation.
- Important symbols: `mhi_ep_check_mhi_state()`, `mhi_ep_set_mhi_state()`, `mhi_ep_set_m0_state()`, `mhi_ep_set_m3_state()`, `mhi_ep_set_ready_state()`.
- Dependencies/integration: uses MMIO status writes, endpoint event-sending helpers, and channel suspend/resume hooks.
- Risks/study notes: allowed transitions are intentionally narrow: `RESET->READY`, `READY/M3->M0`, `M0->M3`, plus `SYS_ERR` from anywhere. M1/M2 are explicitly unsupported. READY transition checks host-visible `MHISTATUS`, so host/endpoint register ownership assumptions matter.

## `sources/bpf-next/drivers/bus/mhi/host/Kconfig`
- Purpose: host-side MHI stack configuration.
- Important symbols/config: `CONFIG_MHI_BUS`, optional `CONFIG_MHI_BUS_DEBUG`, and `CONFIG_MHI_BUS_PCI_GENERIC`.
- Dependencies/integration: `CONFIG_MHI_BUS_DEBUG` requires `DEBUG_FS`; generic PCI controller support depends on both MHI bus and PCI.
- Study notes: this file cleanly separates transport-agnostic host core from a generic PCI transport/controller implementation.

## `sources/bpf-next/drivers/bus/mhi/host/Makefile`
- Purpose: build rules for the host-side MHI stack.
- Important symbols/config: host core `mhi.o` is built from `init.o main.o pm.o boot.o`, with optional `debugfs.o`; PCI generic controller builds as `mhi_pci_generic.o` from `pci_generic.o`.
- Dependencies/integration: maps directly to the Kconfig symbols from the host subtree.
- Study notes: `boot.o` is part of the core object, so firmware-loading support is not PCI-specific.

## `sources/bpf-next/drivers/bus/mhi/host/boot.c`
- Purpose: host-side boot and crashdump path for MHI devices. It manages BHI/BHIE firmware download, RDDM setup/download, fallback boot handling, and firmware-state transitions.
- Important symbols: `mhi_rddm_prepare()`, `mhi_download_rddm_image()`, `mhi_fw_load_bhi()/bhie()`, `mhi_alloc_bhi_buffer()/bhie_table()`, `mhi_fw_load_handler()`, `mhi_download_amss_image()`.
- Dependencies/integration: uses DMA-coherent buffers, firmware API, BHI/BHIE register programming, MHI PM state machine helpers, and controller policy fields like `seg_len`, `fbc_download`, `fw_image`, `edl_image`, `sbl_size`.
- Risks/study notes: boot flow is highly mode-dependent: plain BHI, segmented BHIE, or FBC staged load. Panic-time RDDM collection bypasses normal locking rules by design. Vector-table construction is binary-format sensitive and central to both firmware and ramdump transfers.

## `sources/bpf-next/drivers/bus/mhi/host/debugfs.c`
- Purpose: debugfs instrumentation for host MHI controllers: state summaries, ring/channel dumps, device listing, register dumps, device-wake control, and timeout tuning.
- Important symbols: show/open pairs for `states`, `events`, `channels`, `devices`, `regdump`, `device_wake`, `timeout_ms`; lifecycle hooks `mhi_create_debugfs()`, `mhi_destroy_debugfs()`, `mhi_debugfs_init()/exit()`.
- Dependencies/integration: depends on host core internal structs, debugfs, seq_file, and controller access helpers like `mhi_get_mhi_state()`, `mhi_read_reg()`, `mhi_device_get_sync()`.
- Risks/study notes: most views require the device to be active and will return `-ENODEV` otherwise. `device_wake` and `timeout_ms` are writable operational controls, not just observability surfaces. The file is a good map of which controller fields are considered operationally important enough to inspect live.
