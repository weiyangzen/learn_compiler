## `sources/bpf-next/drivers/staging/media/atomisp/i2c/atomisp-ov2722.c`
- Purpose: V4L2 I2C subdevice driver for the OmniVision OV2722/OV2720 raw sensor, handling register I/O, power sequencing, format selection, exposure control, streaming, probe/remove, and AtomISP/GMIN platform hookup.
- Important symbols/configuration: `ov2722_read_reg` / `ov2722_write_reg` implement 16-bit-address sensor access; `ov2722_write_reg_array` batches consecutive register writes from `struct ov2722_reg` tables; `__ov2722_set_exposure` programs VTS/HTS, coarse integration, analog gain, and per-channel digital gain; `ov2722_controls` exposes `V4L2_CID_EXPOSURE_ABSOLUTE` and read-only `V4L2_CID_LINK_FREQ`; `ov2722_ops` wires core/video/pad/sensor ops.
- Dependencies: relies on `ov2722.h` register tables and device structs, AtomISP private ioctl `ATOMISP_IOC_S_EXPOSURE`, V4L2 subdev/control APIs, and `camera_sensor_platform_data` callbacks (`v1p8_ctrl`, `v2p8_ctrl`, `gpio*`, `flisclk_ctrl`, `csi_cfg`) from GMIN/platform code.
- Integration role: this is the sensor-facing edge of the AtomISP stack. `ov2722_probe()` creates the subdev, asks `gmin_camera_platform_data()` for board wiring, validates the sensor with `ov2722_s_config()`, then registers through `atomisp_register_i2c_module()`. Runtime operations feed mode timing and link frequency back into the media pipeline.
- Risks and study notes: `set_fmt()` reports `MEDIA_BUS_FMT_SGRBG10_1X10` while `get_fmt()` / `enum_mbus_code()` return `MEDIA_BUS_FMT_SBGGR10_1X10`, so Bayer order/caps look inconsistent in this file; `ov2722_detect()` ignores read errors before checking IDs; `ov2722_read_reg()` has a 32-bit case but stores into `u16 *val`, so any 32-bit read would truncate; global `ov2722_res` / `N_RES` are shared state rather than per-device; the driver is retry-heavy around startup because sensor bring-up is timing-sensitive.

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/gc2235.h`
- Purpose: sensor-local definition header for GalaxyCore GC2235, containing register constants, token formats, device/resolution structs, and large static register tables for initialization and mode programming.
- Important symbols/configuration: `ENABLE_NON_PREVIEW` is `0`, so only preview modes are live; `enum gc2235_tok_type` and `struct gc2235_reg` define the register-list ABI used by the driver; `gc2235_init_settings`, `gc2235_stream_on`, and `gc2235_stream_off` encode sensor scripts; `gc2235_res_preview[]` defines the active modes and timing metadata.
- Dependencies: built on V4L2 subdev/media-entity types plus `camera_sensor_platform_data` from `atomisp_platform.h`; intended to be consumed by a matching GC2235 sensor driver.
- Integration role: this header is effectively both interface and data blob. The future/companion driver uses its mode tables to choose output size, line/frame timing, skip-frame policy, and MIPI page-switch programming.
- Risks and study notes: storing large `static` mode tables and mutable globals (`gc2235_res`, `N_RES`) in a header couples state to translation-unit inclusion patterns; comments explicitly say non-preview resolutions are broken; many register sequences depend on `0xfe` page switching, so partial writes are dangerous; some descriptors are human-friendly rather than exact (`"gc2235_1600_1066_30fps"` maps to `1616x1082`).

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/ov2722.h`
- Purpose: OV2722 sensor definition header with register addresses, mode tables, per-mode timing metadata, and the `ov2722_device`/`ov2722_reg` types used by the C driver.
- Important symbols/configuration: sensor IDs `OV2722_ID` / `OV2720_ID`; exposure-related registers (`OV2722_AEC_*`, `OV2722_AGC_*`, `OV2722_VTS_*`, `OV2722_HTS_*`); `struct ov2722_resolution` adds `mipi_freq`, which the driver exposes via `V4L2_CID_LINK_FREQ`; active modes live in `ov2722_res_preview[]` and point at tables like `ov2722_1632_1092_30fps` and `ov2722_1080p_30fps`.
- Dependencies: includes core kernel/V4L2 headers plus `atomisp_platform.h`; consumed directly by `atomisp-ov2722.c`.
- Integration role: this header defines the hardware programming contract the driver applies at startup and mode switch time. The register tables already encode manual 3A/group-hold choices, PLL settings, crop windows, blanking, and MIPI timing.
- Risks and study notes: many legacy modes are compiled out with `#if 0`, so visible behavior is constrained to preview tables; `ov2722_res` / `N_RES` are writable globals in a header; the “1080p” table actually exposes `1932x1092` active geometry, so downstream code must trust the table rather than the label; `mipi_freq` values are stored in kHz-like units and converted to Hz by the driver.

## `sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm.h`
- Purpose: public API for AtomISP HMM, the memory manager that hands out ISP-visible virtual addresses and supports CPU-side load/store/mmap/vmap operations on those buffers.
- Important symbols/configuration: `hmm_alloc`, `hmm_create_from_vmalloc_buf`, `hmm_free`; data-path helpers `hmm_load`, `hmm_store`, `hmm_set`, `hmm_flush`; address translation via `hmm_virt_to_phys`; mapping helpers `hmm_vmap`, `hmm_vunmap`, `hmm_mmap`; sentinel values `mmgr_NULL` and `mmgr_EXCEPTION`.
- Dependencies: layered on `hmm_common.h`, `hmm_bo.h`, and `ia_css_types.h`; the concrete buffer-object backend is exposed as `extern struct hmm_bo_device bo_device`.
- Integration role: this is the high-level memory API likely used by ISP/CSS code that wants an `ia_css_ptr` rather than direct Linux pages or DMA mappings.
- Risks and study notes: comments repeatedly require `virt` to be the exact start address returned by HMM for `vmap`/`mmap`; callers must distinguish ISP virtual addresses from kernel pointers; flushing exists at multiple layers (`hmm_flush` and `hmm_flush_vmap`), which suggests cache coherency is a real integration concern.

## `sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm_bo.h`
- Purpose: internal buffer-object layer backing HMM, including device-wide virtual address management, page ownership, MMU binding, refcounting, and kernel/user mappings.
- Important symbols/configuration: `struct hmm_bo_device` tracks MMU instance, VM range, global lists, and RB trees for allocated/free ranges; `struct hmm_buffer_object` tracks pages, vmap state, start/end range, refcount, and status flags; lifecycle/status bits include `HMM_BO_ALLOCED`, `HMM_BO_PAGE_ALLOCED`, `HMM_BO_BINDED`, `HMM_BO_MMAPED`, `HMM_BO_VMAPED`, `HMM_BO_ACTIVE`.
- Dependencies: depends on Linux list/RB tree/kref/mutex primitives, `isp_mmu.h`, `hmm_common.h`, and `ia_css_types.h`.
- Integration role: this is the implementation substrate beneath `hmm.h`; it translates abstract ISP pointers into page-backed objects, manages the MMU mappings, and supports searches by ISP virtual address or vmapped kernel address.
- Risks and study notes: BO state is tracked manually with bitmasks, so transition ordering matters; free-space management is nontrivial because equal-sized free nodes are chained with `prev`/`next` instead of inserted directly into the RB tree; `hmm_bo_unref()` only releases internal resources and does not necessarily free the containing object, which is easy to misuse.

## `sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm_common.h`
- Purpose: tiny macro header providing common null/equality guard macros for HMM code paths.
- Important symbols/configuration: `var_equal_return`, `var_equal_goto`, `var_not_equal_goto`, `check_null_return`, and `check_null_return_void`.
- Dependencies: the macros assume `dev_err(atomisp_dev, ...)` is valid in the including context; that dependency is implicit rather than declared here.
- Integration role: shared defensive-programming layer for HMM/BO code, standardizing early returns and log messages.
- Risks and study notes: error handling is macro-heavy and hides control flow; every macro is coupled to a global-ish `atomisp_dev` symbol, so reuse outside the expected driver context would break; this file is logic-free but ABI-relevant insofar as it shapes failure paths and diagnostics.

## `sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp.h`
- Purpose: large AtomISP UAPI/internal shared header defining private ioctls, control IDs, event IDs, pixel/media formats, and many configuration/statistics structures exchanged with userspace camera HALs.
- Important symbols/configuration: custom ioctls such as `ATOMISP_IOC_S_EXPOSURE`, `ATOMISP_IOC_S_PARAMETERS`, `ATOMISP_IOC_G_3A_STAT`; configuration structs like `atomisp_parm`, `atomisp_parameters`, `atomisp_exposure`, `atomisp_3a_statistics`, `atomisp_dis_statistics`; control IDs such as `V4L2_CID_RUN_MODE` and AtomISP-private V4L2 CIDs; hardware revision constants and custom media bus/pixel formats.
- Dependencies: uses V4L2 ioctl encoding/types and many `__user` pointers; sensor drivers such as OV2722 consume specific ABI pieces from here.
- Integration role: this is the contract boundary between AtomISP kernel code and userspace camera stacks. Sensor subdrivers use selected enums/ioctls, while the main ISP driver exposes the broader parameter/statistics ABI.
- Risks and study notes: structure layout is ABI-sensitive, especially those containing pointers and the explicit “keep this at the end” `per_frame_setting`; this file mixes modern and legacy concepts, so compatibility matters more than elegance; some referenced types are only declared elsewhere, so understanding full parameter plumbing requires adjacent headers not shown here.

## `sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp_gmin_platform.h`
- Purpose: narrow GMIN-specific platform interface for registering/removing AtomISP I2C sensor subdevices and retrieving board-specific platform data.
- Important symbols/configuration: `atomisp_register_i2c_module`, `atomisp_gmin_remove_subdev`, `gmin_get_var_int`, and `gmin_camera_platform_data`.
- Dependencies: builds directly on `atomisp_platform.h` and its `camera_sensor_platform_data` / CSI format abstractions.
- Integration role: sensor drivers like OV2722 call into this layer during probe/remove to obtain ACPI/GMIN wiring and to register themselves with the AtomISP media topology.
- Risks and study notes: this file is declaration-only, so lifetime/error semantics are external; sensor drivers assume the returned platform data has working callback pointers, making this a critical but weakly typed integration seam.

## `sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp_platform.h`
- Purpose: platform abstraction header for sensor registration, CSI/MIPI configuration, Bayer ordering, stream descriptions, and board-level power/GPIO control callbacks.
- Important symbols/configuration: enums `atomisp_bayer_order`, `atomisp_input_format`, `atomisp_input_stream_id`; `struct camera_sensor_platform_data` provides power/clock/GPIO/CSI callback hooks; `struct camera_mipi_info` describes negotiated link metadata; SoC-detection macros (`IS_MFLD`, `IS_CHT`, `IS_ISP2401`) expose platform branching points.
- Dependencies: pulls in x86 CPU ID headers, V4L2 subdev, and `atomisp.h`.
- Integration role: this is the shared contract between generic sensor drivers, board-specific glue, and the main ISP driver. It tells a sensor how to power itself and how its CSI link should be described upstream.
- Risks and study notes: callback presence is not encoded with capability flags, so drivers must defensively check for `NULL`; stream configuration supports multi-stream-per-virtual-channel use cases and is easy to misconfigure; the SoC macros hardcode CPU-family knowledge into headers, which increases platform coupling.

## `sources/bpf-next/drivers/staging/media/atomisp/include/mmu/isp_mmu.h`
- Purpose: generic two-level ISP MMU interface and address-layout definition used by AtomISP memory management.
- Important symbols/configuration: page and page-table geometry (`ISP_PAGE_SIZE`, `ISP_L1PT_PTES`, `ISP_L2PT_PTES`), conversion macros (`ISP_PTR_TO_L1_IDX`, `size_to_pgnr_ceil`), `struct isp_mmu_client` callback table for hardware-specific MMU operations, and API entry points `isp_mmu_init`, `isp_mmu_map`, `isp_mmu_unmap`, `isp_mmu_flush_tlb_*`.
- Dependencies: standard kernel types/mutexes plus whatever hardware backend provides an `isp_mmu_client`.
- Integration role: HMM/BO code depends on this layer to turn page-backed BOs into ISP-visible virtual mappings; platform MMU backends plug in through the callback struct.
- Risks and study notes: comments explicitly say map/unmap do not flush the TLB, so callers must not forget a flush; virtual addresses and sizes are `unsigned int`, matching the 2 GB VM design; the `ISP_PT_TO_VIRT` macro is written as a `do { ... } while (0)` block with no output target, so it appears unusable as a normal expression and is worth checking in implementation code.

## `sources/bpf-next/drivers/staging/media/atomisp/include/mmu/sh_mmu_mrfld.h`
- Purpose: declaration header for the Merrifield-specific ISP MMU client instance.
- Important symbols/configuration: `extern struct isp_mmu_client sh_mmu_mrfld;`.
- Dependencies: logically depends on `struct isp_mmu_client` from `isp_mmu.h`, though this header does not include it itself.
- Integration role: lets generic MMU/HMM code bind to the MRFLD hardware backend without knowing its implementation details.
- Risks and study notes: because the struct type is not forward-declared or included here, standalone inclusion is fragile; this file is intentionally minimal and only useful as part of the broader MMU stack.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp-regs.h`
- Purpose: central register/bitfield definition header for AtomISP PCI, interrupt, power, CSI, and ISP2401 receiver tuning registers.
- Important symbols/configuration: PCI/MSI offsets (`PCI_MSI_*`, `PCI_INTERRUPT_CTRL`), MRFLD CSI control bits (`MRFLD_PCI_CSI_CONTROL_*`), power/DVFS registers (`MRFLD_ISPSSPM0`, `ISPSSPM1`, `ISP_FREQ_*`), CSI2 delay/settle register addresses for ports A/B/C, and lane-config packing constants.
- Dependencies: pure macro header with no code, intended for low-level PCI/MMIO programming paths.
- Integration role: this is binary-tooling-relevant hardware metadata. Any PCI driver or bring-up code touching AtomISP registers uses these offsets and masks to configure transport, clocks, interrupts, and CSI timing.
- Risks and study notes: heavily SoC-specific magic numbers are mixed in one file, so using the wrong constants on the wrong generation would be easy; units are implicit in many frequency/timing macros; CSI settle/term enable addresses are absolute MMIO-style constants, which makes correct port selection critical.
