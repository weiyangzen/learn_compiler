# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dib0700_core.c

Source group: `group-002250-3365a0e19e20`
Grouped report: `Docs/researches/groups/group-002250-3365a0e19e20_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dib0700_core.c`
- Purpose: Core implementation of the DiB0700 USB bridge driver: USB control read/write, firmware download/jump, old/new firmware I2C transports, GPIO/clock/I2C-speed programming, streaming control, remote-control setup, and generic probe/disconnect.
- Important symbols:
  - Version/control primitives: `dib0700_get_version`, `dib0700_ctrl_wr`, `dib0700_ctrl_rd`.
  - Bridge configuration: `dib0700_set_gpio`, `dib0700_set_usb_xfer_len`, `dib0700_set_clock`, `dib0700_set_i2c_speed`, `dib0700_ctrl_clock`.
  - I2C backends: `dib0700_i2c_xfer_new`, `dib0700_i2c_xfer_legacy`, `dib0700_i2c_xfer`, `dib0700_i2c_algo`.
  - Firmware path: `dib0700_jumpram`, `dib0700_download_firmware`.
  - Streaming and RC: `dib0700_streaming_ctrl`, `dib0700_change_protocol`, `dib0700_rc_setup`, `dib0700_rc_urb_completion`.
  - Device lifecycle: `dib0700_probe`, `dib0700_disconnect`, `dib0700_driver`.
- Configuration / behavior:
  - Module params:
    - `debug` bitmask controls bridge logging.
    - `nb_packet_buffer_size` controls bulk buffer sizing in TS packets; firmware download code propagates this into all registered device property tables.
  - Firmware version gates behavior:
    - `>= 0x10200` enables bulk-mode RC handling.
    - `>= 0x10201` enables `REQUEST_SET_USB_XFER_LEN` and changes bulk buffer sizing rules.
    - `fw_use_new_i2c_api` selects the newer I2C transport path.
- Dependencies visible here:
  - DVB-USB core, Linux USB control/bulk URB APIs, RC core, I2C framework.
  - External globals `dib0700_devices`, `dib0700_usb_id_table`, `dib0700_device_count`.
- Integration role:
  - Shared bridge implementation for many DiB0700-based devices; device-specific files contribute only properties and frontend/tuner configuration, while this file supplies the transport/runtime substrate.
  - `dib0700_probe` initializes per-device firmware knowledge and RC mode after generic `dvb_usb_device_init`.
- Risks / caveats:
  - `dib0700_download_firmware` mutates global `dib0700_devices[i].adapter[*].fe[0].stream.u.bulk.buffersize`; this is convenient but global/shared state, not per-device instance state.
  - Locking differs across paths: some I2C sequences take both `i2c_mutex` and `usb_mutex`, while others take only one; callers must respect these assumptions.
  - Legacy I2C read semantics depend on write+read pairing and firmware quirks.
  - RC URB completion trusts firmware packet layout and silently resubmits even after malformed payloads.
- Study notes:
  - Read `dib0700_i2c_xfer_new` vs `dib0700_i2c_xfer_legacy` side by side; firmware evolution is a major design axis here.
  - `dib0700_streaming_ctrl` is the clearest view of how channel/endpoint selection is encoded for this bridge.
  - `dib0700_probe` shows the minimal runtime init sequence after generic DVB-USB attachment.
