## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-imc.c`
- Purpose: detects and registers OPAL IMC PMU units on PowerNV, maps nest counter memory, and exposes IMC mode/cmd control blocks through debugfs.
- Important symbols/config: `imc_pmu_create()`, `imc_get_mem_addr_nest()`, `opal_imc_counters_probe()`, `disable_nest_pmu_counters()`, `disable_core_pmu_counters()`, DT properties `type`, `size`, `offset`, `chip-id`, `base-addr`, `cb_offset`, constants like `IMC_TYPE_*` and `IMC_DOMAIN_*`.
- Dependencies: OF/DT parsing, OPAL counter stop calls, `init_imc_pmu()`, debugfs, CPU topology helpers, `phys_to_virt()` for firmware-provided counter memory.
- Integration role: probe walks all `IMC_DTB_UNIT_COMPAT` nodes, creates per-domain PMUs, exports nest control registers once under `arch_debugfs_dir/imc`, and suppresses IMC usage entirely in kdump kernels by stopping engines.
- Risks: cleanup is intentionally incomplete on shutdown and partial failures; debugfs writes directly modify BE64 control words in mapped firmware memory; `phys_to_virt()` assumes the counter memory is already mapped and valid.
- Study notes: nest PMUs are the only ones that get explicit memory mapping/debugfs control here; thread PMU registration is contingent on core PMU presence via `unregister_thread_imc()` rollback.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-irqchip.c`
- Purpose: implements an irqchip/irqdomain for OPAL firmware events so OPAL event bits can be handled as Linux IRQs.
- Important symbols/config: `opal_handle_events()`, `opal_interrupt()`, `opal_event_mask()/unmask()`, `opal_event_request()`, `opal_event_init()`, `MAX_NUM_EVENTS`, `last_outstanding_events`, `opal_event_irqchip.mask`.
- Dependencies: OPAL event polling/interrupt APIs, IRQ domain core, DT parsing of `/ibm,opal` `interrupts` or legacy `opal-interrupts`, `generic_handle_domain_irq()`.
- Integration role: creates a linear irqdomain for `"ibm,opal-event"`, maps OPAL event numbers to Linux IRQs, requests backing host IRQs from `/ibm,opal`, and wakes the OPAL poller when masked events become pending.
- Risks: event handling is split between interrupt context and poller context using `last_outstanding_events`; masking only updates a software bitmask, so ordering bugs could strand pending events until `opal_wake_poller()` runs.
- Study notes: supports both new-style standard DT IRQ descriptions and older `opal-interrupts`; handlers are level-only (`IRQ_TYPE_LEVEL_HIGH`) because OPAL keeps asserting until firmware state is cleared.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-kmsg.c`
- Purpose: registers a panic-time kmsg dumper that forces the OPAL console to flush buffered output.
- Important symbols/config: `kmsg_dump_opal_console_flush()`, `opal_kmsg_dumper`, `opal_kmsg_init()`, `KMSG_DUMP_PANIC`.
- Dependencies: kmsg dumper framework and `opal_flush_console(0)`.
- Integration role: small reliability hook so panic messages are more likely to reach the firmware-managed console after normal pollers stop.
- Risks: only handles panic dumps; non-panic reasons are ignored by design.
- Study notes: this file does not dump messages itself, it only flushes the firmware console path.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-lpc.c`
- Purpose: provides LPC I/O accessors for PowerNV, optionally installs special ISA I/O ops, and exposes raw LPC access through debugfs.
- Important symbols/config: `opal_lpc_in{b,w,l}()`, `opal_lpc_out{b,w,l}()`, `opal_lpc_io`, debugfs handlers `lpc_debug_read()/write()`, global `opal_lpc_chip_id`, DT `"ibm,power8-lpc"` with `"primary"` and optional `"ranges"`.
- Dependencies: OPAL LPC read/write calls, ISA bridge init, debugfs, endian conversion helpers, usercopy APIs.
- Integration role: during init finds the primary LPC bus, either uses direct MMIO (`isa_bridge_init_non_pci`) or installs OPAL-backed port I/O hooks via `ppc_pci_io`/`isa_io_special`.
- Risks: raw debugfs access is privileged but very powerful; endian handling is subtle and split by access size and kernel endianness; only one LPC bus is supported even though OPAL can address multiple.
- Study notes: debugfs `"fw"` supports 1/2/4-byte accesses, but `"io"`/`"mem"` force byte accesses; the comments explain the awkward OPAL BE32 packing semantics.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-memory-errors.c`
- Purpose: receives asynchronous OPAL memory error messages and converts affected physical pages into Linux `memory_failure()` events.
- Important symbols/config: `opal_memory_err_event()`, `handle_memory_error_event()`, work item `mem_error_work`, list `opal_memory_err_list`, message type `OPAL_MSG_MEM_ERR`.
- Dependencies: OPAL message notifier chain, workqueue API, page-size iteration, `memory_failure()`.
- Integration role: notifier runs in atomic context, copies messages into a private queue, and defers page offlining/poisoning to process context.
- Risks: only handles `RESILIENCE` and `DYN_DALLOC` event types; queued messages can be dropped if `kzalloc(..., GFP_ATOMIC)` fails; repeated page-by-page `memory_failure()` may be expensive for large ranges.
- Study notes: initialization is guarded by `opal_mem_err_nb_init`, so registration happens once.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-msglog.c`
- Purpose: exposes the OPAL in-memory console buffer as a readable sysfs binary attribute.
- Important symbols/config: `struct memcons`, `MEMCONS_MAGIC`, `memcons_copy()`, `memcons_init()`, `opal_msglog_attr`, `opal_msglog_init()/sysfs_init()`.
- Dependencies: DT property `"ibm,opal-memcons"`, `phys_to_virt()`, sysfs bin attributes, memory barriers, `memory_read_from_buffer()`.
- Integration role: caches the firmware memcons pointer during OPAL init and later publishes `/sys/firmware/opal/msglog`.
- Risks: relies on firmware-provided physical addresses and magic; wrap handling and position math are subtle; corruption is only partially detected (`out_pos > obuf_size`).
- Study notes: `memcons_get_size()` returns input plus output buffer sizes, but reads only the output side via `out_pos`.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-nvram.c`
- Purpose: wires OPAL NVRAM services into the platform `ppc_md` nvram hooks and initializes partition scanning.
- Important symbols/config: `opal_nvram_read()`, `opal_nvram_write()`, `opal_nvram_size()`, `nvram_size`, initcall `opal_nvram_init_log_partitions()`.
- Dependencies: OPAL NVRAM read/write APIs, DT node `"ibm,opal-nvram"` with `#bytes`, generic NVRAM partition helpers.
- Integration role: provides persistent storage access for platform consumers and sets up oops/log partitions.
- Risks: write path can busy-wait/sleep repeatedly and conditionally polls events; errors collapse to `-EIO`, losing OPAL-specific detail.
- Study notes: panic-path safety is explicit: busy retries use `mdelay()` when interrupts are off.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-power.c`
- Purpose: handles firmware-originated shutdown, reboot, EPOW, and DPO power-control messages.
- Important symbols/config: `detect_epow()`, `poweroff_pending()`, `opal_power_control_event()`, notifier blocks for `OPAL_MSG_SHUTDOWN`, `OPAL_MSG_EPOW`, `OPAL_MSG_DPO`, shutdown types `SOFT_OFF`/`SOFT_REBOOT`.
- Dependencies: OPAL EPOW/DPO query APIs, OPAL message notifiers, DT compatibility `"ibm,opal-v3-epow"`, orderly reboot/poweroff helpers.
- Integration role: registers notifiers during OPAL init, checks for already-pending power events, and translates firmware requests into orderly Linux actions.
- Risks: nonzero/unknown shutdown subtype is logged and ignored; EPOW filtering logic is class-specific and easy to misread.
- Study notes: EPOW/DPO support is detected from `/ibm,opal/epow`; SHUTDOWN notifier is always registered.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-powercap.c`
- Purpose: publishes OPAL powercap handles as sysfs attributes under an `opal/powercap` kobject.
- Important symbols/config: `struct powercap_attr`, `powercap_show()/store()`, `powercap_add_attr()`, `pcaps`, DT `"ibm,opal-powercap"` and child properties `powercap-min`, `powercap-max`, `powercap-current`.
- Dependencies: OPAL async token/completion APIs, sysfs groups, OF child iteration, `opal_get_powercap()` / `opal_set_powercap()`.
- Integration role: converts firmware handles from DT into per-node sysfs groups with read-only min/max and read-write current limits.
- Risks: allocation/creation error paths free memory but do not explicitly remove any already-created sysfs groups; serialized by a single mutex, so slow firmware calls block all powercap attributes.
- Study notes: the DT numeric properties are treated as firmware handles, not literal cap values.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-prd.c`
- Purpose: implements the userspace-facing OPAL PRD misc device for runtime diagnostics, message exchange, SCOM access, and reserved-memory mmap.
- Important symbols/config: `/dev/opal-prd` via `opal_prd_dev`, queue types `struct opal_prd_msg_queue_item`, `opal_prd_open()/read()/write()/ioctl()/mmap()`, notifier `opal_prd_msg_notifier()`, ioctls `OPAL_PRD_GET_INFO`, `OPAL_PRD_SCOM_READ/WRITE`.
- Dependencies: OPAL PRD message API, OPAL message notifiers `OPAL_MSG_PRD`/`PRD2`, miscdevice, waitqueues/poll, DT `/reserved-memory` children labeled `ibm,prd-label`, XSCOM OPAL calls.
- Integration role: bridges firmware PRD messages to userspace and permits controlled mapping of firmware-designated reserved regions.
- Risks: single-open enforced by `atomic_xchg`; queued messages are reinserted at head on short user buffers/copy faults; range validation trusts DT reserved-memory labels and only checks containment/overflow.
- Study notes: `release()` always sends a `FINI` message to firmware; `mmap` uses raw PFN remap after validation, so ABI expectations with userspace are tight.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-psr.c`
- Purpose: exposes OPAL power-shift-ratio controls as individual sysfs files.
- Important symbols/config: `psr_show()/store()`, `psr_attrs`, `psr_kobj`, child DT properties `handle` and `label`, compatible `"ibm,opal-power-shift-ratio"`.
- Dependencies: OPAL async token APIs and power shift ratio getters/setters, sysfs file creation, OF child iteration.
- Integration role: creates `/sys/firmware/opal/psr/<label>` read-write knobs backed by OPAL async RPCs.
- Risks: one bad child property aborts init and tears down the kobject; no per-file cleanup is visible for partial success.
- Study notes: unlike powercap, there is no grouping layer; each child becomes a flat file named by DT `"label"`.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-rtc.c`
- Purpose: converts OPAL RTC/TPO capability into an `opal-rtc` platform device and provides boot-time RTC read support.
- Important symbols/config: `opal_to_tm()`, `opal_get_boot_time()`, `opal_time_init()`, tokens `OPAL_RTC_READ` and `OPAL_READ_TPO`.
- Dependencies: OPAL RTC read API, BCD conversion, rtc core helpers, OF platform device creation.
- Integration role: early boot timestamp acquisition plus deferred device creation so a higher-level RTC driver can bind.
- Risks: boot-time read busy-loops with `mdelay()` and optional `opal_poll_events()`; if firmware lacks the `/ibm,opal/rtc` node but has tokens, a synthetic platform device is registered.
- Study notes: date/time fields are BCD-encoded in OPAL format, with no weekday data.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-secvar.c`
- Purpose: supplies `secvar_operations` backed by OPAL secure variable calls and registers them via a platform driver.
- Important symbols/config: `opal_status_to_err()`, `opal_get_variable()`, `opal_get_next_variable()`, `opal_set_variable()`, `opal_secvar_format()`, `opal_secvar_max_size()`, `opal_secvar_ops`.
- Dependencies: OPAL secure variable tokens (`GET`, `GET_NEXT`, `ENQUEUE_UPDATE`), DT `"ibm,secvar-backend"` properties `format` and `max-var-size`, generic secure variable framework `set_secvar_ops()`.
- Integration role: acts as the platform-specific backend used by the generic secure-variable layer once probe verifies OPAL token support.
- Risks: default unmapped OPAL statuses collapse to `-EINVAL`; format probing assumes the compatible node exists and is available.
- Study notes: size parameters are converted to/from BE64 in-place before and after firmware calls.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-sensor-groups.c`
- Purpose: exposes OPAL sensor-group operations and exports `sensor_group_enable()` for other kernel users.
- Important symbols/config: `sensor_group_enable()`, `sg_store()`, `ops_info[]` currently containing only `OPAL_SENSOR_GROUP_CLEAR`, `struct sensor_group`, `struct sg_attr`.
- Dependencies: OPAL async completion APIs, sysfs groups, DT `"ibm,opal-sensor-group"` children with `ops`, `sensor-group-id`, optional `ibm,chip-id`.
- Integration role: builds `/sys/firmware/opal/sensor_groups/<group>/clear` style controls from DT-declared capabilities.
- Risks: current userspace interface only accepts writing `1` to clear; partial init cleanup mirrors other OPAL sysfs code and may leak created sysfs groups on mid-loop failure.
- Study notes: attribute set is data-driven from firmware op codes, but only a single operation is implemented in `ops_info[]` here.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-sensor.c`
- Purpose: provides exported helpers to synchronously read OPAL sensor values as 32-bit or 64-bit quantities and instantiates an `opal-sensor` platform device.
- Important symbols/config: `opal_get_sensor_data()`, `opal_get_sensor_data_u64()`, `opal_sensor_init()`, fallback from `OPAL_SENSOR_READ_U64` to 32-bit reads.
- Dependencies: OPAL sensor read APIs, async completion framework, DT `/ibm,opal/sensors`.
- Integration role: common kernel API for platform sensor drivers and platform-device setup entry point.
- Risks: async completion stores data through firmware-populated stack locals; `OPAL_WRONG_STATE` is mapped specially to `-EIO`, other statuses go through `opal_error_code()`.
- Study notes: 64-bit support is optional and gracefully downgraded.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-sysparam.c`
- Purpose: publishes OPAL system parameters as sysfs files under `/sys/firmware/opal/sysparams`.
- Important symbols/config: `struct param_attr`, shared `param_data_buf`, `opal_get_sys_param()`, `opal_set_sys_param()`, `sys_param_show()/store()`, `MAX_PARAM_DATA_LEN`, DT `/ibm,opal/sysparams` with `param-name`, `param-id`, `param-len`, `param-perm`.
- Dependencies: OPAL async get/set parameter APIs, sysfs, OF array/string parsing, a global mutex to serialize firmware buffer usage.
- Integration role: turns firmware-described system parameters into raw byte-oriented sysfs files with per-parameter modes derived from `param-perm`.
- Risks: store path truncates writes above 64 bytes but still programs `attr->param_size`; sysfs read/write are binary-ish memcpy operations, not textual conversion; the allocated `attr` array is not retained for later teardown.
- Study notes: permissions map to `OPAL_SYSPARAM_READ/WRITE/RW` low bits only.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-tracepoints.c`
- Purpose: controls OPAL call tracepoint enablement and emits guarded entry/exit trace events without recursion.
- Important symbols/config: `opal_tracepoint_key` or `opal_tracepoint_refcount`, `opal_tracepoint_regfunc()/unregfunc()`, per-CPU `opal_trace_depth`, `__trace_opal_entry()`, `__trace_opal_exit()`.
- Dependencies: jump labels or TOC-resident refcount, per-CPU state, `trace_opal_entry/exit()` tracepoints.
- Integration role: low-level instrumentation hook for OPAL call wrappers/assembly paths.
- Risks: entry/exit deliberately disable local IRQs and manipulate preemption asymmetrically around trace calls; correctness depends on pairing and recursion depth discipline.
- Study notes: non-`CONFIG_JUMP_LABEL` build optimizes for a single TOC load instead of static keys.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-wrappers.S`
- Purpose: provides the assembly wrapper `__opal_call` that transitions from Linux into OPAL firmware and restores machine state on return.
- Important symbols/config: `__opal_call`, stack parameters `STK_PARAM(R11)` for opcode and `STK_PARAM(R12)` for saved MSR, `opal_return`, HSRR0/HSRR1 programming, endian-specific MSR restore path.
- Dependencies: PowerPC low-level ABI, hypervisor return (`hrfid`), TOC loading, symbols `opal` and `opal_return`.
- Integration role: this is the binary boundary for OPAL ABI calls used by higher-level C wrappers; it loads the firmware entry/TOC pair and returns with the proper endianness/Toc restored.
- Risks: endian restore is architecture-sensitive and uses raw opcodes in LE builds; any stack-layout mismatch with C glue would break the firmware ABI.
- Study notes: comments document the register contract; OPAL return always comes back big-endian and may need explicit MSR restoration.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-xscom.c`
- Purpose: exposes raw OPAL XSCOM access per chip through debugfs.
- Important symbols/config: `opal_scom_unmangle()`, `opal_scom_read()/write()`, `scom_debug_read()/write()`, `scom_debug_init_one()`, debugfs tree `scom/<chip>/{devspec,access}`.
- Dependencies: OPAL XSCOM read/write calls, debugfs, OF chip discovery via `"scom-controller"`, `of_get_ibm_chip_id()`.
- Integration role: diagnostic/debug path for service tooling or developers to inspect SCOM registers.
- Risks: address mangling exists solely to work around debugfs offset semantics and is easy to misuse; debugfs raw access can change hardware state; return codes are flattened to `-EIO`.
- Study notes: the file interface uses 8-byte aligned offsets/counts, with file offset translated into register index.

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal.c`
- Purpose: central PowerNV OPAL runtime layer handling firmware discovery, message dispatch, console I/O, sysfs export, async poller lifecycle, machine-check/HMI integration, and many subsystem initializations.
- Important symbols/config: global `opal` base/entry/size, `opal_kobj`, `opal_node`, notifier array `opal_msg_notifier_head[]`, poller thread `kopald`, `opal_message_init()`, `opal_handle_events()`, `opal_message_notifier_register()`, `opal_put_chars()/flush`, `opal_machine_check()`, `opal_init()`, `opal_shutdown()`, `opal_error_code()`, SG helpers `opal_vmalloc_to_sg_list()/opal_free_sg_list()`.
- Dependencies: DT `/ibm,opal` scan, OPAL event IRQs, OPAL async completion layer, many OPAL submodules (`msglog`, `sysparam`, `powercap`, `psr`, `sensor_groups`, `power_control`, `secvar`, etc.), PowerPC machine-check/HMI infrastructure, sysfs/debug infrastructure.
- Integration role: this is the platform hub. It sets up the OPAL message IRQ path, background poller, exported firmware regions, power/error hooks, console plumbing, and child platform devices.
- Risks: queued OPAL messages are bounded (`OPAL_MSG_QUEUE_MAX`), so early notifiers can miss excess messages; init chains many subsystems with partial-failure tolerance, making cleanup asymmetric; machine-check recovery logic mixes firmware status, signal delivery, and hard reboot fallback.
- Study notes: message delivery replays queued messages on notifier registration; `opal_export_attrs()` exposes firmware memory regions into sysfs using DT-described address/size pairs, which is ABI-relevant and security-sensitive.

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci-ioda-tce.c`
- Purpose: implements TCE/IOMMU table allocation, multilevel TCE traversal, map/unmap helpers, and iommu-table/group link management for PowerNV IODA PHBs.
- Important symbols/config: `pnv_ioda_parse_tce_sizes()`, `pnv_pci_setup_iommu_table()`, `pnv_tce()`, `pnv_tce_build()/free()/get()/xchg()`, `pnv_pci_ioda2_table_alloc_pages()/free_pages()`, `pnv_pci_link_table_and_group()` and unlink counterpart.
- Dependencies: generic IOMMU/TCE structures, OF property `"ibm,supported-tce-sizes"`, node-local page allocation, PowerNV table-group bookkeeping.
- Integration role: lower-level memory-management backend used by `pci-ioda.c` to back DMA windows and VFIO/user-managed tables.
- Risks: multilevel allocation/free is recursive and depends on embedded read/write flag bits in child pointers; allocation failure paths are careful but intricate; some APIs assume `index - it_offset` is valid.
- Study notes: `it_userspace` can mirror the hardware table for userspace ownership; direct vs indirect table sizing is computed from window size, page shift, and levels.

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci-ioda.c`
- Purpose: main PowerNV IODA PCI/PCIe implementation covering PHB discovery, PE allocation/configuration, MMIO segmentation, DMA window setup, MSI domains, EEH freeze handling, debugfs diagnostics, and controller ops.
- Important symbols/config: PE lifecycle (`pnv_ioda_alloc_pe/free_pe`, `pnv_ioda_configure_pe/deconfigure_pe`, `pnv_ioda_setup_dev_PE`, `pnv_ioda_setup_bus_PE`), DMA/TCE setup (`pnv_pci_ioda2_setup_dma_pe`, bypass handling), MSI domain plumbing (`pnv_msi_irq_chip`, `pnv_irq_domain_ops`), init entry `pnv_pci_init_ioda_phb()`, controller ops tables, flags like `PNV_IODA_PE_*`, model/type enums.
- Dependencies: OPAL PCI APIs for PE/PELTV/MMIO/DMA/MSI control, generic PCI core, IOMMU layer, OF PHB properties (`ibm,opal-phbid`, `ibm,opal-num-pes`, `ibm,opal-m64-window`, MSI ranges), EEH, debugfs.
- Integration role: this is the core platform PCI backend for IODA2/IODA3/NPU OpenCAPI PHBs. It binds firmware-defined segmentation and isolation concepts into Linux PCI buses/devices and DMA/MSI subsystems.
- Risks: state machine is large and highly interdependent; hotplug/EEH/SR-IOV paths reuse and mutate PE structures, so stale `pdn->pe_number` or device counts are a real concern; M64 window and bypass logic encode PHB-model-specific assumptions.
- Study notes: root and reserved PEs are pre-reserved; M64 resources can force PE selection/compound PEs; VFIO ownership paths explicitly tear down and later restore default DMA windows.

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci-sriov.c`
- Purpose: PowerNV-specific SR-IOV support that maps each VF into its own PE by reshaping IOV BAR allocation and programming M64 window mappings.
- Important symbols/config: `pnv_pci_ioda_fixup_iov_resources()`, `pnv_pci_iov_resource_alignment()`, `pnv_pci_vf_assign_m64()/release_m64()`, `pnv_pci_vf_resource_shift()`, `pnv_ioda_setup_vf_PE()`, `pnv_pci_sriov_enable()/disable()`, `struct pnv_iov_data`.
- Dependencies: IODA PE allocator, OPAL M64 window APIs, PCI SR-IOV resource helpers, per-device `archdata.iov_data`, VF PDN creation/removal helpers.
- Integration role: hooks into PCI core fixup/alignment/enable/disable phases to coerce PF IOV BARs into a layout compatible with firmware MMIO-to-PE mapping rules.
- Risks: behavior depends on M64 window availability and PHB type; segmented-window shifting creates reserved “holes” in the parent resource tree; single-mode mapping consumes many M64 BARs and can fail under resource pressure.
- Study notes: the file’s long comment is essential context: most of the complexity exists because SR-IOV BAR size/alignment rules do not naturally match the IODA MBT hardware model.

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci.c`
- Purpose: common PowerNV PCI helpers for slot/power APIs, config-space access through OPAL, EEH-aware config checking, PHB diagnostic dump formatting, top-level PCI init, and iommu-table allocation.
- Important symbols/config: exported APIs `pnv_pci_get_slot_id()`, `pnv_pci_get_device_tree()`, `pnv_pci_get_presence_state()/get_power_state()/set_power_state()`, config ops `pnv_pci_cfg_read()/write()`, `pnv_pci_ops`, `pnv_pci_dump_phb_diag_data()`, `pnv_pci_init()`.
- Dependencies: OPAL PCI config/power/device-tree APIs, EEH framework, PHB-specific diagnostic record layouts (`OpalIoPhb*ErrorData`), PowerNV PHB initialization routines from `pci-ioda.c`.
- Integration role: provides the generic `pci_ops` used by PowerNV host bridges and dispatches platform PCI initialization based on compatible PHB nodes.
- Risks: config-read error handling relies on EEH state checks and magic all-ones values; slot ID lookup walks DT parents and mixes node refcount drops in-loop, so it is subtle to audit.
- Study notes: `pnv_pci_init()` explicitly disables PCIe portbus services on PowerNV to avoid conflicts with firmware/platform assumptions.

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci.h`
- Purpose: shared internal header defining PowerNV PHB/PE data structures, flags, SR-IOV tracking state, and internal PCI/IOMMU helper prototypes.
- Important symbols/config: `enum pnv_phb_type`, `enum pnv_phb_model`, `struct pnv_ioda_pe`, `struct pnv_phb`, `struct pnv_iov_data`, PE flags `PNV_IODA_PE_*`, constants `MAX_M64_BARS`, `POWERNV_IOMMU_*`, helpers `pnv_pci_is_m64()` and `pnv_pci_is_m64_flags()`.
- Dependencies: Linux IOMMU, MSI bitmap, PCI core, platform-specific structs like `pci_controller`.
- Integration role: contract layer between `pci.c`, `pci-ioda.c`, `pci-sriov.c`, and `pci-ioda-tce.c`.
- Risks: several structures embed ownership/lifetime-sensitive pointers (`pdev`, `pbus`, `parent_dev`, `table_group`) that multiple code paths mutate; comments warn that resource flags alone cannot reliably classify M64 mappings.
- Study notes: `pnv_ioda_pe` is the key isolation object spanning PCI identification, DMA, MSI, and compound-PE relationships.

## `sources/bpf-next/arch/powerpc/platforms/powernv/powernv.h`
- Purpose: small internal platform header collecting PowerNV-local init hooks and cross-file prototypes not housed in generic `asm/powernv.h`.
- Important symbols/config: prototypes for `pnv_pci_init()/shutdown()`, `pnv_lpc_init()`, OPAL event helpers, `pnv_platform_error_reboot()`, memcons helpers, optional SMP and PCI stubs under config guards.
- Dependencies: generic asm PowerNV header and build-time config options.
- Integration role: lightweight glue so platform source files can call each other without exposing these declarations more broadly.
- Risks: minimal; mostly interface definition.
- Study notes: memcons helper declarations tie this header to `opal-msglog.c`, and OPAL event prototypes tie it to `opal-irqchip.c`/`opal.c`.
