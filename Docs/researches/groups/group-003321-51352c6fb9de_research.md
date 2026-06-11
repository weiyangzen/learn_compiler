## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_compat_css20.c`
- Purpose: main compatibility/shim layer between AtomISP driver state and Intel CSS 2.0 firmware APIs. It owns MMIO access hooks, CSS init/fw load, pipe/stream creation, frame/stat buffer allocation, ISP parameter application, event dequeueing, and many small configuration adapters.
- Important symbols/configuration: `mmio_lock` serializes all register access because of documented ISP2400 hang risk; `atomisp_css2_hw_{store,load}_{8,16,32}` and bulk `store/load` populate `ia_css_env.hw_access_env`; `__create_pipe/__create_stream` and matching destroy helpers implement CSS object lifecycle; `__configure_*` helpers derive preview/capture/video downscaling and DVS envelope settings; `atomisp_css_get_dvs_grid_info()` hides ABI differences behind `IA_CSS_DVS_STAT_GRID_INFO_SUPPORTED`.
- Dependencies: heavy coupling to CSS firmware APIs (`ia_css_*`, `sh_css_*`), HMM buffer mapping (`hmm_vmap/vunmap`), MMU setup (`sh_mmu_mrfld`, `bo_device.mmu`), and core driver objects from `atomisp_internal.h` / `atomisp_sub_device`.
- Integration role: this is the execution core used by V4L2 file ops and ioctl paths. Streaming startup/shutdown in `atomisp_ioctl.c`, VB2 buffer queueing in `atomisp_fops.c`, and subdev format/crop changes in `atomisp_subdev.c` all eventually program `stream_env`, CSS pipes, and firmware parameters through this file.
- Risks: many paths depend on global mutable driver state (`atomisp_dev`, `asd->params`, linked lists) and CSS API ordering constraints; several code comments document firmware/API limitations and workarounds; `__get_frame_info()` tears down and recreates streams just to query info; statistics/user-copy paths are fragile and error-heavy; several modes silently skip configuration if current run mode or dimensions do not match expectations.
- Study notes: track `struct atomisp_stream_env` first, then follow lifecycle in order: init defaults -> configure `stream_config/pipe_configs` -> `atomisp_create_pipes_stream()` -> `atomisp_css_start()` -> event handling in `atomisp_css_isr_thread()` -> teardown in `atomisp_css_stop()`. The preview/video/capture PP-input helpers explain most resolution behavior.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_compat_css20.h`
- Purpose: public interface and shared CSS 2.0 data structures for the compatibility layer.
- Important symbols/configuration: continuous-mode constants like `ATOMISP_CSS2_NUM_OFFLINE_INIT_CONTINUOUS_FRAMES`, fallback MIPI buffer sizes `CSS_MIPI_FRAME_BUFFER_SIZE_{1,2}`, stream state enum `atomisp_css_stream_state`, and `struct atomisp_stream_env`, which is the per-input-stream state container used throughout the driver.
- Dependencies: includes CSS ABI headers (`ia_css.h`, `ia_css_types.h`, `ia_css_acc_types.h`, `sh_css_legacy.h`) and V4L2 mediabus types.
- Integration role: defines the layout expected by `atomisp_compat_css20.c` and referenced from `atomisp_internal.h`; exports selected CSS helper entry points and debug hooks to the rest of the driver.
- Risks: this header exposes large CSS-owned structs directly, so any CSS ABI drift has broad impact; `ATOMISP_CSS2_PIPE_MAX` is defined here but much of the code elsewhere keys off `IA_CSS_PIPE_ID_NUM`, so local constants are not the primary source of truth.
- Study notes: `struct atomisp_stream_env` is the key type to memorize; most higher-level behavior is just controlled mutation of its `stream_config`, `pipe_configs`, `pipes`, and `stream_state`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2.c`
- Purpose: V4L2 subdevice implementation for the AtomISP CSI-2 receiver blocks plus low-level CSI timing programming for ISP2401.
- Important symbols/configuration: `atomisp_csi2_set_ffmt()` propagates sink format to source and clamps dimensions; `mipi_csi2_init_entities()` builds the subdev/media entity; `atomisp_csi2_configure_isp2401()` calculates settle/termen values from `V4L2_CID_LINK_FREQ` and writes CSI receiver registers through `atomisp_css2_hw_store_32()`.
- Dependencies: V4L2 subdev/media APIs, global input format table `atomisp_in_fmt_conv` from `atomisp_subdev.c`, register definitions in `atomisp-regs.h`, and CSS MMIO helpers from the compatibility layer.
- Integration role: sits between sensor subdevices and the ISP subdevice in the media graph; format negotiation and per-port CSI programming happen here before/while streaming.
- Risks: only minimal format transformation is implemented; source always mirrors sink, DPCM decompression is explicitly unimplemented, and ISP2401 register timing depends on optional `LINK_FREQ` control availability.
- Study notes: read this together with `atomisp_csi2_bridge.c` and `atomisp_subdev.c`; together they explain how ACPI-discovered sensors are attached and how their bus formats reach the ISP.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2.h`
- Purpose: declarations and data structure for CSI-2 receiver subdevices.
- Important symbols/configuration: `CSI2_PAD_{SINK,SOURCE}`, `struct atomisp_mipi_csi2_device` containing subdev/media pads/current pad formats, and bridge/setup function prototypes.
- Dependencies: V4L2 subdev/control headers and public atomisp platform header.
- Integration role: shared contract for CSI-2 entity creation, registration, bridge parsing, and hardware configuration.
- Risks: small header, but it exposes only a single format array per pad, so state is simple and assumes sink/source mirroring behavior from the implementation.
- Study notes: useful mainly as a map of public entry points and pad numbering.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2_bridge.c`
- Purpose: builds a software firmware-node graph for ACPI-described sensors and wires them into V4L2 async discovery, replacing older ad hoc gmin plumbing for newer paths.
- Important symbols/configuration: `gmin_cfg_get_*()` parses sensor properties from DMI quirks or ACPI `_DSM`; `atomisp_csi2_get_pmc_clk_nr_from_acpi_pr0()` and `atomisp_csi2_set_pmc_clk_freq()` derive and normalize PMC clocks; `atomisp_csi2_parse_sensor_fwnode()` fills `struct ipu_sensor`; async notifier callbacks bind discovered sensor subdevs to `isp->sensor_subdevs[port]`.
- Dependencies: ACPI, DMI, common clock framework, INT3472 GPIO mapping helpers, `ipu-bridge`, V4L2 fwnode/async APIs, and atomisp internal input-port accounting.
- Integration role: this is the discovery layer used by `atomisp_mipi_csi2_init()` / `atomisp_csi2_bridge_parse_firmware()` so the PCI ISP can expose media graph links to sensor subdevices on x86 tablets/laptops.
- Risks: success intentionally leaks bridge/mapping state to keep synthetic fwnodes alive across module removal; board quirks are hardcoded; incorrect ACPI/DMI data can misroute ports/lanes or clocks; VCM support is selectively disabled for specific sensors.
- Study notes: compare with `atomisp_gmin_platform.c`: this file is the modern async/fwnode path, while gmin is legacy platform-data style support.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_dfs_tables.h`
- Purpose: declares the DFS (dynamic frequency scaling) rule/config types used by the ISP power/performance logic.
- Important symbols/configuration: `struct atomisp_freq_scaling_rule` models width/height/fps/run-mode to ISP frequency mapping; `struct atomisp_dfs_config` groups frequency bounds and a rule table; `dfs_config_cht_soc` is the exported Cherry Trail config.
- Dependencies: only `<linux/kernel.h>`.
- Integration role: consumed through `struct atomisp_device::dfs` in `atomisp_internal.h`; streaming code later calls `atomisp_freq_scaling(...)`.
- Risks: header only; behavior depends entirely on external tables not shown here.
- Study notes: useful for understanding why streaming start/stop toggles DFS modes, but actual policy lives elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_fops.c`
- Purpose: VB2 queue operations and open/release file operations for capture nodes.
- Important symbols/configuration: `atomisp_queue_setup()` lazily forces a default `S_FMT` if userspace skipped it, queries CSS frame info, and allocates stat buffers; `atomisp_buf_init()` builds an `ia_css_frame` backed by HMM-wrapped vmalloc memory; `atomisp_buf_queue()` routes buffers to `activeq` or `buffers_waiting_for_param`; `atomisp_q_video_buffers_to_css()` is the main enqueue loop for output/stat/metadata buffers.
- Dependencies: VB2/vmalloc, CSS frame APIs, HMM memory helpers, atomisp streaming/configuration helpers, and internal per-frame parameter machinery (`frame_params`, `frame_request_config_id`).
- Integration role: this is the userspace buffer ingress path. Once VB2 queues a buffer, this file converts it to CSS buffers and cooperates with `atomisp_ioctl.c` streaming control and `atomisp_compat_css20.c` CSS enqueue functions.
- Risks: default-format fallback is implicit and may hide userspace mistakes; global cache invalidation `wbinvd()` is heavy-handed; metadata/3A/DIS side queues are stateful and can underflow; per-frame parameter handling is explicitly described as ugly legacy behavior.
- Study notes: follow `atomisp_buf_queue()` plus `atomisp_q_video_buffers_to_css()` to understand how buffer ownership moves across `activeq`, `buffers_in_css`, and CSS completion callbacks.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_fops.h`
- Purpose: tiny header exporting file-operation related entry points.
- Important symbols/configuration: `atomisp_qbuffers_to_css()`, `atomisp_vb2_ops`, and `atomisp_fops`.
- Dependencies: `atomisp_subdev.h`.
- Integration role: shared declarations used by subdev/video setup and ioctl/streaming code.
- Risks: none beyond reflecting the layering choice that VB2 enqueue helpers are called from multiple places.
- Study notes: mainly a navigation aid.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_gmin_platform.c`
- Purpose: legacy platform-data/ACPI/EFI glue for sensor registration, power rails, GPIOs, clocks, and CSI metadata on Bay Trail/Cherry Trail systems.
- Important symbols/configuration: global `gmin_subdevs[]` and `pdata_subdevs[]`; `gmin_get_var_int()` resolves config from DMI quirks, sensor `_DSM`, or EFI variables; PMIC-specific control paths (`PMIC_AXP`, `PMIC_TI`, `PMIC_CRYSTALCOVE`) implement rail toggling; `gmin_camera_platform_data()` returns callback tables used by sensor drivers; `atomisp_register_sensor_no_gmin()` is the fallback direct-registration path.
- Dependencies: ACPI, EFI runtime services, clocks, GPIO/regulator APIs, Intel PMIC opregion access, V4L2 subdev hostdata, and atomisp public platform headers.
- Integration role: this is older discovery/power plumbing parallel to the newer CSI2 bridge path. It creates platform callbacks sensors use for power sequencing and CSI descriptor setup, and it populates the subdevice table consumed by the ISP.
- Risks: lots of board-specific hardcoded quirks and PMIC register pokes; global shared enable counters for rails imply cross-sensor coupling; ACPI/EFI fallback ordering is complex; intentional comments note incomplete ACPI power-resource coverage.
- Study notes: separate the concerns: config discovery (`gmin_get_*`), PMIC/clock control (`gmin_v*`, `gmin_flisclk_ctrl`), and sensor registration (`atomisp_register_i2c_module`, `gmin_camera_platform_data`).

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_internal.h`
- Purpose: central internal definitions for the PCI driver’s device-wide and input-topology state.
- Important symbols/configuration: hardware revision helpers like `IS_HWREVISION`; queue/event/timeout constants such as `ATOMISP_CSS_Q_DEPTH`; `struct atomisp_input_subdev` models each sensor path; `struct atomisp_device` aggregates V4L2/media devices, subdevice state, CSI ports, sensor arrays, saved registers, CSS environment, DFS, and synchronization primitives.
- Dependencies: public platform headers, V4L2 async/media APIs, CSS headers, CSI2/subdev/compat headers, and firmware/PM kernel infrastructure.
- Integration role: nearly every source file here depends on this header; it is the state backbone threading together discovery, media graph, CSS runtime, PM, and interrupt recovery.
- Risks: very large mutable aggregate encourages tight coupling; many subsystems share a single `mutex` plus extra spinlocks, so ordering bugs are plausible; constants like queue depth and timeout values materially shape runtime behavior.
- Study notes: `struct atomisp_device` and `struct atomisp_input_subdev` are the quickest way to orient yourself across files.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_ioctl.c`
- Purpose: V4L2 ioctl implementation for capabilities, format enumeration, stream start/stop, control handling, buffer q/dq wrappers, and assorted legacy private ioctls.
- Important symbols/configuration: `atomisp_output_fmts[]` maps V4L2 pixel formats to CSS frame formats/mbus codes; `atomisp_start_streaming()` is the top-level stream-on sequence; `atomisp_stop_stream()` handles teardown/reset/recreation; `atomisp_qbuf_wrapper()` overloads `reserved2` for per-frame config ids; `atomisp_vidioc_default()` contains a large private-ioctl switch, but is currently short-circuited by `if (cmd) return -EINVAL;`.
- Dependencies: V4L2 ioctl/vb2 APIs, PCI config access, CSS helpers, sensor subdev operations, and many atomisp command/config helpers defined elsewhere.
- Integration role: this is the public userspace API layer over the rest of the driver. It translates V4L2 operations into sensor selection, CSS stream lifecycle, buffer/stat allocation, and parameter updates.
- Risks: private ioctl dispatch appears effectively disabled by the unconditional early return; several wrappers rely on legacy ABI misuse of `reserved/reserved2`; stream start/stop includes hardware workarounds, cache invalidation, PCI register programming, and stream recreation, so failure handling is intricate.
- Study notes: read `atomisp_start_streaming()` carefully; it is the best single summary of how media graph state, CSS state, sensor streaming, IRQs, and DFS are coordinated.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_ioctl.h`
- Purpose: declarations for ioctl-layer helpers and format tables.
- Important symbols/configuration: exports `atomisp_output_fmts`, format-bridge lookup helpers, `atomisp_pipe_check()`, stat-buffer allocation, and stream start/stop entry points.
- Dependencies: CSS header `ia_css.h`.
- Integration role: shared interface used by file-ops, subdev, and other control paths.
- Risks: minimal; just mirrors the central ioctl/stream-control surface.
- Study notes: useful for seeing which ioctl-layer helpers are reused outside `atomisp_ioctl.c`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_subdev.c`
- Purpose: ISP V4L2 subdevice implementation, input-format conversion tables, crop/compose/format negotiation, control creation, and video-node/subdev initialization.
- Important symbols/configuration: `atomisp_in_fmt_conv[]` is the canonical sensor-mbus-to-AtomISP-input mapping; `atomisp_subdev_set_selection()` drives crop/compose behavior and updates CSS effective resolution and DVS envelopes; `atomisp_subdev_set_ffmt()` propagates sink format into CSS input settings and default ISYS config; `ctrl_run_mode`, `ctrl_vfpp`, and related custom controls seed driver policy knobs.
- Dependencies: V4L2 subdev/media/VB2 APIs, CSS configuration helpers from the compatibility layer, and internal video/subdevice infrastructure.
- Integration role: this file bridges media-controller pad operations to CSS stream configuration. Sensor mbus formats, crop rectangles, compose sizes, and run-mode controls all enter the system here before buffers ever stream.
- Risks: selection logic mixes V4L2 geometry handling with CSS-specific side effects; source-pad behavior changes by run mode and VFPP control; compressed-format support is partial; many hidden assumptions about raw vs converted formats affect crop/padding math.
- Study notes: start with `atomisp_in_fmt_conv[]`, then `atomisp_subdev_set_ffmt()`, then `atomisp_subdev_set_selection()`. Those three explain how sensor bus format and geometry become CSS input and output configuration.
