# Research: sources/bpf-next/drivers/platform/x86/lenovo/think-lmi.h

Source group: `group-003089-928f8f2a9a6e`
Grouped report: `Docs/researches/groups/group-003089-928f8f2a9a6e_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/think-lmi.h`

Purpose: Private header defining the driver’s limits, enums, wire-format-adjacent structs, and the main in-memory state container shared by the implementation.

Important symbols/configuration:
- Fixed limits:
  - `TLMI_SETTINGS_COUNT 256` caps BIOS item enumeration.
  - `TLMI_SETTINGS_MAXLEN 512`, `TLMI_PWD_BUFSIZE 129`, `TLMI_LANG_MAXLEN 4`, `TLMI_INDEX_MAX 32`.
- Enums:
  - `encoding_option` for ASCII vs scancode password encoding.
  - `level_option` for user vs master HDD/NVMe password roles.
  - `save_mode` models immediate save, bulk staging, and explicit save trigger.
- Certificate GUID indirection: `struct tlmi_cert_guids` abstracts platform-specific certificate method GUIDs.
- Password config layout:
  - `tlmi_pwdcfg_core` stores mode/state/min/max/encoding/keyboard support.
  - `tlmi_pwdcfg_ext` stores per-device HDD/NVMe password bitmaps.
  - `tlmi_pwdcfg` combines both.
- Exposed runtime objects:
  - `tlmi_pwd_setting` backs each authentication sysfs node and stores credentials, encoding, certificate state, signatures, device index, and level.
  - `tlmi_attr_setting` backs each BIOS setting sysfs node and stores WMI index, canonical name, sysfs-safe display name, and possible values.
  - `think_lmi` is the driver-global capability/state object, including feature booleans, save/reboot flags, sysfs containers, enumerated settings, password objects, and selected cert GUID table.

Dependencies:
- Pulls in Linux `types.h` and `wmi.h`; relies on kernel object model types such as `kobject`, `device`, `kset`, and `wmi_device`.

Integration role:
- This header defines the contract between firmware discovery in `think-lmi.c` and sysfs exposure. It also encodes assumptions about firmware buffer layout (`tlmi_pwdcfg_*`) and platform capability switching (`cert_guid`, `thinkcenter_mode`, feature booleans).

Risks:
- Fixed-size buffers and counts are central to safety; mismatches with firmware-reported lengths require careful clamping in the `.c` file.
- `think_lmi` being global and stateful increases coupling between discovery, sysfs lifecycle, and runtime mutation.
- `TLMI_LANG_MAXLEN` is small, so keyboard language handling assumes very short codes.

Study notes:
- The most important structs to keep in mind while reading the implementation are `tlmi_pwd_setting`, `tlmi_attr_setting`, and `think_lmi`.
- `tlmi_pwdcfg_core`/`ext` are effectively the firmware-facing data layout definitions; the `.c` file’s buffer-size compatibility logic depends on them.
