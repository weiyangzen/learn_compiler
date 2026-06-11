## `sources/bpf-next/drivers/media/usb/dvb-usb/af9005-fe.c`
Purpose: DVB-T frontend implementation for the Afatech AF9005 USB stick. It owns demod state, initializes the OFDM core, attaches one of two supported tuners from EEPROM metadata, tunes bandwidth/frequency, exposes DVB frontend ops, and maintains BER/UNC statistics.

Important symbols/configuration:
- `struct af9005_fe_state`: frontend-private state, including saved AGC/TOP/retrain defaults, statistics, LED/opened tracking, and embedded `dvb_frontend`.
- AGC helpers: `af9005_write_word_agc()` / `af9005_read_word_agc()` pack/unpack 10-bit values split across low register + selected high bits.
- Statistics path: `af9005_is_fecmon_available()`, `af9005_get_pre_vit_err_bit_count()`, `af9005_get_post_vit_err_cw_count()`, `af9005_get_statistic()`, reset helpers. Statistics are refreshed on a 250 ms cadence via `next_status_check`.
- Bandwidth/coefficients: `af9005_fe_program_cfoe()` hardcodes coefficient tables for 6/7/8 MHz and writes raw OFDM addresses `0xAE00..0xAE17`; `af9005_fe_select_bw()` programs `xd_g_reg_bw`.
- Init/tuning: `af9005_fe_init()` performs reset, OFSM clock manipulation, script playback from `af9005-script.h`, snapshots original FCW/TOP/unplug thresholds, and attaches either `mt2060` or `qt1010`.
- Frontend ops: `af9005_fe_ops` provides `init`, `sleep`, `ts_bus_ctrl`, set/get frontend, read status/BER/strength/UC blocks.

Dependencies:
- AF9005 transport/register helpers from `af9005.c` and constants from `af9005.h`.
- Generated init script from `af9005-script.h`.
- External tuners via `mt2060_attach` and `qt1010_attach`.
- DVB core types/APIs and `do_div` from `<asm/div64.h>`.

Integration role:
- This is the device-specific demod/tuner control layer underneath the generic `dvb-usb` adapter in `af9005.c`.
- `af9005_fe_attach()` allocates state and installs `af9005_fe_ops`; `af9005_frontend_attach()` in `af9005.c` calls it.

Risks:
- Several magic raw addresses and comments explicitly say bit meanings are unknown; behavior is partly reverse-engineered from Windows traces.
- `af9005_get_statistic()` appears to misuse `do_div`: `state->ber = do_div(numerator, denominator)` stores the remainder, not the quotient, unless the macro semantics are intentionally relied upon elsewhere.
- Some readiness/error returns use ad hoc positive codes (`100`, `101`, `102`) instead of standard errno.
- `af9005_fe_read_status()` passes `mp2if_sync_byte_locked_pos` as both bit position and length in one call; if the length should be `mp2if_sync_byte_locked_len`, that is a latent bug.
- `opened` is reference-counted without bounds checks.

Study notes:
- The init flow is the key path: OFDM reset -> script load -> save defaults -> tuner attach.
- Retuning always restores saved FCW/TOP thresholds before applying bandwidth and tuner params.
- Signal strength is a synthetic value from RF/IF gain, not calibrated dBm.
- `read_snr` is intentionally unimplemented.

## `sources/bpf-next/drivers/media/usb/dvb-usb/af9005-remote.c`
Purpose: Standalone AF9005 remote-control decoder module exporting a keymap and raw pulse decoder used by the main AF9005 USB driver.

Important symbols/configuration:
- `rc_map_af9005_table[]`: two sets of custom/data pairs mapped to Linux keycodes, likely for two remote variants.
- `repeatable_keys[]`: only volume/channel keys generate repeats.
- `af9005_rc_decode()`: interprets raw timing data. It detects repeat frames by comparing `space * 3 < mark`, otherwise parses 32 bits from 4-byte mark/space chunks, validates `0xfe` prefix and `dat == ~invdat`, and translates through the exported table.
- Module debug knob: `dvb_usb_af9005_remote_debug`.

Dependencies:
- `af9005.h` for `dvb_usb_device`, logging helpers, and shared types.
- Linux IR keycodes and `rc_map_table` helpers like `rc5_custom()` / `rc5_data()`.

Integration role:
- `af9005.c` dynamically requests `af9005_rc_decode`, `rc_map_af9005_table`, and `rc_map_af9005_table_size` via `symbol_request()` during module init. If unavailable, remote support is disabled.

Risks:
- Decoder is tightly coupled to one raw timing format and ignores all unknown or malformed frames silently.
- Repeat support is intentionally limited; other keys never auto-repeat.
- Exported globals are mutable, not `const`.

Study notes:
- This is not using modern rc-core decoding infrastructure; it is a legacy decoder shim.
- The main driver only polls raw remote bytes and delegates all protocol interpretation here.

## `sources/bpf-next/drivers/media/usb/dvb-usb/af9005-script.h`
Purpose: Auto-generated AF9005 register initialization script extracted from a Windows driver blob and replayed during frontend init.

Important symbols/configuration:
- `typedef struct { u16 reg; u8 pos; u8 len; u8 val; } RegDesc;`
- `static RegDesc script[]`: ordered list of masked register writes. Entries contain address plus bitfield position/length, so callers use `af9005_write_register_bits()` rather than direct byte writes.

Dependencies:
- Consumed by `af9005_fe_init()` in `af9005-fe.c`.
- Implicitly depends on the AF9005 register map in `af9005.h`.

Integration role:
- Provides bulk demodulator configuration without encoding register values directly in `af9005-fe.c`.
- `af9005_fe_init()` also mines this array to cache the original FCW and unplug-threshold values for later restore during retune.

Risks:
- Generated from reverse-engineered binary data; semantic intent of most entries is undocumented.
- Stored as mutable `static` array rather than `static const`.
- Any mismatch between script contents and register definitions will be hard to diagnose because the script has no symbolic names.

Study notes:
- For understanding the driver, treat this as firmware-like data rather than logic.
- The header comment documents provenance and extraction steps, which matters for maintenance.

## `sources/bpf-next/drivers/media/usb/dvb-usb/af9005.c`
Purpose: Core AF9005 USB transport driver. It implements USB control protocol, firmware download/boot handshake, register and tuner I/O, DVB-USB device properties, PID filtering, remote polling, LED control, and driver/module registration.

Important symbols/configuration:
- Module params: `debug`, `led`, `dump_eeprom`.
- `struct af9005_device_state`: USB command sequence counter, LED state, and shared transfer buffer.
- Low-level transport:
  - `af9005_generic_read_write()` handles register/tuner USB packets with sequencing and reply validation.
  - Register helpers: `af9005_read/write_ofdm_register[s]`, `af9005_read/write_register_bits()`.
  - Tuner/I2C bridge: `af9005_read/write_tuner_registers()`, plus `af9005_i2c_xfer()` implementing a minimal `i2c_algorithm`.
  - Generic command channel: `af9005_send_command()`.
  - EEPROM reads: `af9005_read_eeprom()`.
- Firmware boot:
  - `af9005_boot_packet()` constructs three boot packet types (`FW_CONFIG`, `FW_CONFIRM`, `FW_BOOT`) and validates replies.
  - `af9005_download_firmware()` pushes `af9005.fw` in fixed `FW_BULKOUT_SIZE` chunks.
- Device behavior:
  - `af9005_led_control()`, `af9005_frontend_attach()`, `af9005_rc_query()`, `af9005_pid_filter_control()`, `af9005_pid_filter()`, `af9005_identify_state()`.
- `af9005_properties`: one-adapter, one-frontend device descriptor set with PID filter support, bulk streaming endpoint `0x04`, firmware hook, I2C adapter, legacy RC polling.

Dependencies:
- `af9005.h` for protocol constants, register definitions, and exported frontend attach.
- `dvb-usb` framework for `dvb_usb_device_init`, streaming, and RC plumbing.
- Optional `af9005-remote` module via `symbol_request()`.

Integration role:
- This is the top-level device driver that binds USB IDs, loads firmware, exposes an I2C bus to tuner drivers, and delegates frontend-specific logic to `af9005-fe.c`.

Risks:
- Firmware download assumes `fw->size` is an exact multiple of `FW_BULKOUT_SIZE`; any remainder bytes are ignored.
- `af9005_send_command()` validates reply fields even if `dvb_usb_generic_rw()` failed, which can mix transport errors with stale buffer checks.
- `af9005_i2c_xfer()` is intentionally incomplete: warns for `num > 2` and only supports the patterns its tuners use.
- Several register interactions clear status bits by writing to addresses/bitfields with names that do not quite match the operation, which is easy to get wrong.
- Remote support depends on legacy symbol lookup and may be absent at runtime.

Study notes:
- The driver has three layered protocols: boot firmware packets, generic command packets, and generic register/tuner R/W packets.
- `af9005_write_tuner_registers()` / `af9005_read_tuner_registers()` are really firmware-mediated I2C transactions, not direct tuner MMIO.
- `identify_state()` uses the same boot handshake as firmware download to distinguish cold vs warm devices.

## `sources/bpf-next/drivers/media/usb/dvb-usb/af9005.h`
Purpose: Shared AF9005 interface/header. It defines debug macros, firmware/protocol constants, the enormous AF9005 register/bitfield map, MPEG transport register aliases, and exported function prototypes used across the AF9005 source set.

Important symbols/configuration:
- Logging macros keyed off `dvb_usb_af9005_debug`: `deb_info`, `deb_xfer`, `deb_rc`, `deb_reg`, `deb_i2c`, `deb_fw`.
- Firmware/protocol constants: `FW_BULKOUT_SIZE`, boot packet enum, command types (`AF9005_REGISTER_RW`, `AF9005_CMD_*`), special pseudo-registers like `APO_REG_I2C_RW_SILICON_TUNER`.
- Register namespace: hundreds of `xd_*` address macros plus `*_pos`/`*_len` metadata for bitfield accesses. This drives almost all register traffic in `af9005.c` and `af9005-fe.c`.
- Transport/MPEG registers: `XD_MP2IF_*`.
- Cross-file exports: frontend attach, register/tuner helpers, command/eeprom helpers, LED control, RC decoder artifacts, and `regmask[8]`.

Dependencies:
- Includes `dvb-usb.h`.
- Referenced by every AF9005 implementation file.

Integration role:
- Central ABI-like contract for the AF9005 driver family: address map, command protocol identifiers, and callable helpers all live here.

Risks:
- The header is hand-maintained and extremely dense; register alias collisions or stale bitfield metadata would silently break many call sites.
- Some symbols overlap the same address/bit positions with different semantic names, reflecting reverse-engineered uncertainty.
- The prototype `af9005_tuner_attach()` is declared but not defined in the provided subset.

Study notes:
- Understanding this driver requires treating this header as the hardware spec.
- The `(addr, pos, len)` pattern explains why most code uses `af9005_write_register_bits()` instead of raw byte writes.
- Naming mixes documented registers with placeholders like `dummy`/`noname`, signaling incomplete hardware knowledge.

## `sources/bpf-next/drivers/media/usb/dvb-usb/az6027.c`
Purpose: USB DVB-S/S2 driver for the Azurewave AZ6027 family. It sets up STB0899 demod and STB6100 tuner configuration, implements vendor USB control transport, I2C bridging, streaming control, CAM/CI support, LNB voltage switching, frontend reset/power sequencing, device matching, and legacy RC placeholders.

Important symbols/configuration:
- `struct az6027_device_state`: CI interface object, CI mutex, power state byte.
- Demod/tuner init tables:
  - `az6027_stb0899_s1_init_1[]` and `az6027_stb0899_s1_init_3[]` are large register-init arrays terminated by `{0xffff, 0xff}`.
  - `az6027_stb0899_config` wires those tables plus standard DVB-S2 init arrays into the STB0899 driver.
  - `az6027_stb6100_config` sets tuner address/refclock.
- USB control helpers: `az6027_usb_in_op()` and `az6027_usb_out_op()` use vendor control transfers under `d->usb_mutex`.
- CI/CAM support: `az6027_ci_*` functions implement EN50221 attribute/control memory access, slot reset, TS enable, presence polling, and `az6027_ci_init()/uninit()`.
- Frontend/device control: `az6027_streaming_ctrl()`, `az6027_set_voltage()`, `az6027_frontend_poweron()`, `az6027_frontend_reset()`, `az6027_frontend_tsbypass()`, `az6027_frontend_attach()`.
- I2C bridge: `az6027_i2c_xfer()` translates specific message forms for device addresses `0x99`, `0xd0`, and `0xc0` into vendor requests `0xBE`, `0xB9`, and `0xBD`.
- `az6027_properties`: one adapter/frontend, Cypress FX2 control type, firmware name, bulk endpoint `0x02`, eight USB ID variants.

Dependencies:
- Local header `az6027.h`.
- External demod/tuner drivers: STB0899 and STB6100.
- CA support via `<media/dvb_ca_en50221.h>`.
- `dvb-usb` framework and Linux USB/I2C APIs.

Integration role:
- Full device driver for AZ6027-class satellite adapters, including optional CAM slot management in addition to DVB frontend setup.

Risks:
- Many USB operations ignore return values from subordinate calls or flatten all failures to `-EIO`, reducing diagnosability.
- `az6027_i2c_xfer()` is highly device-specific and branches on hardcoded I2C addresses rather than generic message semantics.
- Several heap allocations use fixed `12` or `256` byte buffers without clear protocol-bound documentation.
- The remote-control implementation is effectively stubbed.
- `power_state` exists in `struct az6027_device_state` but is unused in the visible code.

Study notes:
- The driver’s complexity is mostly in USB control/I2C bridging and CI support; demod tuning is delegated to STB0899/STB6100.
- Request codes matter: `0xBC` streaming/power, `0xC0` reset, `0xC1..0xC8` CAM/CI, `0xB9/0xBD/0xBE` I2C-style access.
- `frontend_attach()` powers up, resets, attaches demod, attaches tuner, then binds `set_voltage` and initializes CI.

## `sources/bpf-next/drivers/media/usb/dvb-usb/az6027.h`
Purpose: Minimal shared header for the AZ6027 driver.

Important symbols/configuration:
- `DVB_USB_LOG_PREFIX "az6027"`.
- Debug variable declaration `extern int dvb_usb_az6027_debug;`.
- Debug macros: `deb_info`, `deb_xfer`, `deb_rc`, `deb_fe`.

Dependencies:
- Includes `dvb-usb.h`.

Integration role:
- Provides consistent logging hooks used by `az6027.c`.

Risks:
- Include guard name `_DVB_USB_VP6027_H_` does not match file/device name, suggesting copy/rename history.
- Header contains no protocol constants or prototypes, so most coupling remains file-local in `az6027.c`.

Study notes:
- This file is intentionally thin; most interesting protocol surface is embedded directly in the `.c` file.

## `sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2-core.c`
Purpose: Core USB driver for the TerraTec/qanu Cinergy T2 DVB-T adapter. It controls streaming and power over a simple endpoint-1 command protocol, attaches the frontend, polls the remote, and registers the device with `dvb-usb`.

Important symbols/configuration:
- `struct cinergyt2_state`: shared command buffer plus RC repeat counter.
- USB command helpers are inline in feature functions rather than abstracted:
  - `cinergyt2_streaming_ctrl()` sends `CINERGYT2_EP1_CONTROL_STREAM_TRANSFER`.
  - `cinergyt2_power_ctrl()` sends `CINERGYT2_EP1_SLEEP_MODE`.
  - `cinergyt2_frontend_attach()` attaches the frontend then requests firmware version via `CINERGYT2_EP1_GET_FIRMWARE_VERSION`.
- RC support:
  - `rc_map_cinergyt2_table[]` maps remote scancodes to keycodes.
  - `RC_REPEAT_DELAY` and `repeatable_keys[]` gate repeat generation.
  - `cinergyt2_rc_query()` polls `CINERGYT2_EP1_GET_RC_EVENTS`, treats `0xff` as repeat, and uses `dvb_usb_nec_rc_key_to_event()` after hacking the buffer so checksum/custom fields fit what the helper expects.
- `cinergyt2_properties`: one frontend, bulk stream endpoint `0x02`, control endpoint `1`, power callback, legacy RC polling, single warm USB ID.

Dependencies:
- `cinergyT2.h` for command IDs and protocol structs.
- `cinergyT2-fe.c` via `cinergyt2_fe_attach()`.
- `dvb-usb` core.

Integration role:
- Top-level USB binding and common control plane for the Cinergy T2. The actual tuner/status protocol specifics live in the frontend file.

Risks:
- `frontend_attach()` allocates/attaches frontend before validating device responsiveness; on the error path it manually calls `release()` but leaves behavior dependent on attach success ordering.
- RC decode path depends on a protocol-specific hack (`st->data[2] = ~st->data[1]`) to satisfy the generic NEC helper.
- No firmware-download path is present; driver assumes a warm device.

Study notes:
- This device protocol is much simpler than AF9005: one-byte command IDs over the generic bulk control endpoint.
- RC repeat handling is host-side stateful rather than device-provided.

## `sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2-fe.c`
Purpose: Frontend implementation for the Cinergy T2 DVB-T adapter. It converts DVB properties into a device TPS bitfield, sends tune requests, caches tuner status, and exposes the DVB frontend ops.

Important symbols/configuration:
- `compute_tps()`: encodes code rates, modulation, transmission mode, guard interval, and hierarchy into a 16-bit TPS word. Invalid/auto values fall back to zero-coded defaults.
- `struct cinergyt2_fe_state`: embedded frontend, parent device pointer, private command buffer/mutex, and last `dvbt_get_status_msg`.
- Status readers:
  - `cinergyt2_fe_read_status()` issues `CINERGYT2_EP1_GET_TUNER_STATUS`, caches the structured reply, and derives `fe_status` bits from `gain` and `lock_bits`.
  - `read_ber`, `read_unc_blocks`, `read_signal_strength`, `read_snr` read cached status fields rather than polling separately.
- Tuning:
  - `cinergyt2_fe_set_frontend()` fills `struct dvbt_set_parameters_msg` with `cmd`, kHz frequency, bandwidth code, and computed TPS, then sends it with `dvb_usb_generic_rw`.
  - `cinergyt2_fe_get_tune_settings()` sets `min_delay_ms = 800`.
- `cinergyt2_fe_ops` declares DVB-T capability set and operation hooks.

Dependencies:
- `cinergyT2.h` for protocol structs, command IDs, and `DRIVER_NAME`.
- `dvb-usb` transport via the parent device.

Integration role:
- Adapter-specific frontend logic attached by `cinergyT2-core.c`. It is the protocol translator between Linux DVB frontend properties and the Cinergy endpoint-1 command/status format.

Risks:
- Status-derived metrics depend on `read_status()` having run recently; `read_ber`/`read_snr` do not refresh hardware themselves.
- `compute_tps()` silently substitutes defaults for unsupported/auto values, which may hide caller mistakes.
- `freq` is truncated from Hz to kHz.

Study notes:
- The protocol is structured and documented enough that messages are represented as packed structs, unlike AF9005’s raw register programming.
- `lock_bits` interpretation is central to understanding status behavior.

## `sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2.h`
Purpose: Shared protocol/header for the Cinergy T2 driver and frontend.

Important symbols/configuration:
- Debug namespace and masks: `deb_info`, `deb_xfer`, `deb_pll`, `deb_ts`, `deb_err`, `deb_rc`, `deb_fw`, `deb_mem`, `deb_uxfer`.
- `DRIVER_NAME`.
- `enum cinergyt2_ep1_cmd`: command IDs for PID setup, stream control, tuner programming/status, scan, RC polling, sleep, and firmware version.
- Packed protocol structs:
  - `struct dvbt_get_status_msg`: status reply layout including `freq`, `bandwidth`, `tps`, `gain`, `snr`, `viterbi_error_rate`, `uncorrected_block_count`, and lock bits.
  - `struct dvbt_set_parameters_msg`: tune request layout.
- Exported frontend attach prototype.

Dependencies:
- Includes `linux/usb/input.h` and `dvb-usb.h`.

Integration role:
- Defines the on-wire command/message ABI used by both `cinergyT2-core.c` and `cinergyT2-fe.c`.

Risks:
- Uses `__attribute__((packed))`, so any protocol mismatch or host endianness handling bug would corrupt command/status parsing.
- Only some fields are explicitly typed as little-endian (`__le16`, `__le32`); others like `freq` and `rs_error_rate` are plain integers, so callers must know which fields need conversion.

Study notes:
- This header is the best entry point for reverse-engineering the Cinergy device protocol because it names commands and message layouts cleanly.
