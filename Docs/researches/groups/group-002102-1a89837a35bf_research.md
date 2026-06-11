## `sources/bpf-next/drivers/media/common/siano/smscoreapi.c`
- Core Siano transport/orchestration layer: owns global device/hotplug registries, client routing, DMA/common-buffer pools, firmware loading, mode switching, GPIO helpers, IR bring-up, and the response dispatcher; it depends on `smscoreapi.h` message/ABI definitions plus board data from `sms-cards.h` and IR support from `smsir.h`.
- Important symbols are `smscore_register_device()`, `smscore_start_device()`, `smscore_set_device_mode()`, `smscore_onresponse()`, the `smscore_fw_lkup` table, and the `siano_msgs[]` decoder; notable risks are unsynchronized registry field updates, `smscore_notify_clients()` relying on remove handlers to unregister themselves, `smscore_putbuffer()` waking waiters before enqueueing the buffer, duplicate `MSG_SMS_INIT_DEVICE_REQ` sending in `smscore_set_device_mode()`, the documented `gpio_get_res` race, and the likely mistaken export line after `smscore_led_state()` exporting `smscore_set_board_id` again.

## `sources/bpf-next/drivers/media/common/siano/smscoreapi.h`
- Public ABI/header for the Siano core: defines firmware filenames, device/mode/message enums, wire-message structs, statistics structs, GPIO config ABI, callback typedefs, and the central runtime objects `smscore_device_t`, `smscore_client_t`, and `smscore_buffer_t`.
- Integration hinges on `sendrequest_t`/`onresponse_t` callback contracts and fixed message IDs like `DVBT_BDA_CONTROL_MSG_ID`; study the layout-sensitive structs (`sms_msg_hdr`, `sms_version_res`, `sms_firmware`, stats structs) because they are effectively device protocol ABI, and note small quality issues like the misspelled `SMS_PROTOCOL_MAX_RAOUNDTRIP_MS` and the typo `propsed_mac` in another header using similar style.

## `sources/bpf-next/drivers/media/common/siano/smsdvb-debugfs.c`
- Optional debugfs bridge for Siano DVB clients: creates a USB-rooted `stats` file, captures one formatted stats snapshot per read cycle, and supports blocking/nonblocking reads with poll/waitqueue semantics; it depends on `smscoreapi.h`, `smsdvb.h`, debugfs, kref, and DVB headers.
- Key pieces are `struct smsdvb_debugfs`, the three `smsdvb_print_*stats()` formatters, and `debugfs_stats_ops`; risks are that output is write-once until reopened, formatting only happens if `stats_count == 0`, and the root is intentionally USB-only, so non-USB Siano devices get no equivalent diagnostics path.

## `sources/bpf-next/drivers/media/common/siano/smsdvb-main.c`
- DVB adaptation layer for Siano cores: hotplug-registers a DVB adapter/frontend/demux, translates firmware stats into `dtv_frontend_properties`, issues tune/statistics requests, and forwards MPEG-TS data into the software demux; it depends on the core API, board helpers from `sms-cards.h`, and debugfs hooks from `smsdvb.h`.
- Important symbols are `smsdvb_hotplug()`, `smsdvb_onresponse()`, `smsdvb_set_frontend()`, the stats update helpers, and `smsdvb_send_statistics_request()`; study how a client initially registers for `MSG_SMS_DVBT_BDA_DATA` and later claims source ID `DVBT_BDA_CONTROL_MSG_ID` via `smsclient_sendrequest()`, and watch for risks like unlocked `feed_users`, reuse of completions for synchronous operations, and use of `uvalue` to carry signed dBm-style quantities before later casting them back.

## `sources/bpf-next/drivers/media/common/siano/smsdvb.h`
- Private glue header for the DVB layer: defines `smsdvb_client_t`, debugfs printer callback types, and the reverse-engineered `RECEPTION_STATISTICS_PER_SLICES_S` layout used for `MSG_SMS_HO_PER_SLICES_IND`.
- Its main integration role is to bind `smscore` callbacks, DVB objects, and optional debugfs together; the most important study point is that `RECEPTION_STATISTICS_PER_SLICES_S` is explicitly reconstructed from observed firmware behavior, so any firmware ABI drift here would silently corrupt stats decoding.

## `sources/bpf-next/drivers/media/common/siano/smsendian.c`
- Big-endian fixup helpers for Siano message traffic: converts headers and selected payload words between little-endian wire format and CPU order, then exports those helpers for the rest of the driver stack.
- `smsendian_handle_tx_message()`, `smsendian_handle_rx_message()`, and `smsendian_handle_message_header()` are all `#ifdef __BIG_ENDIAN`; risks are limited validation of `msg_length`, assumptions that non-stream payloads are 32-bit word arrays, and special-casing only a few message types.

## `sources/bpf-next/drivers/media/common/siano/smsendian.h`
- Small public header for the endian helpers, exposing the three conversion entry points used by Siano transport code.
- Its role is purely declarative, but it matters because the conversion boundary is externalized rather than hidden inside the transport path; callers must ensure they invoke header conversion before interpreting message IDs/lengths on big-endian systems.

## `sources/bpf-next/drivers/media/common/siano/smsir.c`
- RC-core integration for Siano IR: converts firmware IR sample buffers into `ir_raw_event`s, allocates/registers an `rc_dev`, and names/parents it from board/core device metadata.
- Important symbols are `sms_ir_event()`, `sms_ir_init()`, and `sms_ir_exit()`; risks are significant here because `sms_ir_exit()` unconditionally calls both `rc_unregister_device()` and `rc_free_device()` on `coredev->ir.dev`, which looks like a double-free pattern after successful registration, and core code calls it unconditionally even when IR was never initialized.

## `sources/bpf-next/drivers/media/common/siano/smsir.h`
- Header for Siano IR support, defining `struct ir_t` embedded in `smscore_device_t` plus config-dependent IR entry points or no-op stubs when `CONFIG_SMS_SIANO_RC` is disabled.
- Integration is straightforward, but the conditional stubs mean most callers do not need `#ifdef`s; study `ir_t` fields (`dev`, `name`, `phys`, `timeout`, `controller`) because they are the state shared between `smscore` startup/teardown and raw IR event handling.

## `sources/bpf-next/drivers/media/common/ttpci-eeprom.c`
- EEPROM utility for Technotrend/Siemens/Hauppauge PCI DVB cards: reads a 20-byte encoded blob over I2C, decodes/verifies the MAC address, and exports helpers for direct decode and adapter parsing.
- Core functions are `check_mac_tt()`, `ttpci_eeprom_decode_mac()`, `ttpci_eeprom_read_encodedMAC()`, and `ttpci_eeprom_parse_mac()`; risks/study notes are the duplicated decode logic (`getmac_tt()` vs exported function), the fixed EEPROM address/offset (`0x50`, `0xcc`), and the fact that parse failures zero the proposed MAC, which is safe but can hide why probing failed unless logs are enabled.

## `sources/bpf-next/drivers/media/common/ttpci-eeprom.h`
- Minimal public header exposing MAC decode/parse helpers for the ttpci EEPROM format and importing the Linux I2C/types dependencies needed by callers.
- The main thing to notice is API surface stability: only two helpers are exported, and the prototype for `ttpci_eeprom_parse_mac()` contains a parameter-name typo (`propsed_mac`), which is harmless to C but signals old, lightly-maintained code.

## `sources/bpf-next/drivers/media/common/tveeprom.c`
- Generic TV-card EEPROM decoder focused on Hauppauge tagged EEPROMs: contains large tuner/audio/decoder lookup tables, parses tagged records into `struct tveeprom`, reports board capabilities, and provides a raw I2C read helper.
- Key entry points are `tveeprom_hauppauge_analog()` and `tveeprom_read()`; integration depends on media tuner/V4L2 enums, and the main risks are parser trust in tag lengths/offsets, magic start-offset heuristics for different bridge families, and many legacy lookup entries mapped to `TUNER_ABSENT`, so consumers need to treat decoded data as advisory rather than fully authoritative.

## `sources/bpf-next/drivers/media/common/uvc.c`
- Common UVC format lookup table: maps 16-byte UVC GUIDs to V4L2 pixel formats and exports `uvc_format_by_guid()` for use by UVC drivers/parsers.
- Its important configuration is entirely data-driven in `uvc_fmts[]`; study this file as a canonical GUID-to-fourcc mapping source, and note that unknown GUIDs simply return `NULL`, so callers must supply fallback/error handling.

## `sources/bpf-next/drivers/media/common/v4l2-tpg/Kconfig`
- Single Kconfig symbol definition for the V4L2 test pattern generator component, exposed as tristate `CONFIG_VIDEO_V4L2_TPG`.
- Integration role is purely build-time gating; study note is that this file intentionally contains no prompt/help text, so discoverability depends on the surrounding Kconfig menu hierarchy elsewhere.

## `sources/bpf-next/drivers/media/common/v4l2-tpg/Makefile`
- Build recipe for the V4L2 test pattern generator: links `v4l2-tpg-core.o` and `v4l2-tpg-colors.o` into `v4l2-tpg.o` when `CONFIG_VIDEO_V4L2_TPG` is enabled.
- The file is simple but ABI-relevant because object composition is explicit here; if symbols appear “missing,” this Makefile is the first place to confirm whether the feature was built and which translation units are part of the module.
