## `sources/bpf-next/drivers/media/pci/intel/ipu3/ipu3-cio2.c`
- Purpose: full Intel IPU3 CIO2 PCI capture driver, spanning DMA/FBPT programming, CSI-2 receiver setup, VB2 buffer lifecycle, V4L2 video/subdev exposure, async sensor binding, and PCI/PM entry points.
- Important symbols: `formats[]` maps media-bus codes to CIO2 fourcc/MIPI type; `cio2_find_format()` and `cio2_bytesperline()` normalize format state; FBPT helpers (`cio2_fbpt_*`) build DMA-visible frame buffer pointer tables with dummy pages/LOPs as a safety net; `cio2_hw_init()`/`cio2_hw_exit()` program register blocks and DMA channel 0.
- Dependencies: Linux PCI/DMA/runtime-PM APIs, media controller/V4L2/videobuf2, fwnode parsing, and `ipu_bridge_*` helpers for firmware graph or SSDB-derived sensor topology.
- Integration role: bridges remote camera sensor subdevs to one CIO2 queue per CSI2 port, exposes `/dev/videoX` plus `/dev/v4l-subdevX`, validates sink/source format agreement, and converts completed DMA frames into VB2 completion plus `V4L2_EVENT_FRAME_SYNC`.
- Risks: heavy hardware coupling through magic constants and register writes; queueing relies on local IRQ disable to avoid FBPT starvation; `cio2_buffer_done()` trusts DMA-updated FBPT state; suspend/resume rearranges circular FBPT entries and can halt capture if validity bits or ordering are wrong.
- Study notes: trace `cio2_vb2_start_streaming()` → `cio2_hw_init()` → `v4l2_subdev_call(..., s_stream, 1)` for bring-up; trace `cio2_irq()`/`cio2_irq_handle_once()` for completion and error paths; note the separation between subdev mbus format and video-node pixel format.

## `sources/bpf-next/drivers/media/pci/intel/ipu3/ipu3-cio2.h`
- Purpose: shared ABI/header for the IPU3 CIO2 driver, defining device/queue/buffer structs, FBPT entry layout, register offsets/bitfields, limits, and small helpers.
- Important symbols: `struct cio2_device`, `struct cio2_queue`, `struct cio2_buffer`; `struct cio2_fbpt_entry` is packed and mirrors the DMA-consumed table format; constants like `CIO2_MAX_LOPS`, `CIO2_MAX_BUFFERS`, `CIO2_NUM_PORTS`, `CIO2_DMA_CHAN`, and extensive `CIO2_REG_*`/bit macros define the hardware contract.
- Dependencies: kernel DMA/PAGE primitives and V4L2/media/vb2 types; the header assumes external definitions for PCI, async notifier, and media graph helpers.
- Integration role: centralizes the memory/register ABI used by `ipu3-cio2.c`; any mismatch here changes DMA programming, interrupt decoding, or media-entity topology.
- Risks: packed unioned FBPT structure is layout-sensitive; register macros encode non-obvious interrupt/DMA bit mappings; queue sizing (`PAGE_SIZE / 16 / CIO2_MAX_LOPS`) quietly constrains ring depth.
- Study notes: read this before the `.c` file; the interrupt bit macros and FBPT layout explain most of the low-level code paths.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/Kconfig`
- Purpose: top-level build option for the Intel IPU6 driver family.
- Important configuration: `CONFIG_VIDEO_INTEL_IPU6` is tristate, depends on `ACPI || COMPILE_TEST`, `VIDEO_DEV`, `X86 && HAS_DMA`, and permissively on `IPU_BRIDGE || !IPU_BRIDGE`; it selects `AUXILIARY_BUS`, `IOMMU_IOVA`, V4L2 subdev/media-controller infrastructure, `VIDEOBUF2_DMA_SG`, and `V4L2_FWNODE`.
- Dependencies: this is the feature gate for both the core IPU6 driver and ISYS module built in the Makefile.
- Integration role: ensures the platform has the bus, DMA/IOMMU, and media framework pieces required by the code below.
- Risks: hard x86/DMA dependency means no generic portability; the `IPU_BRIDGE || !IPU_BRIDGE` dependency is effectively always true and mainly documents optional bridge support.
- Study notes: use this with `Makefile` to understand module split and mandatory subsystem selections.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/Makefile`
- Purpose: defines the object composition for the IPU6 core and ISYS modules.
- Important configuration: `intel-ipu6-y` builds the PCI/core stack (`ipu6.o`, bus, DMA, MMU, buttress, CPD, FW-com); `intel-ipu6-isys-y` builds the input-system stack (CSI2, FW-isys, video/queue/subdev, PHY backends).
- Dependencies: both final modules are gated by `CONFIG_VIDEO_INTEL_IPU6`.
- Integration role: shows the architectural split: core/services in `intel-ipu6.ko`, capture pipeline in `intel-ipu6-isys.ko`.
- Risks: object ordering can matter for symbol resolution and init expectations, especially for exported helpers across core/ISYS.
- Study notes: good roadmap for reading order; the provided subset covers most reusable core plumbing and several ISYS backends.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-bus.c`
- Purpose: wraps IPU6 internal subsystems as Linux auxiliary devices and attaches a runtime-PM power domain around them.
- Important symbols: `ipu6_bus_initialize_device()` allocates/init auxiliary devices; `ipu6_bus_add_device()` publishes them and tracks them on `isp->devices`; `ipu6_bus_del_devices()` tears all down; PM domain hooks call `ipu6_buttress_power()` around `pm_generic_runtime_suspend/resume`.
- Dependencies: auxiliary bus, runtime PM, PCI-parented `struct ipu6_device`, and buttress power-control callbacks.
- Integration role: decouples sub-drivers like ISYS/PSYS from the monolithic PCI device while still sharing ISP state, MMU, firmware, and power sequencing.
- Risks: suspend path resumes the child if buttress power-down fails, returning `-EBUSY`/`-EIO`; lifetime depends on the `auxiliary_device` release callback freeing both `pdata` and wrapper.
- Study notes: this is the glue between PCI core code and per-function drivers; read together with `ipu6-bus.h`.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-bus.h`
- Purpose: declares the auxiliary-device wrapper and aux-driver callback contract for IPU6 subsystems.
- Important symbols: `struct ipu6_bus_device` stores auxiliary device state plus shared MMU/firmware/package-directory pointers; `struct ipu6_auxdrv_data` defines optional fast/threaded ISR hooks and whether to wake the IRQ thread.
- Dependencies: auxiliary bus, list management, SG tables, and forward declarations for firmware, MMU, buttress, and main device types.
- Integration role: common handoff structure passed across DMA, firmware, buttress, and ISYS/PSYS code.
- Risks: several fields are ownership-sensitive (`pdata`, `fw_sgt`, `pkg_dir`); misuse can break firmware loading or DMA teardown.
- Study notes: `to_ipu6_bus_device()`, `auxdev_to_adev()`, and `ipu6_bus_get_drvdata()` are the main navigation helpers through the stack.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-buttress.c`
- Purpose: implements the IPU6 “buttress” control plane: CSE IPC/reset/authentication, interrupt fanout, device power transitions, firmware image mapping, TSC sync/readout, and buttress initialization.
- Important symbols: `ipu6_buttress_ipc_reset()` runs a multi-phase CSR handshake with secure firmware; `ipu6_buttress_ipc_send_bulk()` serializes commands/responses with completions and validity open/close; `ipu6_buttress_isr()` dispatches buttress IRQs to aux devices and handles CSE events; `ipu6_buttress_power()` programs frequency/QoS registers and polls power state.
- Dependencies: buttress/platform register headers, completions/mutexes, runtime PM, DMA/SG mapping helpers, and aux-driver ISR callbacks from `ipu6_bus_device`.
- Integration role: this is the shared control substrate under ISYS/PSYS, especially for power, secure-boot/authentication, firmware delivery, and interrupt demux.
- Risks: protocol-heavy code with many timeouts/retries and secure/non-secure branches; IPC reset is sensitive to exact CSR bit semantics; authentication depends on `psys->pkg_dir_dma_addr`; IRQ loop guards against interrupt storms via `BUTTRESS_MAX_CONSECUTIVE_IRQS`.
- Study notes: secure mode gates many paths; trace `ipu6_buttress_init()` to see ref-clock discovery, IRQ enable, and IPC reset; `ipu6_buttress_map_fw_image()` plus CPD/package-dir code explain firmware loading flow.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-buttress.h`
- Purpose: public interface and state definitions for the buttress control block.
- Important symbols: `struct ipu6_buttress_ctrl` encapsulates per-subdevice power-control register fields; `struct ipu6_buttress_ipc` stores IPC register addresses, completions, and NACK decoding; `struct ipu6_buttress` groups mutexes, constraint list, cached WDT, suspend flag, and reference clock.
- Dependencies: completions, mutexes, IRQ types, SG tables, and forward declarations for device/bus-device.
- Integration role: exposes the services used by bus PM, firmware loading, authentication, IRQ handling, and CSI port setup.
- Risks: API consumers must respect secure/non-secure behavior and DMA mapping ownership; `ref_clk` feeds later PHY and TSC conversions.
- Study notes: the prototypes here map directly to the major control-plane stages: power, auth, TSC, ISR, init/exit.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-cpd.c`
- Purpose: validates IPU6 CPD firmware containers and builds the package-directory blob consumed by secure firmware/authentication flows.
- Important symbols: `ipu6_cpd_get_entry()`/`*_manifest`/`*_metadata`/`*_moduledata` index CPD sections; metadata helpers read component IDs/versions; `ipu6_cpd_parse_module_data()` converts module-data entries into `_IUPKDR_` package-directory entries; `ipu6_cpd_validate_*()` checks CPD, metadata, and moduledata bounds/markers.
- Dependencies: CPD structure definitions, DMA alloc/sync helpers, and bus-device firmware SG state.
- Integration role: bridges raw firmware image layout to the package-directory DMA buffer later referenced by buttress authentication.
- Risks: extensive trust in packed on-disk structures; size arithmetic and offsets must remain exact; component count/version limits are enforced but only for visible metadata layout.
- Study notes: the package directory reserves space for 16 entries total and then appends manifest + metadata; validation order is CPD header → metadata → moduledata.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-cpd.h`
- Purpose: defines the CPD on-disk/on-memory structures, image-type constants, and package-directory-related limits.
- Important symbols: `struct ipu6_cpd_hdr`, `struct ipu6_cpd_ent`, `struct ipu6_cpd_module_data_hdr`, metadata component variants for IPU6 vs IPU6SE, and `struct ipu6_cpd_client_pkg_hdr`.
- Dependencies: used by CPD parsing/validation and implicitly by firmware/authentication code.
- Integration role: ABI contract for firmware container parsing; `isp->cpd_metadata_cmpnt_size` selects between metadata variants at runtime.
- Risks: all structures are `__packed`; header-length differences between IPU6 and IPU6SE are documented but not abstracted here.
- Study notes: this file is mostly firmware ABI, not driver policy; constants like `IPU6_CPD_METADATA_IMAGE_TYPE_MAIN_FIRMWARE` explain validation checks in `ipu6-cpd.c`.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-dma.c`
- Purpose: implements IPU6-specific DMA memory allocation and SG mapping on top of the IPU6 MMU/IOMMU aperture rather than plain host DMA addresses.
- Important symbols: `ipu6_dma_alloc()` allocates pages, host-DMA maps them, maps them again into IPU6 IOVA space, vmaps them, and records `vm_info`; `ipu6_dma_free()` reverses that; `ipu6_dma_map_sg()`/`ipu6_dma_unmap_sg()` remap scatterlists into IPU6 IOVAs; sync helpers flush CPU cache lines.
- Dependencies: Linux page allocation, `dma_map_page_attrs`, IOVA allocator, `ipu6_mmu_map/unmap/iova_to_phys`, and `sys->mmu`.
- Integration role: core memory service used by firmware-comms buffers, package-directory creation, and firmware image mapping.
- Risks: cache maintenance is explicit and easy to miss; SG mapping rejects non-zero `sg->offset`; error returns are mixed (`ipu6_dma_map_sg()` returns `0` on allocation/map failure, not always negative); `vm_info` lookup is linear through `vma_list`.
- Study notes: the driver treats IPU6-visible DMA addresses as MMU IOVAs, not raw PCI DMA addresses; follow `ipu6_dma_alloc()` carefully to understand the two-layer mapping.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-dma.h`
- Purpose: public declarations for the IPU6 DMA/MMU mapping helpers.
- Important symbols: `struct ipu6_dma_mapping` holds MMU info plus IOVA domain; API covers cache sync, contiguous alloc/free, mmap, and SG/SG-table map/unmap.
- Dependencies: IOVA, scatterlist, and `ipu6_bus_device`.
- Integration role: small interface layer consumed by buttress, CPD, and FW-comms code.
- Risks: callers must understand that returned DMA handles are IPU6 IOVAs and must use matching unmap/sync helpers.
- Study notes: this header is intentionally thin; the semantics live in `ipu6-dma.c`.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-com.c`
- Purpose: builds and manages the shared syscom queue infrastructure used for host↔firmware messaging.
- Important symbols: private `struct ipu6_fw_sys_queue` and `struct ipu6_fw_syscom_config` describe the firmware-visible ring layout; `ipu6_fw_com_prepare()` allocates one big DMA buffer containing config, queue descriptors, specific FW config, and queue payload storage; `ipu6_fw_com_open()/close()/ready()/release()` control lifecycle; send/recv token helpers manipulate queue pointers stored in device DMEM/register memory.
- Dependencies: IPU6 DMA allocator, IO register access, size/overflow helpers, and caller-supplied `cell_ready`/`cell_start` hooks.
- Integration role: generic transport layer reused by the ISYS firmware client in this subset and likely PSYS elsewhere.
- Risks: queue correctness depends on shared host/FW understanding of ring layout and pointer registers; close only posts an inactive command and actual teardown waits for firmware quiescence; no locking in token helpers, so higher layers must serialize as needed.
- Study notes: the queue size is `configured_size + 1`, leaving one slot empty to distinguish full vs empty; `BUTTRESS_FW_BOOT_PARAM_REG` is the boot-time handoff channel.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-com.h`
- Purpose: public interface for the firmware communication layer.
- Important symbols: `struct ipu6_fw_syscom_queue_config` and `struct ipu6_fw_com_cfg` define queue counts, token sizes, DMEM offset, FW-specific config blob, and cell callbacks; exported APIs cover prepare/open/ready/close/release plus token accessors.
- Dependencies: forward declarations only; concrete queue/token ABI stays private to the `.c`.
- Integration role: lets higher-level drivers configure syscom without embedding queue allocator details.
- Risks: callers must supply consistent queue counts/sizes and valid cell callbacks, or `ipu6_fw_com_prepare()` will fail/return `NULL`.
- Study notes: `SYSCOM_BUTTRESS_FW_PARAMS_ISYS_OFFSET` shows ISYS uses buttress boot params offset 0.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-isys.c`
- Purpose: ISYS-specific client of the generic FW-comms layer, including queue layout setup, proxy writes, stream command submission, and firmware open/close sequencing.
- Important symbols: `ipu6_fw_isys_send_proxy_token()` sends register-proxy requests and polls for matching responses; `ipu6_fw_isys_complex_cmd()`/`simple_cmd()` enqueue stream commands; `ipu6_isys_fwcom_cfg_init()` computes per-queue token sizes/counts and FW buffer partitioning; `ipu6_fw_isys_init()` prepares and opens FW-comms, then waits for `SYSCOM_STATE_READY`.
- Dependencies: FW-comms APIs, ISYS platform data, cache flush for payload buffers, and queue/token ABI from `ipu6-fw-isys.h`.
- Integration role: adapts generic syscom transport to the ISYS firmware ABI and stream model.
- Risks: proxy response polling is busy-wait-ish with fixed timeout; `ipu6_fw_isys_close()` temporarily nulls `isys->fwcom` under spinlock and restores it only on release timeout; `ipu6_isys_fwcom_cfg_init()` allocates FW config objects with devm but returns no error to `ipu6_fw_isys_init()` if the helper call result is ignored.
- Study notes: queue numbering is important: proxy queue first, then one dev queue, then per-stream message queues; dump helpers are good ABI field maps for stream/buffer programming.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-isys.h`
- Purpose: declares the ISYS firmware ABI, queue layout, limits, and command/response enums.
- Important symbols: stream-count and queue-count constants (`IPU6_STREAM_ID_MAX`, `IPU6_BASE_*_QUEUES`); enums for send/response types, stream sources, virtual channels, frame formats, pin types, store/capture/sensor modes, and firmware errors; ABI structs such as `ipu6_fw_isys_stream_cfg_data_abi`, `ipu6_fw_isys_frame_buff_set_abi`, and response/proxy tokens.
- Dependencies: shared with FW-comms client code and likely other ISYS runtime code not shown here.
- Integration role: defines the exact host↔firmware message payloads and queue semantics for ISYS streaming.
- Risks: ABI must match firmware exactly; many u8-packed control fields encode policy that higher layers must set correctly; stream ID and queue maximums differ between IPU6 and IPU6SE.
- Study notes: this header is the main reference for interpreting FW commands/responses logged by `ipu6-fw-isys.c`.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.c`
- Purpose: V4L2 subdevice implementation for an IPU6 ISYS CSI-2 receiver port, including format/crop handling, stream enable/disable, error logging, and SOF/EOF event generation.
- Important symbols: `csi2_supported_codes[]` enumerates accepted mbus formats; `ipu6_isys_csi2_calc_timing()` computes receiver delays from link frequency; `ipu6_isys_csi2_set_stream()` programs port FE/PPI/IRQ state and delegates PHY power; `ipu6_isys_csi2_enable_streams()`/`disable_streams()` connect media-stream routing to hardware start/stop; selection ops support vertical crop only.
- Dependencies: V4L2 subdev/media APIs, ISYS subdev helpers, remote sensor `get_link_freq`/`get_frame_desc`, and platform CSI register macros.
- Integration role: per-port front-end between remote sensors and the rest of the ISYS pipeline; it owns port IRQ/error handling and forwards frame-sync events to the subdev devnode.
- Risks: stream enable assumes a valid remote pad/subdev and accurate `nlanes`; crop code adjusts Bayer order based on offsets and silently constrains non-Bayer crops to even lines; error accumulation uses `receiver_errors` and must be drained correctly.
- Study notes: compare timing math and event flow here against the older IPU3 CIO2 driver; `ipu6_isys_csi2_get_remote_desc()` is the visible bridge from media-frame descriptors to internal VC routing.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.h`
- Purpose: declarations for the IPU6 ISYS CSI-2 subdevice and timing/error helpers.
- Important symbols: pad topology constants (`CSI2_PAD_SINK`, `NR_OF_CSI2_SRC_PADS`), timing coefficients for receiver setup, `struct ipu6_isys_csi2`, `struct ipu6_isys_csi2_timing`, and `struct ipu6_csi2_error`.
- Dependencies: ISYS subdev/video abstractions and forward declarations for stream/media descriptor types.
- Integration role: common type layer between CSI2 control code and other ISYS modules.
- Risks: `NR_OF_CSI2_VC` is 16 here, larger than standard 4-VC sensor assumptions, so route validation elsewhere matters; the struct carries mutable `receiver_errors` and `nlanes`.
- Study notes: small but useful for understanding the multi-source-pad CSI2 entity shape.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-dwc-phy.c`
- Purpose: DWC D-PHY backend for certain IPU6 ISYS platforms, including direct register access, test-interface read/write, link-frequency to HSFREQ lookup, aggregated 4-lane mode, and power-up/down.
- Important symbols: low-level `dwc_dphy_*` register/test-IFC helpers; `freqranges[]` maps Mbps ranges to HSFREQ and oscillator targets; `ipu6_isys_dwc_phy_config()` programs PHY tuning, cfg clock range, and optional termination-calibration override; `ipu6_isys_dwc_phy_set_power()` handles single-PHY and aggregated dual-PHY bring-up.
- Dependencies: ISYS platform/base registers, buttress `ref_clk`, CSI2 link-frequency query via the `isys->csi2[port]` object.
- Integration role: platform-specific implementation behind `isys->phy_set_power`, called from CSI2 stream enable/disable.
- Risks: many magic register addresses/bitfields with no abstraction; aggregated 4-lane mode assumes even-numbered ports and paired PHY topology; timeout/error handling is register-centric and may be hard to debug on new silicon.
- Study notes: the `mbps = link_freq / 500000` conversion is key to understanding HSFREQ selection; this file is hardware bring-up logic more than media logic.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-jsl-phy.c`
- Purpose: Jasper Lake/IPU6SE-style CSI2 PHY setup path using hub/PHY register programming rather than DWC test-interface flow.
- Important symbols: static `csi2_port_cfg` and `phy_port_cfg` tables describe lane-to-port wiring; `ipu6_isys_csi2_phy_config_by_port()` adjusts BB/AFE settings; `ipu6_isys_csi2_set_port_cfg()` chooses a SIP port configuration for 1/2/4 lanes; `ipu6_isys_jsl_phy_set_power()` applies timing, timer increment, port config, and RX control when powering on.
- Dependencies: ISYS platform CSI2 register definitions and the generic timing struct calculated by CSI2 code.
- Integration role: alternate `phy_set_power` backend for JSL-like hardware where enabling mostly means static register programming, not explicit power sequencing.
- Risks: power-off path is effectively a no-op; lane-count support is narrow and hard-coded; register tables capture board/silicon assumptions not validated at runtime beyond simple lane checks.
- Study notes: unlike DWC/MCD backends, this file is mostly configuration, not handshake-heavy control.

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-mcd-phy.c`
- Purpose: MCD PHY backend for TGL/ADL-class ISYS hardware, including power/reference counting per PHY, common init, per-port configuration table writes, and port-to-PHY lane mapping.
- Important symbols: large `phy_reg` tables encode common and per-port x1/x2/x4 programming; `ipu6_isys_driver_port_to_phy_port()` translates driver port numbering to PHY-local channels; `ipu6_isys_mcd_phy_set_power()` reference-counts two shared PHY instances and sequences powerup, reset, common init, per-port config, ready poll, and powerdown.
- Dependencies: ISYS notifier state to inspect connected sensors and lane counts, hub PHY control/status registers, and port config data carried in `sensor_async_sd`.
- Integration role: shared-physical-PHY controller for multiple CSI ports; unlike the other backends it must account for multiple ports sharing one PHY block.
- Risks: configuration is table-driven and opaque; global static `phy_power_ref_count[]` is shared across devices and assumes only two PHYs; common init/config walks the notifier `done_list`, so correctness depends on async sensor discovery state.
- Study notes: this file is the clearest place to study physical lane topology for TGL/ADL-style IPU6 ISYS hardware.
