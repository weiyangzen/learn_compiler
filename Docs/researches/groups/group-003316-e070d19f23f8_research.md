## `sources/bpf-next/drivers/staging/fbtft/fbtft-core.c`
- Purpose: core fbdev lifecycle for small TFT panels. It allocates `fb_info`/`fbtft_par`, wires default `fbtft_ops`, parses platform/property data, requests GPIOs, initializes the panel, registers fb/backlight/sysfs, and tears everything down.
- Important symbols: `fbtft_framebuffer_alloc()`, `fbtft_register_framebuffer()`, `fbtft_probe_common()`, `fbtft_init_display()`, `fbtft_init_display_from_property()`, `fbtft_update_display()`, `fbtft_merge_fbtftops()`, module param `debug`.
- Dependencies/integration: sits on fbdev deferred I/O, gpiod, SPI or platform buses, backlight core, device properties/firmware node APIs, and helper implementations from `fbtft-io.c`, `fbtft-bus.c`, and `fbtft-sysfs.c`. Drivers override behavior by filling `struct fbtft_display`/`struct fbtft_ops`.
- Risks: both init-sequence parsers have strict sentinel/encoding requirements and hard 64-value command buffers; malformed property/init data can fail late. `fbtft_init_display_from_property()` increments through `values[]` aggressively and is worth extra scrutiny for end-of-array handling. The `txbuflen == -1` sentinel intentionally collapses to `0` unless byteswapping/emulation needs a temp buffer, which is non-obvious on first read.
- Study notes: `probe_common()` chooses transport-specific `write_register`, `write_vmem`, and GPIO write functions from `regwidth`/`buswidth`, then reapplies driver/platform overrides in precedence order. Dirty-region tracking is line-based, protected by `dirty_lock`, and deferred to `fbdefio`.

## `sources/bpf-next/drivers/staging/fbtft/fbtft-io.c`
- Purpose: low-level transport helpers for FBTFT over SPI or parallel GPIO buses.
- Important symbols: `fbtft_write_spi()`, `fbtft_write_spi_emulate_9()`, `fbtft_read_spi()`, `fbtft_write_gpio8_wr()`, `fbtft_write_gpio16_wr()`.
- Dependencies/integration: called via `par->fbtftops.write`/`read`; depends on SPI core and gpiod. The 9-bit emulation path expects `par->extra` to be preallocated by `fbtft_probe_common()`.
- Risks: the GPIO write optimization uses `static prev_data`, so state is shared across all callers and the file itself notes only one driver can safely use the optimized path at a time. `fbtft_write_spi_emulate_9()` requires `len % 8 == 0` and interprets the source as `u16` words carrying DC in bit 8.
- Study notes: `fbtft_write_spi_emulate_9()` packs eight 9-bit words into nine bytes; this is ABI-relevant if debugging logic-analyzer traces.

## `sources/bpf-next/drivers/staging/fbtft/fbtft-sysfs.c`
- Purpose: sysfs support for runtime debug level and gamma tables, plus gamma-string parsing.
- Important symbols: `fbtft_gamma_parse_str()`, `fbtft_expand_debug_value()`, `fbtft_sysfs_init()`, `fbtft_sysfs_exit()`, `debug` and `gamma` device attributes.
- Dependencies/integration: used from `fbtft-core.c` during framebuffer registration; relies on `par->gamma` metadata and optional `par->fbtftops.set_gamma`.
- Risks: parser is strict about curve/value counts and token formatting; extra separators or missing values return `-EINVAL`. Gamma updates only become persistent after both parsing and `set_gamma()` succeed.
- Study notes: shorthand debug levels `1..7` are expanded into bitmasks, so user-visible debug values may not match raw input.

## `sources/bpf-next/drivers/staging/fbtft/fbtft.h`
- Purpose: public interface for the FBTFT core, including data structures, exported helper prototypes, debug flags, and driver-registration macros.
- Important symbols: `struct fbtft_ops`, `struct fbtft_display`, `struct fbtft_platform_data`, `struct fbtft_par`, `write_reg()`, `FBTFT_REGISTER_DRIVER`, `FBTFT_REGISTER_SPI_DRIVER`.
- Dependencies/integration: all FBTFT drivers consume this header; macro-generated probe/remove glue ultimately routes into `fbtft_probe_common()`/`fbtft_remove_common()`.
- Risks: `fbtft_par` is the central mutable state object and mixes bus, fbdev, gamma, GPIO, and debug concerns; any extension must preserve those contracts. Driver-registration macros create fixed symbol names like `dt_ids`/`fbtft_driver_spi_driver`, so they are intended for one-use-per-translation-unit patterns.
- Study notes: debug flags are split between fbops and fbtftops; the shorthand levels are convenience masks, not separate logging subsystems.

## `sources/bpf-next/drivers/staging/fbtft/internal.h`
- Purpose: small internal header for non-public helpers shared inside the FBTFT core.
- Important symbols: `fbtft_sysfs_init()`, `fbtft_sysfs_exit()`, `fbtft_expand_debug_value()`, `fbtft_gamma_parse_str()`.
- Dependencies/integration: included by `fbtft-core.c` and `fbtft-sysfs.c`; keeps sysfs/gamma helpers out of the public header.
- Risks: none in the file itself; it is purely an internal declaration surface.
- Study notes: useful for separating exported driver API in `fbtft.h` from core-private plumbing.

## `sources/bpf-next/drivers/staging/greybus/Kconfig`
- Purpose: build-time feature matrix for Greybus staging drivers.
- Important symbols/config: per-class `CONFIG_GREYBUS_*` entries, `menuconfig GREYBUS_BRIDGED_PHY`, and dependency chains like `GREYBUS_AUDIO_APB_CODEC -> GREYBUS_AUDIO`.
- Dependencies/integration: controls which modules in `drivers/staging/greybus/Makefile` are compiled; many entries depend on subsystem configs such as `SND_SOC`, `SPI`, `USB`, `MMC`, `TTY`.
- Risks: help text has copy/paste mistakes, e.g. `GREYBUS_LOOPBACK` says it is for Debug Log and claims module `gb-log.ko`. `GREYBUS_CAMERA` is explicitly `BROKEN`.
- Study notes: audio is split into protocol/manager pieces under `GREYBUS_AUDIO` plus the separate APBridge codec driver under `GREYBUS_AUDIO_APB_CODEC`.

## `sources/bpf-next/drivers/staging/greybus/Makefile`
- Purpose: object composition for Greybus staging modules.
- Important symbols/config: `obj-$(CONFIG_...)` lines, shared library-like objects such as `gb-spilib.o`, and multi-object modules like `gb-firmware-y` and `gb-audio-manager-y`.
- Dependencies/integration: directly mirrors `Kconfig`; commented-out `GB_AUDIO_MANAGER_SYSFS` block can add `audio_manager_sysfs.o` and `-DGB_AUDIO_MANAGER_SYSFS`.
- Risks: the audio-manager sysfs code is not built unless that commented block is enabled, so code in `audio_manager_sysfs.c` is effectively dormant by default.
- Study notes: `ccflags-y += -I$(src)` is needed for local trace/include usage; `gb-spilib.o` is shared by firmware and Greybus SPI.

## `sources/bpf-next/drivers/staging/greybus/arche-apb-ctrl.c`
- Purpose: child platform driver that controls AP Bridge power/reset/boot mode and exposes a sysfs `state`.
- Important symbols: `struct arche_apb_ctrl_drvdata`, `coldboot_seq()`, `fw_flashing_seq()`, `standby_boot_seq()`, `poweroff_seq()`, `apb_ctrl_*()` exports, `DEVICE_ATTR_RW(state)`.
- Dependencies/integration: used by the parent Arche platform driver via exported `apb_ctrl_coldboot()`, `apb_ctrl_fw_flashing()`, etc. Depends on GPIOs, optional regulators, pinctrl, DT/property booleans such as `gb,spi-en-active-high` and `arche,init-disable`.
- Risks: `fw_flashing_seq()` calls `regulator_enable(apb->vcore/vio)` without guarding `IS_ERR()`, unlike `coldboot_seq()`, so optional regulator error-pointers look dangerous. Sequence functions do not appear serialized by a lock, despite mutable `state` and GPIO/regulator transitions. Regulator-enable failure paths do not unwind earlier enables.
- Study notes: SPI bus sharing for firmware flashing is modeled by dynamically acquiring/releasing `spi-en`; cold boot always ends by deasserting reset and marking state `ACTIVE`.

## `sources/bpf-next/drivers/staging/greybus/arche-platform.c`
- Purpose: parent Arche platform driver that powers the SVC side, handles wake-detect IRQ sequencing, populates APB child devices, and exposes a platform `state` sysfs knob.
- Important symbols: `struct arche_platform_drvdata`, wake-detect state machine `enum svc_wakedetect_state`, `arche_platform_coldboot_seq()`, `arche_platform_fw_flashing_seq()`, `arche_platform_poweroff_seq()`, PM notifier, threaded IRQ handlers.
- Dependencies/integration: controls child APBs via `device_for_each_child(..., apb_poweroff/apb_cold_boot)`, optionally toggles `usb3613_hub_mode_ctrl()`, uses DT GPIOs/clocks, and registers the APB child driver via `arche_apb_init()`.
- Risks: wake-detect behavior is timing-sensitive and encoded in IRQ state transitions around a 30 ms pulse width; race analysis matters here. Error paths after partial state changes do limited rollback. The driver relies on name parsing and device-tree layout for parent/child sequencing.
- Study notes: runtime “active” means SVC ref clock enabled and reset deasserted; APBs are only cold-booted later from the threaded wake IRQ or explicit state transitions.

## `sources/bpf-next/drivers/staging/greybus/arche_platform.h`
- Purpose: shared state enum and exported control APIs between Arche parent and APB child drivers.
- Important symbols: `enum arche_platform_state`, `arche_apb_init()/exit()`, `apb_ctrl_*()` prototypes.
- Dependencies/integration: included by both `arche-platform.c` and `arche-apb-ctrl.c`.
- Risks: very small surface; correctness depends on both sides interpreting `enum arche_platform_state` identically.
- Study notes: state values are the contract for sysfs-visible transitions in both drivers.

## `sources/bpf-next/drivers/staging/greybus/audio_apbridgea.c`
- Purpose: thin protocol wrapper layer for the special APBridgeA audio-control channel.
- Important symbols: `gb_audio_apbridgea_set_config()`, `*_register_cport()`, `*_set_tx_data_size()`, `*_prepare_*()`, `*_start_*()`, `*_stop_*()`, `*_shutdown_*()`.
- Dependencies/integration: all requests are sent with `gb_hd_output(..., GB_APB_REQUEST_AUDIO_CONTROL, true)` and are consumed by `audio_codec.c` during stream setup/start/stop.
- Risks: runtime-PM ownership is asymmetric by design: `register_cport()` does `gb_pm_runtime_get_sync()` and `unregister_cport()` does `put_autosuspend()`, so failed or abandoned flows can strand the bundle active. The functions are protocol-specific and hardcode `i2s_port` usage patterns from callers.
- Study notes: unlike standard Greybus audio protocol helpers, this path talks through the host-device control endpoint rather than `gb_operation_sync()`.

## `sources/bpf-next/drivers/staging/greybus/audio_apbridgea.h`
- Purpose: on-wire ABI definitions for the APBridgeA audio protocol.
- Important symbols: request type constants, PCM format/rate bitmasks, TX/RX direction bits, packed request structs.
- Dependencies/integration: consumed by `audio_apbridgea.c` and `audio_codec.c`.
- Risks: protocol assumptions are intentionally narrow and documented in comments; this is not a generic I2S description. Endianness is explicit with `__le16/__le32/__le64`, so structure layout is ABI-sensitive.
- Study notes: there are no response structs here because the helpers only send control requests.

## `sources/bpf-next/drivers/staging/greybus/audio_codec.c`
- Purpose: ALSA SoC dummy codec driver that bridges Greybus audio modules and APBridgeA transport/control.
- Important symbols: global `gbcodec`, stream-state helpers `gbaudio_module_enable_tx/rx()`, ALSA DAI ops `gbcodec_startup/hw_params/prepare/mute_stream/shutdown`, module registration `gbaudio_register_module()/gbaudio_unregister_module()`.
- Dependencies/integration: sits between ALSA SoC, topology/parser code, `audio_gb.c` protocol helpers, and `audio_apbridgea.c` transport helpers. Modules discovered by `audio_module.c` register themselves into the codec’s `module_list`.
- Risks: singleton `gbcodec` means the design assumes one codec instance. PCM support is hardcoded to stereo, 48 kHz, `S16_LE`, and the only built-in DAI is `apb-i2s0`. `find_data()` keys by `id`, but current module probing assigns `id = 0` to all data connections, so multi-data-cport setups look under-modeled.
- Study notes: DAPM widget events from `audio_topology.c` trigger `gbaudio_module_update()`, which steps the module-side stream state machine independently from the ALSA DAI state stored in `gbaudio_codec_dai::params`.

## `sources/bpf-next/drivers/staging/greybus/audio_codec.h`
- Purpose: shared audio driver types and exported function prototypes.
- Important symbols: `struct gbaudio_codec_info`, `struct gbaudio_module_info`, `struct gbaudio_data_connection`, stream/module state enums, device/jack bitmasks, protocol helper prototypes.
- Dependencies/integration: central header for codec, module, topology, helper, and protocol files.
- Risks: several fixed limits and assumptions are visible here, e.g. `NAME_SIZE 32`, `MAX_DAIS 2`, and state arrays of length `2` for playback/capture only.
- Study notes: `gbaudio_module_info` is the main aggregate for topology, connections, controls, widgets, jacks, and manager registration.

## `sources/bpf-next/drivers/staging/greybus/audio_gb.c`
- Purpose: thin Greybus Audio Device Class protocol helper layer using synchronous Greybus operations.
- Important symbols: `gb_audio_gb_get_topology()`, `gb_audio_gb_get/set_control()`, `gb_audio_gb_enable/disable_widget()`, `gb_audio_gb_get/set_pcm()`, `gb_audio_gb_activate/deactivate_{tx,rx}()`.
- Dependencies/integration: called from codec/topology logic to talk to module management cports.
- Risks: topology fetch trusts the remote-reported `size` once it clears a minimum `sizeof(*topo)` check; deeper bounds validation is delegated to the topology parser.
- Study notes: this file is intentionally dumb transport glue; almost all policy lives in `audio_codec.c` and `audio_topology.c`.

## `sources/bpf-next/drivers/staging/greybus/audio_helper.c`
- Purpose: ALSA SoC helper routines for DAPM widget linking/removal and control cleanup.
- Important symbols: `gbaudio_dapm_link_component_dai_widgets()`, `gbaudio_dapm_free_controls()`, `gbaudio_remove_component_controls()`.
- Dependencies/integration: used by codec module registration/unregistration to attach dynamically parsed topology pieces to the live card.
- Risks: `gbaudio_dapm_link_dai_widget()` only logs intended links; the actual `snd_soc_dapm_add_path()` call is commented out, so “linking” is currently non-operative here. The free helpers manually manipulate DAPM/path internals, which is fragile against ALSA core changes.
- Study notes: removal logic searches widgets by name within the card’s widget list, so prefixed naming from topology parsing is part of its contract.

## `sources/bpf-next/drivers/staging/greybus/audio_helper.h`
- Purpose: internal declarations for the ALSA helper routines.
- Important symbols: the three helper prototypes.
- Dependencies/integration: included by codec code only.
- Risks: none in the file itself.
- Study notes: this is a narrow internal boundary, not a public subsystem API.

## `sources/bpf-next/drivers/staging/greybus/audio_manager.c`
- Purpose: global registry for Greybus audio modules, backed by a `kset`, IDA allocation, and a linked list.
- Important symbols: `gb_audio_manager_add/remove/remove_all()`, `gb_audio_manager_dump_module()`, `manager_kset`, `modules_list`, `module_id`.
- Dependencies/integration: modules are added from `audio_module.c`; per-module sysfs objects are created by `audio_manager_module.c`; optional manager-level sysfs comes from `audio_manager_sysfs.c`.
- Risks: `manager_kset` must exist before external callers use the API. `gb_audio_manager_remove_all()` computes `is_empty` after it has already deleted every list entry, so the warning path is effectively dead.
- Study notes: list membership is protected by `modules_rwsem`, while individual object lifetime is owned by kobject refcounting.

## `sources/bpf-next/drivers/staging/greybus/audio_manager.h`
- Purpose: public API and descriptor definitions for the Greybus audio manager.
- Important symbols: `struct gb_audio_manager_module_descriptor`, `struct gb_audio_manager_module`, exported add/remove/dump APIs.
- Dependencies/integration: used by `audio_module.c` to notify higher layers about connected modules.
- Risks: descriptor name length is fixed at 64 bytes and the external ABI for sysfs/user tooling depends on these fields.
- Study notes: the manager is metadata-oriented; it does not control stream behavior directly.

## `sources/bpf-next/drivers/staging/greybus/audio_manager_module.c`
- Purpose: per-module kobject implementation and sysfs attribute definitions for manager entries.
- Important symbols: `gb_audio_manager_module_create()`, `gb_audio_manager_module_dump()`, `gb_audio_module_*_attribute`, `send_add_uevent()`.
- Dependencies/integration: called from `audio_manager.c`; exposes read-only attributes like `name`, `vid`, `pid`, `intf_id`, `ip_devices`, `op_devices`.
- Risks: attributes are declared mode `0664` even though they have no store handlers, so writes will fail at runtime via `-EIO`. The uevent environment strings use keys with spaces like `"I/P DEVICES=..."`, which is unusual and may not behave well with consumers expecting shell-style env names.
- Study notes: object creation uses `kobject_init_and_add()` beneath the manager `kset`, so sysfs layout is automatically grouped by module ID.

## `sources/bpf-next/drivers/staging/greybus/audio_manager_private.h`
- Purpose: internal manager-only declarations.
- Important symbols: `gb_audio_manager_module_create()`, `gb_audio_manager_module_dump()`, optional `gb_audio_manager_sysfs_init()`.
- Dependencies/integration: shared between manager core, module object implementation, and optional sysfs frontend.
- Risks: none in the file itself.
- Study notes: this header cleanly separates private construction/dump helpers from the public API.

## `sources/bpf-next/drivers/staging/greybus/audio_manager_sysfs.c`
- Purpose: optional top-level sysfs control plane for manually adding, removing, and dumping manager modules.
- Important symbols: `manager_sysfs_add_store()`, `manager_sysfs_remove_store()`, `manager_sysfs_dump_store()`, `gb_audio_manager_sysfs_init()`.
- Dependencies/integration: compiled only when `GB_AUDIO_MANAGER_SYSFS` is enabled from the Makefile comment block.
- Risks: `remove_store()` and numeric `dump_store()` misuse `kstrtoint()` return values, checking for `== 1`/`!= 1` even though success is `0`; those paths look broken. The `add` parser is format-sensitive and requires exact `sscanf()` input layout.
- Study notes: because this file is normally excluded from the build, these bugs may have escaped runtime coverage.

## `sources/bpf-next/drivers/staging/greybus/audio_module.c`
- Purpose: Greybus bundle driver for audio modules; it creates management/data connections, fetches/parses topology, registers with the codec, and handles incoming jack/button/stream events.
- Important symbols: `gb_audio_probe()`, `gb_audio_disconnect()`, `gbaudio_codec_request_handler()`, `gb_audio_add_mgmt_connection()`, `gb_audio_add_data_connection()`, jack/button event helpers.
- Dependencies/integration: depends on Greybus audio protocols, `audio_topology.c`, `audio_codec.c`, and the audio manager registry. Runtime PM suspend/resume simply disables/re-enables Greybus connections.
- Risks: `gb_audio_add_data_connection()` sets every `gbaudio_data_connection::id` to `0`, so multi-cport modules are not distinctly addressable by the codec-side lookup helpers. Manager descriptor `vid`/`pid` are hardcoded placeholders `2` and `3`.
- Study notes: probe requires at least one management and one data cport. Management connection request handling is the ingress path for headset/button events from hardware.

## `sources/bpf-next/drivers/staging/greybus/audio_topology.c`
- Purpose: parser and runtime control glue for Greybus-provided audio topology blobs, translating them into ALSA controls, widgets, and routes.
- Important symbols: `gbaudio_tplg_parse_data()`, `gbaudio_tplg_release()`, `find_gb_module()`, control/widget ID-name mapping helpers, DAPM event handler `gbaudio_widget_event()`, mixer/enum get/put callbacks.
- Dependencies/integration: consumes `struct gb_audio_topology` and related wire structs from Greybus headers, registers generated controls/widgets with ALSA, and calls `gb_audio_gb_*` plus `gbaudio_module_update()` during DAPM power changes.
- Risks: offset arithmetic (`control_offset`, `widget_offset`, `route_offset`) trusts remote-reported sizes with little visible bounds checking, so malformed topology data is a major parser risk. The parser rewrites names in-place to prefix `"GB %d "`, making mutability and fixed buffer sizes part of the contract. Several lookups depend on parsing those prefixed names back with `sscanf()`.
- Study notes: DAPM widgets `AIF_IN`/`AIF_OUT` are the bridge from module topology into stream setup; route controls can map either plain controls or per-widget controls via separate lists.

## `sources/bpf-next/drivers/staging/greybus/authentication.c`
- Purpose: Greybus Component Authentication Protocol driver exposing per-interface CAP operations through character devices.
- Important symbols: `struct gb_cap`, ioctl handlers for `CAP_IOC_GET_ENDPOINT_UID`, `CAP_IOC_GET_IMS_CERTIFICATE`, `CAP_IOC_AUTHENTICATE`, connection lifecycle `gb_cap_connection_init()/exit()`, class `gb_authenticate`.
- Dependencies/integration: sits on Greybus connections and runtime PM, creates `/dev` nodes with one minor per interface, and uses CAP request/response structs from `greybus_authentication.h`.
- Risks: lifetime is subtle but explicit: list lookup takes a kref, disconnect sets `disabled` under `cap->mutex`, then removes from the global list. Any changes here need to preserve that ordering. All ioctls are serialized, so long authentication operations block other users of the same interface.
- Study notes: `GB_OPERATION_FLAG_SHORT_RESPONSE` is used for variable-length certificate/signature responses; userspace provides the output buffers inside the ioctl structs.

## `sources/bpf-next/drivers/staging/greybus/bootrom.c`
- Purpose: Greybus Bootrom driver that serves staged firmware to modules, tracks request sequencing with timeouts, and handles post-download readiness.
- Important symbols: `struct gb_bootrom`, `enum next_request_type`, `gb_bootrom_firmware_size_request()`, `gb_bootrom_get_firmware()`, `gb_bootrom_ready_to_boot()`, `find_firmware()`, `bootrom_es2_fixup_vid_pid()`.
- Dependencies/integration: uses Greybus bootrom protocol ops, Linux firmware loader, delayed work for timeouts, and Greybus interface identity fields to build the firmware filename.
- Risks: protocol flow is stateful and timeout-driven; wrong ordering frees the cached firmware and leaves boot incomplete. Only stage-2 firmware is supported. Firmware-name construction depends on multiple interface IDs and an `s2l.tftf` suffix, so identity fixups materially affect which blob is loaded.
- Study notes: probe first enables TX, negotiates protocol version, optionally patches VID/PID for ES2-like interfaces, enables the full connection, arms the first timeout, then sends `AP_READY`.
