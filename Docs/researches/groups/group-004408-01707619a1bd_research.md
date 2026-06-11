## `sources/bpf-next/sound/usb/mixer_scarlett2.c`

- Purpose: ALSA USB mixer/control driver for Focusrite Scarlett Gen 2/3/4, Clarett USB/Clarett+, and Vocaster devices. It implements a reverse-engineered vendor protocol on top of `snd_usb_audio` to expose routing, mixer, gain, phantom, direct monitor, DSP, firmware-update, and device-map features as ALSA controls and `hwdep`.
- Core data model:
  - `struct scarlett2_config` and `struct scarlett2_config_set` describe per-family config register layout: offset, bit width, activation command, parameter-buffer use, and “muteable” Gen 4 encoding.
  - `struct scarlett2_device_info` is the main model descriptor: feature flags, per-port counts, mux layout, meter mapping, S/PDIF mode enums, remaps, and control counts.
  - `struct scarlett2_data` is the runtime state/cache: USB sequencing, update flags, control pointers, mux/mix arrays, flash state, and synchronization primitives.
- Important symbols/configuration:
  - `scarlett2_devices[]` binds USB IDs to `scarlett2_device_info` plus series name; this is the entry point for model support.
  - `scarlett2_config_set_*` tables encode device-family register maps; Gen 4/Vocaster often use `param_buf_addr` and activation commands instead of direct writes.
  - `scarlett2_ports[]`, `mux_assignment`, `meter_map`, `scarlett2_get_port_start_num()`, `scarlett2_mux_*()` define logical-to-hardware routing and meter exposure.
  - USB protocol constants such as `SCARLETT2_USB_GET_DATA`, `SCARLETT2_USB_SET_MUX`, `SCARLETT2_USB_INFO_FLASH`, `SCARLETT2_USB_GET_DEVMAP` are the ABI for device communication.
  - `SCARLETT2_MSD_ENABLE`, `SCARLETT2_DISABLE`, `SCARLETT2_USE_FCP_DRIVER` are `device_setup` policy flags affecting driver activation and fallback to `snd_fcp_init()`.
- USB/protocol layer:
  - `scarlett2_usb()` is the transport core. It builds a proprietary packet header, serializes requests with `usb_mutex`, waits for interrupt-URB ACK via `cmd_done`, then fetches and validates the response.
  - `scarlett2_usb_get_config()` / `scarlett2_usb_set_config()` abstract direct register reads/writes, bitfield packing, activation commands, parameter-buffer writes, and delayed NVRAM save via `scarlett2_config_save_work()`.
  - Initialization requires a vendor-specific interface (`scarlett2_find_fc_interface()`), an interrupt URB (`scarlett2_init_notify()`), and a two-step “cargo cult” handshake in `scarlett2_usb_init()`.
- ALSA integration role:
  - The file dynamically creates bespoke ALSA controls with `scarlett2_add_new_ctl()` rather than relying on generic USB mixer parsing.
  - Control families include line-out volume/mute/SW-HW mode, input level/pad/air/gain/safe/autogain, direct monitor, matrix mixer, mux enums, meter readouts, speaker switching, talkback, Bluetooth volume, S/PDIF mode, MSD/standalone, and firmware version reporting.
  - Notification handlers mark cached state dirty and emit `snd_ctl_notify()` so userspace sees device-originated changes without constant polling.
- Firmware/devmap support:
  - `hwdep` ops implement reboot, flash segment selection, erase progress, raw segment read/write, and upgrade sequencing. Flash support is stateful via `flash_write_state`.
  - `scarlett2_devmap_init()` exposes Gen 4/Vocaster device capability JSON as `/proc/asound/cardX/device-map.json.zz.b64` using block-based `SCARLETT2_USB_GET_DEVMAP`.
- Dependencies:
  - Kernel/ALSA: `sound/control.h`, `sound/tlv.h`, `sound/hwdep.h`, `snd_usb_ctl_msg`, `snd_usb_mixer_add_control`, `snd_hwdep_new`.
  - Internal USB-audio glue: `usbaudio.h`, `mixer.h`, `helper.h`, `fcp.h`.
  - Userspace ABI/header dependency: `uapi/sound/scarlett2.h` for hwdep ioctl/segment identifiers.
- Risks:
  - Heavy use of device-specific magic offsets/activate codes means small firmware/protocol drift can silently break individual controls.
  - The file is highly stateful and monolithic; update flags, notification timing, delayed saves, and `hwdep_in_use` gating create subtle interaction risks.
  - Several behaviors depend on cached state staying coherent with asynchronous notifications; stale cache or missed URB events can surface incorrect control values/access modes.
  - Flash upgrade paths are safety-critical; although segment checks exist, misuse of state transitions or bad userspace sequencing can still brick upgrade partitions.
  - Some write paths optimistically update cached state before USB success is known, so failure recovery is mostly implicit through later refresh.
- Study notes:
  - Read this in layers: device tables/config sets -> USB transport -> config get/set helpers -> control families -> notification flow -> init/hwdep/devmap.
  - The most reusable abstractions are `scarlett2_config_set`, `scarlett2_device_info`, and the dirty-flag/update pattern for ALSA controls.
  - Gen 4/Vocaster differences are concentrated in parameter-buffer writes, autogain/safe/DSP controls, power status, and devmap support.

## `sources/bpf-next/sound/usb/mixer_scarlett2.h`

- Purpose: minimal public header for the Scarlett2 mixer driver inside the USB audio subsystem.
- Important symbol: `int snd_scarlett2_init(struct usb_mixer_interface *mixer);` is the single exported initializer used by surrounding USB-audio code to probe and attach this driver.
- Dependencies/integration: relies on `struct usb_mixer_interface` being defined by the ALSA USB mixer subsystem; this header is intentionally narrow and keeps implementation details private to `mixer_scarlett2.c`.
- Risks: no versioning or feature declarations here; all ABI surface is effectively hidden in the `.c` file and related UAPI header, so integration depends on the caller matching internal expectations.
- Study note: this header confirms the driver is meant to plug into an existing mixer-probe path, not act as a standalone module interface.
