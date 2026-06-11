## `sources/bpf-next/drivers/remoteproc/qcom_q6v5.c`
- Purpose: Common lifecycle/IRQ helper for Qualcomm Hexagon/Q6 remoteproc drivers. It centralizes boot/shutdown handshakes, crash reporting, interconnect voting, and optional AOSS QMP load-state toggling.
- Important symbols/configuration: `qcom_q6v5_prepare()` raises ICC bandwidth, enables load-state, resets completions, sets `running`, and enables `handover_irq`; `qcom_q6v5_unprepare()` disables handover IRQ, clears load-state, drops ICC vote, and reports whether handover ever happened; `qcom_q6v5_request_stop()` uses SMP2P state bit `stop_bit` and waits on `stop_done`; `qcom_q6v5_panic()` sets the stop bit and returns fixed `Q6V5_PANIC_DELAY_MS`; `qcom_q6v5_init()` wires named IRQs (`wdog`, `fatal`, `ready`, `handover`, `stop-ack`), stop-state SMEM, QMP handle, and ICC path.
- Dependencies: Linux remoteproc core (`rproc_report_crash`), Qualcomm SMEM/SMEM-state APIs, QMP/AOSS messaging, interconnect API, platform IRQ resources. Requires a populated `struct qcom_q6v5` from the header.
- Integration role: Shared building block for ADSP, MSS, PAS, and WCSS loaders. Drivers call `prepare/start/wait_for_start/request_stop/unprepare` around their hardware-specific reset and firmware loading flows.
- Risks and study notes: Cleanup ordering matters: callers are warned not to call `unprepare()` if `wait_for_start()` failed. `handover_irq` is explicitly disabled until boot. Shutdown behavior is split across IRQ-driven stop-ack and watchdog fallback. `q6v5_load_state_toggle()` silently becomes a no-op if no QMP endpoint exists.

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5.h`
- Purpose: Public shared state and API for Qualcomm Q6V5 remoteproc helpers.
- Important symbols/configuration: `struct qcom_q6v5` stores device/rproc handles, SMEM stop state, optional QMP endpoint, ICC path, all relevant IRQ numbers, completions for boot/stop, crash-reason SMEM ID, `running`, `handover_issued`, optional `load_state`, and a handover callback.
- Dependencies: Forward-declares `icc_path`, `rproc`, `qcom_smem_state`, `qcom_sysmon`; includes completions and AOSS QMP definitions.
- Integration role: Embedded by multiple Qualcomm remoteproc implementations so they share the same crash/stop/start signaling model.
- Risks and study notes: The header exposes mutable state directly, so correctness depends on consistent sequencing by callers. `load_state` and `handover` are optional. There is no internal locking contract here; interrupt and caller-side coordination must stay aligned.

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_adsp.c`
- Purpose: Qualcomm ADSP/CDSP/WPSS remoteproc driver for SoCs that boot these DSPs through direct register programming plus the common `qcom_q6v5` helper.
- Important symbols/configuration: `struct adsp_pil_data` is the SoC descriptor table controlling firmware name, crash SMEM ID, SSR/sysmon names, clock/power-domain lists, IOMMU usage, `auto_boot`, and optional `load_state`. Core runtime state lives in `struct qcom_adsp`. `adsp_start()` sequences `qcom_q6v5_prepare()`, optional SMMU mapping, XO/PD/clock enable, register writes (`RST_EVB_REG`, `CORE_START_REG`, `BOOT_CMD_REG`), then `qcom_q6v5_wait_for_start()`. `adsp_stop()` requests graceful stop, runs a SoC-specific shutdown callback, unmaps carveout, and falls back to `qcom_adsp_pil_handover()` if the remote never signaled handover.
- Dependencies: MDT loader, reserved-memory mapping, IOMMU APIs, PM domains/runtime PM, reset controls, regmap/syscon halt registers, Qualcomm GLINK/PDM/SSR/sysmon subdevices, remoteproc core.
- Integration role: Concrete platform driver bound by `adsp_of_match`; it allocates the `rproc`, loads firmware into reserved memory, registers crash-dump/resource-table handling, and exposes the ADSP-class subsystem to the generic remoteproc framework.
- Risks and study notes: There is significant SoC branching via descriptor data and two shutdown paths (`qcom_wpss_shutdown()` vs `qcom_adsp_shutdown()`). `adsp_map_carveout()` derives an IOVA by combining physical address with SID in upper bits; that ABI is hardware-specific and worth tracing when debugging memory faults. `num_clks` fields in descriptors are not used for enumeration; actual count comes from NULL-terminated `clk_ids`.

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_mss.c`
- Purpose: Self-authenticating Qualcomm modem subsystem loader. It handles two-stage boot: MBA firmware first, then authenticated MPSS image loading via the RMB interface.
- Important symbols/configuration: `struct rproc_hexagon_res` is the large SoC capability table controlling supplies, clock names, proxy PDs, reset style, memory-protection requirements, MBA log support, qaccept/ext-control registers, and QDSP version. `struct q6v5` stores all runtime resources. Key flows are `q6v5_load()` for MBA placement, `q6v5_mba_load()` for power/reset/resource bring-up and MBA boot, `q6v5_mpss_load()` for MDT metadata and segment authentication, and `q6v5_mba_reclaim()` for shutdown/recovery cleanup. Memory ownership transfers are explicit through `q6v5_xfer_mem_ownership()` and SCM VM permissions.
- Dependencies: Remoteproc core, Qualcomm SCM/PAS/memory-assignment APIs, devcoredump, DMA metadata buffers, regmap/syscon, PM domains, regulators, clocks, reserved memory, GLINK/SMD/PDM/SSR/sysmon subdevices.
- Integration role: This is the most complex Qualcomm remoteproc path here. It is the modem-specific platform driver that wraps security/authentication, hypervisor ownership changes, power sequencing, and dump-segment extraction on top of the common `qcom_q6v5` stop/start signaling.
- Risks and study notes: The boot/reset code is heavily version-specific and register-sequence-sensitive. Failures can leave memory ownership or clocks/PD votes in a bad state; many error paths attempt reclamation but log that the system “may become unstable” on SCM failures. Dump collection may temporarily reboot/reload MBA to unlock memory. Q-channel and halt-port teardown logic is another hardware-specific failure surface.

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_pas.c`
- Purpose: Generic Qualcomm PAS-backed remoteproc driver for many ADSP/CDSP/MPSS/SLPI/WPSS/GPDSP targets that are authenticated and started via SCM PAS services rather than direct register sequences.
- Important symbols/configuration: `struct qcom_pas_data` is the main descriptor table: firmware names, PAS IDs, optional DTB PAS IDs, minidump ID, proxy PD names, load-state/sysmon identifiers, decrypt-shutdown handling, SMEM host busting, and optional memory-region reassignment policy. `struct qcom_pas` stores firmware handles, carveout mappings, region-assignment bookkeeping, subdevices, and PAS contexts. `qcom_pas_start()` performs `qcom_q6v5_prepare()`, proxy power/clocks/regulators, optional DTB auth-reset, main MDT PAS load, carveout map, PAS auth-reset, then waits for start. `qcom_pas_parse_firmware()` combines normal dump-segment registration with SCM-provided resource-table retrieval when IOMMU/hypervisor mediation is present.
- Dependencies: Qualcomm SCM PAS context APIs, MDT PAS loader, IOMMU mapping, PM domains/runtime PM, regulators, minidump helper, GLINK/SMD/PDM/SSR/sysmon subdevices, SMEM lock-busting API.
- Integration role: Broad Qualcomm PAS platform driver selected by a very large `of_match` table. It is effectively the generic secure-loader path for newer platforms.
- Risks and study notes: The driver retains firmware pointers across `load()` into `start()`, so lifecycle assumptions matter. Region reassignment via `qcom_scm_assign_mem()` is descriptor-driven and only partially reversed when `region_assign_shared` is false. DTB firmware is a second authenticated image path on some platforms. Shutdown has a special polling path for encrypted/decrypting subsystems (`decrypt_shutdown`).

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_wcss.c`
- Purpose: Qualcomm WCSS Hexagon remoteproc loader with separate handling for IPQ8074-style and QCS404-style wireless subsystems.
- Important symbols/configuration: `struct wcss_data` describes firmware name, crash SMEM ID, reset requirements, sysmon naming, selected `rproc_ops`, and whether forced stop is required. `struct q6v5_wcss` holds MMIO bases, halt offsets, a large set of QCS404 clocks/regulators/resets, and embedded `qcom_q6v5`. `q6v5_wcss_start()` uses `qcom_q6v5_prepare()`, deasserts resets, programs TCSR and EVB boot address, then calls `q6v5_wcss_reset()`. QCS404 has its own deeper power-on/shutdown sequence (`q6v5_wcss_qcs404_power_on()`, `q6v5_qcs404_wcss_shutdown()`).
- Dependencies: Common Q6V5 helper, MDT loader, reset controls, syscon/regmap halt registers, reserved memory, optional sysmon/GLINK/PDM/SSR subdevices.
- Integration role: Platform driver for WCSS PIL targets; exposes boot/stop logic through remoteproc with two distinct `rproc_ops` tables (`q6v5_wcss_ipq8074_ops`, `q6v5_wcss_qcs404_ops`).
- Risks and study notes: Resource cleanup in `q6v5_wcss_remove()` looks asymmetric relative to probe; only PDM subdev removal is explicit there. Powerdown is highly sequence-sensitive, especially the SSCAON flow and Q6 BHS/memory shutdown. `qcom_q6v5_prepare()` return value is ignored in both start paths, which is noteworthy if ICC/load-state setup can fail.

## `sources/bpf-next/drivers/remoteproc/qcom_sysmon.c`
- Purpose: Qualcomm sysmon companion driver/subdevice that coordinates subsystem restart/shutdown notifications across remote processors using either rpmsg `"sys_mon"` or SSCTL QMI.
- Important symbols/configuration: `struct qcom_sysmon` combines an `rproc_subdev`, rpmsg endpoint state, QMI handle/service address, completion objects for ack/indication/shutdown/service discovery, and notifier/list membership. `sysmon_prepare/start/stop/unprepare` are subdevice callbacks that broadcast SSR state changes and, on stop, optionally request graceful shutdown. Two transports exist: rpmsg string messages (`"ssr:..."`) and SSCTL QMI requests (`SSCTL_SHUTDOWN_REQ`, `SSCTL_SUBSYS_EVENT_REQ`). Global state is tracked in `sysmon_list` and `sysmon_notifiers`.
- Dependencies: Remoteproc subdevice API, rpmsg, QRTR/QMI, device-tree IRQ lookup for optional `shutdown-ack`, blocking notifier chains.
- Integration role: Added by Qualcomm remoteproc drivers via `qcom_add_sysmon_subdev()`. It lets one subsystem announce power transitions to other online subsystems and gives loaders a way to test whether graceful shutdown was acknowledged (`qcom_sysmon_shutdown_acked()`).
- Risks and study notes: The transport selection is dynamic: SSCTL v2 preferred, otherwise rpmsg if the endpoint exists. There is substantial asynchronous state. The code assumes specific SSCTL service version/instance matching, especially modem version 1 special-casing. Study the completion/timeout behavior when shutdown hangs or when rpmsg/QMI services appear late.

## `sources/bpf-next/drivers/remoteproc/qcom_wcnss.c`
- Purpose: Older Qualcomm WCNSS wireless subsystem PIL driver, separate from the Q6V5 helper path and tightly coupled to the Iris RF companion.
- Important symbols/configuration: `struct wcnss_data` encodes PMU/spare register offsets plus PD and regulator requirements for Riva/Pronto variants. `struct qcom_wcnss` stores PMU/spare MMIO, optional stop-state SMEM bit, PDs/regulators, IRQs, carveout, Iris handle, and sysmon/SMD subdevices. `wcnss_start()` enables PDs and regulators, powers Iris, toggles PMU bits via `wcnss_configure_iris()`, then calls `qcom_scm_pas_auth_and_reset(WCNSS_PAS_ID)`. `wcnss_stop()` optionally asserts a stop bit and waits for `stop_done`, then shuts PAS down.
- Dependencies: SCM PAS APIs, MDT loader, PM domains/runtime PM, regulator bulk API, Qualcomm Iris child driver, sysmon and SMD subdevices, SMEM crash-string access.
- Integration role: Platform driver for legacy WCNSS targets (`riva`, `pronto-v1/v2/v3`) exposing a remoteproc instance with PAS-backed loading but custom bring-up logic.
- Risks and study notes: Unlike the Q6V5 helpers, resource release after successful start is immediate at the end of `wcnss_start()` after ready/boot wait, because the handover IRQ is documented as firing too early. That timing quirk is central to understanding failures. Probe/remove cleanup also relies on optional IRQ presence and old-device-tree fallback from power domains to regulators.

## `sources/bpf-next/drivers/remoteproc/qcom_wcnss.h`
- Purpose: Small interface header for the WCNSS/Iris split.
- Important symbols/configuration: `struct wcnss_vreg_info` defines regulator name, voltage range, load, and a `super_turbo` flag; exported Iris control APIs are `qcom_iris_probe/remove/enable/disable`.
- Dependencies: Declares only opaque `qcom_iris` and `qcom_wcnss`.
- Integration role: Shared contract between `qcom_wcnss.c` and `qcom_wcnss_iris.c`.
- Risks and study notes: `super_turbo` is defined here but unused in the visible implementation subset, so either other code consumes it or it is vestigial within this slice.

## `sources/bpf-next/drivers/remoteproc/qcom_wcnss_iris.c`
- Purpose: Helper driver for the WCNSS “iris” child node, managing XO clock and RF-related regulator supplies for supported WCN36xx/WCN36x0 variants.
- Important symbols/configuration: `struct qcom_iris` wraps an embedded device, XO clock, and regulator bulk array. `struct iris_data` tables describe regulator requirements and whether the parent should use 48 MHz XO. `qcom_iris_probe()` creates a child device from the `iris` OF node, matches compatible data, acquires clock/regulators, programs voltage/load, and reports `use_48mhz_xo` back to the parent. `qcom_iris_enable()/disable()` are simple enable/disable helpers.
- Dependencies: Device-model APIs, OF matching, clock and regulator bulk APIs, `wcnss_vreg_info` from the header.
- Integration role: Instantiated manually by `qcom_wcnss_probe()` rather than as a standalone platform driver; acts as a resource container for the main WCNSS loader.
- Risks and study notes: Lifetime is manual (`device_add`/`device_del` with custom release). Errors after `device_add()` must go through `put_device()`. There is no independent IRQ or runtime PM logic here; it is purely subordinate to the WCNSS parent.

## `sources/bpf-next/drivers/remoteproc/rcar_rproc.c`
- Purpose: Minimal Renesas R-Car Gen3 CR7 remoteproc control driver.
- Important symbols/configuration: `struct rcar_rproc` only stores a reset control. `rcar_rproc_prepare()` walks reserved-memory regions and registers each as an `rproc_mem_entry` carveout using `rcar_rproc_mem_alloc()/release()` with `ioremap_wc()`. `rcar_rproc_start()` requires a nonzero `rproc->bootaddr`, programs it via `rcar_rst_set_rproc_boot_addr()`, then deasserts reset. `rcar_rproc_ops` otherwise reuse generic ELF helpers.
- Dependencies: Remoteproc core, reserved-memory API, reset control, runtime PM, Renesas reset controller API.
- Integration role: Straightforward bridge from generic remoteproc ELF loading to R-Car reset/boot-address hardware.
- Risks and study notes: Device memory is assumed identity-mapped (`da = pa`) and limited to 32-bit addresses. Probe powers the device on via runtime PM and leaves `auto_boot` disabled. There is no custom crash or mailbox signaling in this visible code.

## `sources/bpf-next/drivers/remoteproc/remoteproc_cdev.c`
- Purpose: Character-device control interface for remoteproc instances.
- Important symbols/configuration: `rproc_cdev_write()` accepts plain-text commands `"start"`, `"stop"`, and `"detach"` and dispatches to `rproc_boot()`, `rproc_shutdown()`, and `rproc_detach()`. `rproc_device_ioctl()` supports `RPROC_SET_SHUTDOWN_ON_RELEASE` and `RPROC_GET_SHUTDOWN_ON_RELEASE`. `rproc_cdev_release()` optionally stops/detaches the processor when the fd closes if `cdev_put_on_release` is set. `rproc_char_device_add()` binds each `struct rproc` to a `cdev` using the global major allocated by `rproc_init_cdev()`.
- Dependencies: VFS/cdev APIs, `uapi/linux/remoteproc_cdev.h`, remoteproc core internals.
- Integration role: User-kernel ABI layer for remoteproc management outside sysfs/debugfs.
- Risks and study notes: The write ABI is intentionally tiny and string-based; partial/extra bytes matter because matching uses `strncmp(cmd, "...", len)`. There is no newline stripping, so userspace must send exact command text or compatible prefixes. Device count is capped by `NUM_RPROC_DEVICES` 64.
