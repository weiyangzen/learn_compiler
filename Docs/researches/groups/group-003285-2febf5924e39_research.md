## `sources/bpf-next/drivers/slimbus/qcom-ngd-ctrl.c`
- Purpose: Qualcomm SLIMbus NGD controller driver that bridges the generic SLIMbus core to NGD hardware, QMI power/instance selection, DMA-backed message queues, and ADSP SSR/PDR lifecycle events.
- Important symbols: `struct qcom_slim_ngd_ctrl` is the main state carrier; `qcom_slim_qmi_*` handles QMI instance select/power; `qcom_slim_ngd_xfer_msg()` assembles SLIMbus frames and posts TX DMA; `qcom_slim_ngd_rx()` routes replies into `slim_msg_response()`; `qcom_slim_ngd_enable_stream()` emits Qualcomm user messages for stream/channel activation; runtime PM hooks drive `QCOM_SLIM_NGD_CTRL_*` state transitions.
- Dependencies/config: uses Linux SLIMbus core (`slim_controller`, `slim_msg_txn`), DMAengine, QMI/QRTR, Qualcomm SSR notifier + PDR, platform/of bindings, runtime PM, and workqueues. DT compatibles `qcom,slim-ngd-v1.5.0` / `qcom,slim-ngd-v2.1.0` select a register offset layout.
- Integration role: registers a top-level controller driver plus a child NGD platform driver; the controller exposes `get_laddr`, `enable_stream`, and `xfer_msg` callbacks into the SLIMbus framework while the child driver owns PM/QMI service discovery and worker setup.
- Risks: `qcom_slim_qmi_send_power_request()` does not check the first `qmi_txn_init()` return before sending; `qcom_slim_ngd_init_dma()` logs TX init failure but does not immediately unwind RX allocations; `of_qcom_slim_ngd_register()` returns after the first child, so visible code supports only one NGD child.
- Study notes: track three planes together when reading this file: message encoding/reply completion, QMI-powered wake/sleep, and SSR/PDR recovery that tears down DMA/QMI then re-enables the controller asynchronously.

## `sources/bpf-next/drivers/slimbus/sched.c`
- Purpose: implements SLIMbus clock-pause entry/exit sequencing for controllers.
- Important symbols: `slim_ctrl_clk_pause()` serializes reconfiguration with `sched->m_reconf`, checks pending TID transactions under `ctrl->txn_lock`, sends the three broadcast messages (`BEGIN_RECONFIGURATION`, `NEXT_PAUSE_CLOCK`, `RECONFIGURE_NOW`), and uses `pause_comp` when waking.
- Dependencies/config: depends on `struct slim_controller`, `struct slim_sched`, `slim_do_transfer()`, and controller-provided `wakeup()` when resuming from pause.
- Integration role: framework helper exported to controller/device users; it is the policy layer above transport-specific `xfer_msg`.
- Risks: wake path assumes a prior pause completed and waits a fixed 100 ms; enter-pause rejects only pending response-bearing transactions visible in `tid_idr`, not arbitrary controller-local work.
- Study notes: this file is small but central for understanding how framework-level bus state interacts with controller callbacks and transaction bookkeeping.

## `sources/bpf-next/drivers/slimbus/slimbus.h`
- Purpose: private SLIMbus framework header for controller/runtime internals not provided by the public `linux/slimbus.h`.
- Important symbols: message type/code/header macros; `struct slim_msg_txn`; helper txn constructors (`DEFINE_SLIM_*_TXN`); `struct slim_sched`, `struct slim_stream_runtime`, `struct slim_controller`; inline helpers `slim_tid_txn()` and `slim_ec_txn()` classify transactions needing TIDs or element codes.
- Dependencies/config: includes kernel core headers plus public `linux/slimbus.h`; many drivers in this subset share these constants and internal structs.
- Integration role: the glue contract between SLIMbus core logic (`sched.c`, `stream.c`) and controller drivers such as Qualcomm NGD.
- Risks: duplicated `SLIM_CL_PER_SUPERFRAME` define appears twice; consumers must interpret `rl`/header packing exactly as documented here or message formatting breaks.
- Study notes: read this first if decoding the other SLIMbus files; it establishes the internal state machines for ports, channels, scheduling, and controller callbacks.

## `sources/bpf-next/drivers/slimbus/stream.c`
- Purpose: generic SLIMbus stream lifecycle support: allocate, prepare ports/channels, enable/disable, unprepare, and free.
- Important symbols: `slim_stream_allocate()`, `slim_stream_prepare()`, `slim_stream_enable()`, `slim_stream_disable()`, `slim_stream_unprepare()`, `slim_stream_free()`; lookup tables `segdist_codes[]` and `slim_presence_rate_table[]` map audio rates to SLIMbus encoding.
- Dependencies/config: uses the private header types plus ALSA direction constants from `<uapi/sound/asound.h>`; delegates actual bus I/O to `slim_do_transfer()` or controller-specific `enable_stream`/`disable_stream`.
- Integration role: framework-side channel/port state machine for client drivers, with controller overrides for hardware-specific fast paths like Qualcomm NGD.
- Risks: `slim_stream_prepare()` ignores return values from `slim_connect_port_channel()` and does not unwind already allocated state on later failures; `slim_stream_enable()` also ignores failures from per-port define/activate helpers in the generic path.
- Study notes: the generic path emits standard core messages, while Qualcomm overrides collapse the whole activation sequence into vendor-specific user messages.

## `sources/bpf-next/drivers/soc/Kconfig`
- Purpose: top-level SoC drivers Kconfig menu; fan-out entry point for vendor-specific submenus.
- Important symbols/configuration: `menu "SOC (System On Chip) specific Drivers"` followed by `source` lines for each vendor tree, including `drivers/soc/qcom/Kconfig`, `drivers/soc/apple/Kconfig`, `drivers/soc/aspeed/Kconfig`, etc.
- Dependencies: pure Kconfig include structure, no runtime code.
- Integration role: makes all vendor SoC support discoverable from one menu.
- Risks/study notes: changes here alter visibility of entire vendor subtrees; this file is organizational rather than functional.

## `sources/bpf-next/drivers/soc/Makefile`
- Purpose: top-level build aggregation for SoC driver subdirectories.
- Important symbols/configuration: unconditional and conditional `obj-*` inclusions select vendor directories; e.g. `obj-y += apple/`, `obj-y += qcom/`, `obj-$(CONFIG_ARCH_AT91) += atmel/`.
- Dependencies: Kbuild configuration symbols determine what gets descended into.
- Integration role: build-time counterpart to `drivers/soc/Kconfig`.
- Risks/study notes: a vendor subtree can be reachable in Kconfig yet not built without corresponding `obj-*` wiring here.

## `sources/bpf-next/drivers/soc/amlogic/Kconfig`
- Purpose: Amlogic SoC submenu defining canvas, clock-measure, and SoC info options.
- Important symbols/configuration: `MESON_CANVAS`, `MESON_CLK_MEASURE`, `MESON_GX_SOCINFO`, `MESON_MX_SOCINFO`; several default to `ARCH_MESON` and select `REGMAP_MMIO` or `SOC_BUS`.
- Dependencies: mostly `ARCH_MESON` or `COMPILE_TEST`; GX/MX socinfo split by ARM64 vs ARM family.
- Integration role: enables the Amlogic drivers implemented in the adjacent source files.
- Risks/study notes: `MESON_GX_SOCINFO` and `MESON_MX_SOCINFO` are `bool`, so they are built-in only.

## `sources/bpf-next/drivers/soc/amlogic/Makefile`
- Purpose: Kbuild object list for Amlogic SoC drivers.
- Important symbols/configuration: maps each config symbol to one object file, e.g. `obj-$(CONFIG_MESON_CANVAS) += meson-canvas.o`.
- Integration role: direct build wiring for the Amlogic submenu.
- Risks/study notes: no composite objects; one config maps to one translation unit.

## `sources/bpf-next/drivers/soc/amlogic/meson-canvas.c`
- Purpose: driver for the Amlogic canvas LUT hardware used to describe framebuffer-like memory layouts.
- Important symbols: `struct meson_canvas`; exported API `meson_canvas_get()`, `meson_canvas_alloc()`, `meson_canvas_config()`, `meson_canvas_free()`; register programming via `DMC_CAV_LUT_*`.
- Dependencies/config: platform/of device, MMIO access, consumers referencing the `"amlogic,canvas"` phandle, optional endianness support from match data.
- Integration role: acts as a shared resource allocator/configurator for other display/media drivers rather than exposing a userspace interface.
- Risks: no range check on `canvas_index` in public helpers; ownership is tracked only by a `used[]` bitmap, so consumers must pair alloc/free correctly.
- Study notes: configuration writes width/stride/address in shifted units of 8 bytes and forces a readback flush after programming the LUT entry.

## `sources/bpf-next/drivers/soc/amlogic/meson-clk-measure.c`
- Purpose: debugfs clock measurement driver for many Amlogic SoCs.
- Important symbols: large `clk_msr_*[]` clock ID/name tables per SoC; `meson_measure_id()` programs measurement registers and derives Hz; `meson_measure_best_id()` backs off measurement duration on overflow; debugfs files expose per-clock and summary output.
- Dependencies/config: platform MMIO converted to `regmap`, debugfs, `regmap_read_poll_timeout`, match data selecting clock table and register layout variant.
- Integration role: diagnostic/observability driver, not a clock provider.
- Risks: summary read aborts on the first failing clock; global `measure_lock` serializes all instances system-wide; no explicit debugfs cleanup is needed because the tree is process-global but probe failures after partial creation would leave nodes.
- Study notes: two register layouts exist (`msr_reg_offset` vs `_v2`), so SoC compatibility is mostly data-driven.

## `sources/bpf-next/drivers/soc/amlogic/meson-gx-socinfo.c`
- Purpose: built-in SoC identification for newer Meson GX-family parts using secure AO syscon registers.
- Important symbols: `soc_ids[]`, `soc_packages[]`, helpers translating `socinfo` fields into family/package strings, `meson_gx_socinfo_init()` registering a `soc_device`.
- Dependencies/config: `syscon_node_to_regmap`, DT node `"amlogic,meson-gx-ao-secure"`, `SOC_BUS`.
- Integration role: publishes SoC family/package/revision data to the generic `sys_soc` framework.
- Risks: if chip-id support is disabled or zero, init aborts early; string allocations are only partially unwound on registration failure.
- Study notes: package detection is mask-based, so the same major ID maps to multiple retail SKUs depending on pack bits.

## `sources/bpf-next/drivers/soc/amlogic/meson-mx-socinfo.c`
- Purpose: built-in SoC identification for older Meson6/Meson8/Meson8b families using multiple syscon blocks.
- Important symbols: `meson_mx_socinfo_revision()`, `meson_mx_socinfo_soc_id()`, `meson_mx_socinfo_init()`; uses assist, bootrom, and optional analog-top registers to derive name/revision.
- Dependencies/config: syscon lookup by compatible string, optional analog-top node matching, `SOC_BUS`.
- Integration role: older-family counterpart to `meson-gx-socinfo.c`.
- Risks: return type is `const char *` but helpers allocate strings dynamically; failure handling frees with `kfree_const`, so lifetime assumptions depend on those allocation choices.
- Study notes: metal revision affects both the marketed SoC name and displayed revision for Meson8.

## `sources/bpf-next/drivers/soc/apple/Kconfig`
- Purpose: Apple SoC submenu for mailbox, RTKit, SART, and tunable support.
- Important symbols/configuration: `APPLE_MAILBOX`, `APPLE_RTKIT`, `APPLE_SART`, and hidden `APPLE_TUNABLE`; `APPLE_RTKIT` depends on `APPLE_MAILBOX`.
- Dependencies: `ARCH_APPLE` or `COMPILE_TEST`, with mailbox additionally depending on `PM`.
- Integration role: exposes the common Apple infrastructure layers used by peripheral drivers.
- Risks/study notes: `APPLE_TUNABLE` is tristate but has no prompt, so it is selected indirectly elsewhere.

## `sources/bpf-next/drivers/soc/apple/Makefile`
- Purpose: Kbuild composition for Apple SoC support.
- Important symbols/configuration: composite objects `apple-mailbox`, `apple-rtkit`, `apple-sart`, `apple-tunable`; RTKit links `rtkit.o` and `rtkit-crashlog.o`.
- Integration role: bundles reusable Apple IPC/memory-filter infrastructure into separate modules.
- Risks/study notes: `apple-rtkit` is a two-file library-style module, so crashlog support is not optional once RTKit is enabled.

## `sources/bpf-next/drivers/soc/apple/mailbox.c`
- Purpose: MMIO mailbox driver for Apple ASC and M3 variants, providing a 96-bit message channel between the application CPU and co-processors.
- Important symbols: `struct apple_mbox_hw` abstracts register layouts; exported API `apple_mbox_get*()`, `apple_mbox_start/stop()`, `apple_mbox_send()`, `apple_mbox_poll()`; IRQ handlers split send-empty and receive-not-empty paths.
- Dependencies/config: platform/of device, runtime PM, IRQs by name, device links for consumers, and callbacks installed by higher layers like RTKit.
- Integration role: low-level transport used by `rtkit.c` and likely other Apple coprocessor drivers.
- Risks: `apple_mbox_send()` waits by enabling the send-empty IRQ dynamically, so misuse without `apple_mbox_start()` will fail indirectly; mailbox-level IRQ ack semantics differ by hardware and are easy to misread.
- Study notes: the driver treats mailbox FIFO state plus main interrupt-controller state together; the comments explain why level-triggered interrupts require explicit mailbox acks on some paths.

## `sources/bpf-next/drivers/soc/apple/mailbox.h`
- Purpose: internal/public interface for the Apple mailbox driver.
- Important symbols: `struct apple_mbox_msg` (96-bit wire message), `struct apple_mbox` state object with RX/TX locks, completion, callback hook, and exported function prototypes.
- Dependencies/config: device/IO types and the hidden `struct apple_mbox_hw` defined privately in `mailbox.c`.
- Integration role: consumer-facing contract used by RTKit and other Apple SoC clients.
- Risks/study notes: callbacks are stored directly in the shared `struct apple_mbox`, so a mailbox instance is effectively single-consumer in this design.

## `sources/bpf-next/drivers/soc/apple/rtkit-crashlog.c`
- Purpose: parser/dumper for Apple RTKit crashlog buffers.
- Important symbols: section FourCC definitions, packed crashlog structs, per-section dump helpers (`*_dump_str`, `*_dump_mailbox`, `*_dump_regs`), and `apple_rtkit_crashlog_dump()`.
- Dependencies/config: RTKit internal header, ARM64 PSR mode constants with compile-test fallbacks, kernel logging.
- Integration role: invoked by `rtkit.c` after a crashlog buffer is copied out of shared memory.
- Risks: parsing trusts section sizes enough to advance `offset += section_size`; malformed logs can truncate or end early, though obvious header/size checks exist.
- Study notes: the footer is identified by another `CLHE` FourCC, not a separate explicit trailer struct.

## `sources/bpf-next/drivers/soc/apple/rtkit-internal.h`
- Purpose: private RTKit internal definitions shared across `rtkit.c` and `rtkit-crashlog.c`.
- Important symbols: `struct apple_rtkit` with mailbox handle, completions, power state, crash state, endpoint bitmap, shared-memory buffers, and ordered workqueue.
- Dependencies/config: public `linux/soc/apple/rtkit.h`, DMA APIs, workqueues, mailbox interface.
- Integration role: central private state model for the RTKit library.
- Risks/study notes: the include guard name has a typo (`INTERAL`), but it is self-consistent within this header.

## `sources/bpf-next/drivers/soc/apple/rtkit.c`
- Purpose: Apple RTKit IPC library implementing protocol negotiation, endpoint discovery, power-state management, shared-buffer setup, syslog/crashlog handling, and app-endpoint message dispatch.
- Important symbols: management message type/bitfield definitions; lifecycle API `apple_rtkit_init/free/reinit/boot/shutdown/poweroff/idle/quiesce/wake`; transport API `apple_rtkit_send_message()`, `apple_rtkit_start_ep()`, `apple_rtkit_poll()`; RX path queues `struct apple_rtkit_rx_work` onto an ordered workqueue.
- Dependencies/config: mailbox transport, RTKit ops callbacks, DMA-coherent shared memory or caller-provided `shmem_setup`, completions for boot/power acks.
- Integration role: reusable mid-layer for Apple coprocessor drivers that speak RTKit over an Apple mailbox.
- Risks: many internal message sends ignore return values after logging intent; endpoint validity is mostly runtime-checked via the discovered bitmap; crash handling marks the instance unusable until `reinit()`.
- Study notes: boot completion is split across endpoint-map discovery and IOP/AP power-state acknowledgements; system endpoints are auto-started once the last endpoint bitmap arrives.

## `sources/bpf-next/drivers/soc/apple/sart.c`
- Purpose: driver for Apple SART DMA allowlist hardware, exposing APIs to add/remove physical ranges that selected devices may DMA to.
- Important symbols: `struct apple_sart_ops` abstracts three hardware versions; exported `devm_apple_sart_get()`, `apple_sart_add_allowed_region()`, `apple_sart_remove_allowed_region()`; shutdown clears non-protected entries.
- Dependencies/config: platform/of device, consumer phandle `"apple,sart"`, device links, MMIO register programming.
- Integration role: shared DMA filtering service for consumers such as NVMe-related coprocessor drivers.
- Risks: `sart_set_entry()` shifts `paddr` by `size_shift` and `size` by `paddr_shift`; in visible code those shifts are equal for all current variants, but the implementation assumes that symmetry.
- Study notes: bootloader-programmed entries are preserved via `protected_entries`, so driver-managed regions only use the remaining slots.

## `sources/bpf-next/drivers/soc/apple/tunable.c`
- Purpose: parses and applies bootloader-supplied Apple hardware “tunables” encoded as `(offset, mask, value)` triples.
- Important symbols: `devm_apple_tunable_parse()` validates DT property layout against a resource window; `apple_tunable_apply()` performs masked read-modify-write sequences.
- Dependencies/config: DT property parsing, MMIO access, exported `linux/soc/apple/tunable.h` types.
- Integration role: helper library for Apple drivers that need per-device/per-boot-stage register patch lists rather than fixed constants.
- Risks: no locking around apply; callers must ensure exclusive access to the target register block when applying tunables.
- Study notes: parse-time sanity checks intentionally catch bootloader bugs such as unaligned offsets or offsets outside the target resource.

## `sources/bpf-next/drivers/soc/aspeed/Kconfig`
- Purpose: ASPEED SoC submenu for LPC control/snoop, UART routing, P2A bridge control, and SoC info.
- Important symbols/configuration: `ASPEED_LPC_CTRL`, `ASPEED_LPC_SNOOP`, `ASPEED_UART_ROUTING`, `ASPEED_P2A_CTRL`, `ASPEED_SOCINFO`; most select `REGMAP` and `MFD_SYSCON`.
- Dependencies: `ARCH_ASPEED` or `COMPILE_TEST`; `ASPEED_SOCINFO` selects `SOC_BUS`.
- Integration role: exposes the BMC-host bridge and SoC identification drivers under one vendor menu.
- Risks/study notes: several options create userspace-facing misc devices, so enabling them changes system attack surface.

## `sources/bpf-next/drivers/soc/aspeed/Makefile`
- Purpose: Kbuild object list for ASPEED SoC drivers.
- Important symbols/configuration: one object per config symbol, including misc-device style drivers and `aspeed-socinfo.o`.
- Integration role: build-time mapping for the ASPEED submenu.
- Risks/study notes: all listed objects are standalone translation units, no composite modules.

## `sources/bpf-next/drivers/soc/aspeed/aspeed-lpc-ctrl.c`
- Purpose: misc-device driver that controls ASPEED LPC firmware/memory windows and exposes an mmap-able reserved memory region.
- Important symbols: `struct aspeed_lpc_ctrl`; ioctls `ASPEED_LPC_CTRL_IOCTL_GET_SIZE` and `ASPEED_LPC_CTRL_IOCTL_MAP`; HICR5/HICR6/HICR7/HICR8 programming defines the host-to-BMC mapping.
- Dependencies/config: syscon regmap from parent LPC node, optional reserved memory and host flash DT references, optional AST2600 SCU regmap for FWH2AHB, clock enable, miscdevice.
- Integration role: userspace-facing control plane for host firmware and memory access over LPC.
- Risks: mappings are security-sensitive; ioctl validation is careful but userspace still directly controls host-visible windows; `file_aspeed_lpc_ctrl()` and `file->private_data` usage are subtle because the ioctl also casts `file->private_data` to `struct device *`.
- Study notes: the code documents HICR7/HICR8 bit semantics well; understanding those comments is key to the mapping model.

## `sources/bpf-next/drivers/soc/aspeed/aspeed-lpc-snoop.c`
- Purpose: misc-device driver exposing one or two LPC snoop channels that capture host writes to selected LPC I/O ports into FIFOs.
- Important symbols: `struct aspeed_lpc_snoop_channel`, `channel_cfgs[]`, IRQ handler `aspeed_lpc_snoop_irq()`, user read/poll file ops, and `aspeed_lpc_enable_snoop()`.
- Dependencies/config: syscon regmap from parent LPC node, shared IRQ, clock, DT property `snoop-ports`, miscdevice per enabled channel.
- Integration role: passive host-observation facility, commonly for POST code capture.
- Risks: on FIFO overflow the oldest byte is discarded; channel teardown notes a concurrent-reader safety caveat; probe succeeds if at least one channel is configured.
- Study notes: AST2400 vs AST2500/2600 differences are data-driven via `has_hicrb_ensnp`.

## `sources/bpf-next/drivers/soc/aspeed/aspeed-p2a-ctrl.c`
- Purpose: misc-device driver controlling the ASPEED P2A bridge that exposes BMC memory to the host through VGA/P2A windows.
- Important symbols: `struct aspeed_p2a_ctrl`, per-user tracking `struct aspeed_p2a_user`, ioctls `ASPEED_P2A_CTRL_IOCTL_SET_WINDOW` / `GET_MEMORY_CONFIG`, region tables in `ast2400_model_data` and `ast2500_model_data`.
- Dependencies/config: parent syscon regmap, optional reserved memory for mmap, miscdevice, mutex-based reference tracking across readers and read-writers.
- Integration role: userspace control plane for enabling read-only bridge access or turning specific address regions read-write.
- Risks: bridge exposure is highly security-sensitive; region access is reference-counted per user but not persisted beyond process lifetime; no clock gating/runtime PM here, just register control.
- Study notes: read-only mode merely enables the bridge, while read-write mode additionally clears protection bits for overlapping configured regions.

## `sources/bpf-next/drivers/soc/aspeed/aspeed-socinfo.c`
- Purpose: early SoC identification for ASPEED BMCs.
- Important symbols: `rev_table[]`, `siliconid_to_name()`, `siliconid_to_rev()`, and `aspeed_socinfo_init()` registering a `soc_device`.
- Dependencies/config: direct DT-compatible node lookup for `"aspeed,silicon-id"`, MMIO mapping, optional second resource for a 64-bit chip ID, `SOC_BUS`.
- Integration role: exposes family/revision/serial information very early (`early_initcall`).
- Risks: code assumes the compatible node exists before checking `of_device_is_available(np)`; the visible snippet does not guard `np == NULL` first.
- Study notes: `soc_id` is the raw silicon ID string, while `family` and `revision` are derived human-readable fields.

## `sources/bpf-next/drivers/soc/aspeed/aspeed-uart-routing.c`
- Purpose: sysfs-based runtime routing control for ASPEED UART/IO mux selections.
- Important symbols: `struct aspeed_uart_routing_selector`, per-SoC selector tables, generic show/store handlers operating on `HICR9`/`HICRA` bitfields, and attribute groups for AST2500 vs AST2600.
- Dependencies/config: parent syscon regmap, platform/of matching, sysfs attribute group creation.
- Integration role: simple admin/debug interface for switching UART source/destination routing without a dedicated char device.
- Risks: writes go straight to mux registers from sysfs; invalid string matching returns `-EINVAL`; no locking beyond regmap serialization.
- Study notes: the per-selector `options[]` arrays are the authoritative mapping between human-readable route names and encoded mux values.

## `sources/bpf-next/drivers/soc/atmel/Kconfig`
- Purpose: Atmel/Microchip SoC submenu entries for SoC ID and SFR support.
- Important symbols/configuration: `AT91_SOC_ID` enables SoC bus registration; `AT91_SOC_SFR` enables the SFR/NVMEM driver.
- Dependencies: `ARCH_AT91` or `COMPILE_TEST`; `AT91_SOC_ID` defaults on for `ARCH_AT91`.
- Integration role: configuration gates for the two Atmel source files in this subset.
- Risks/study notes: `AT91_SOC_ID` is `bool`, so SoC ID support is always built-in when enabled.

## `sources/bpf-next/drivers/soc/atmel/Makefile`
- Purpose: Kbuild object mapping for Atmel SoC support.
- Important symbols/configuration: `obj-$(CONFIG_AT91_SOC_ID) += soc.o`, `obj-$(CONFIG_AT91_SOC_SFR) += sfr.o`.
- Integration role: build-time mapping for the Atmel submenu.
- Risks/study notes: straightforward two-object vendor subtree.

## `sources/bpf-next/drivers/soc/atmel/sfr.c`
- Purpose: exposes the SAMA5 SFR serial-number registers as a read-only NVMEM provider and seeds kernel randomness with that serial data.
- Important symbols: `atmel_sfr_read()`, `atmel_sfr_nvmem_config`, `atmel_sfr_probe()`, constants `SFR_SN0` and `SFR_SN_SIZE`.
- Dependencies/config: syscon regmap on the device node, NVMEM framework, randomness API.
- Integration role: hardware-identity helper service for other kernel/userspace consumers via NVMEM.
- Risks: `bytes / 4` is passed to `regmap_bulk_read()`, so callers rely on 32-bit aligned NVMEM access parameters from the fixed config.
- Study notes: serial data is not parsed here; it is just exposed verbatim and also fed into entropy.

## `sources/bpf-next/drivers/soc/atmel/soc.c`
- Purpose: built-in SoC identification for a wide range of AT91/SAMA/SAM families by reading CIDR/EXID from DBGU or CHIPID blocks.
- Important symbols: large `socs[]` match table built with `AT91_SOC()`; `at91_get_cidr_exid_from_dbgu()`, `at91_get_cidr_exid_from_chipid()`, `at91_soc_init()`, and `atmel_soc_device_init()`.
- Dependencies/config: OF compatible-node lookup, direct MMIO reads, `sys_soc` registration, family-specific match constants from `soc.h`.
- Integration role: converts raw chip IDs into standardized `soc_device` family/name/revision metadata.
- Risks: correctness is data-table driven, so bad CIDR/EXID constants would silently misidentify parts; fallback path returns `NULL` rather than structured errors in some cases.
- Study notes: later SoCs moved identification registers from DBGU into a dedicated CHIPID block, and the init path explicitly tries both.

## `sources/bpf-next/drivers/soc/atmel/soc.h`
- Purpose: shared AT91/SAMA SoC identification definitions and match constants.
- Important symbols: `struct at91_soc`, `AT91_SOC()` initializer macro, prototype for `at91_soc_init()`, and the long list of CIDR/EXID constants for supported parts.
- Dependencies/config: `linux/sys_soc.h`; consumed by `soc.c`.
- Integration role: data/ABI header for the Atmel SoC identification implementation.
- Risks/study notes: this file is effectively the device-ID database; when extending support, most changes land here plus `socs[]`.

## `sources/bpf-next/drivers/soc/bcm/Kconfig`
- Purpose: Broadcom SoC submenu root for STB support.
- Important symbols/configuration: `SOC_BRCMSTB` selects `SOC_BUS` and gates inclusion of `drivers/soc/bcm/brcmstb/Kconfig`.
- Dependencies: `ARCH_BRCMSTB`, `BMIPS_GENERIC`, or `COMPILE_TEST`.
- Integration role: top-level enable for the Broadcom STB subtree in this subset.
- Risks/study notes: on its own this option mostly enables support code; feature-specific settings live in the nested submenu.

## `sources/bpf-next/drivers/soc/bcm/Makefile`
- Purpose: Kbuild entry for Broadcom SoC support.
- Important symbols/configuration: `obj-$(CONFIG_SOC_BRCMSTB) += brcmstb/`.
- Integration role: build-time fan-out into the STB subtree.
- Risks/study notes: all functionality in this subset sits behind the single `SOC_BRCMSTB` gate.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/Kconfig`
- Purpose: Broadcom STB-specific submenu extension.
- Important symbols/configuration: `BRCMSTB_PM` enables suspend/resume support, defaults `y`, depends on `PM && BMIPS_GENERIC`.
- Integration role: feature flag for the `pm/` subdirectory referenced by the Makefile.
- Risks/study notes: only PM support is exposed here in the visible subset.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/Makefile`
- Purpose: Kbuild object list for Broadcom STB common code and optional PM support.
- Important symbols/configuration: always builds `common.o` and `biuctrl.o`; conditionally includes `pm/` when `CONFIG_BRCMSTB_PM` is enabled.
- Integration role: final build wiring for the visible Broadcom STB subtree.
- Risks/study notes: `common.o` and `biuctrl.o` are referenced here but not included in the prompt, so their behavior should not be inferred beyond their existence.
