## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial ABI XML snapshot used by libabigail test data. It records 64-bit C ABI metadata for Linux kernel USB/network/UIO-related translation units: struct/enum layouts, pointer and function types, exported function declarations, and exported variables. The chunk starts mid-`usb_device` layout and ends mid-`drivers/usb/core/phy.c`, so some referenced `type-id-*` definitions are outside the visible slice.

Important visible ABI groups include:

- `drivers/net/usb/usbnet.c`: exports many `usbnet_*` entry points such as `usbnet_probe`, endpoint discovery, status handling, RX/TX queue control, ethtool callbacks, suspend/resume, power management, and control-message helpers. It includes ABI for `driver_info`, `urb`, `usb_anchor`, USB descriptors, `usb_bus`, `usb_device_state`, and `usb_device_speed`.
- `drivers/net/net_failover.c`: exposes `net_failover_create` and `net_failover_destroy`, with ABI for `failover` and `failover_ops`.
- `drivers/uio/uio.c`: exposes UIO registration/notification functions and layouts for `uio_info`, `uio_device`, `uio_mem`, `uio_port`, plus internal `uio_map`/`uio_portio`.
- `drivers/usb/common/common.c` and `debug.c`: exports USB string/descriptor decoding helpers, OTG/device-role helpers, and `usb_debug_root`.
- `drivers/usb/core/*`: covers central USB core ABI: device/interface lookup, HCD creation/lifetime, URB allocation/submission/anchoring, hub power/LPM/reset helpers, message/configuration helpers, driver registration, class device registration, notifier registration, and generic configuration choice.

The file’s key configuration is the repeated `<abi-instr version='1.0' address-size='64' ... language='LANG_C89'>`; sizes and offsets are therefore 64-bit ABI facts, not portable source-level facts. Struct fields include exact `size-in-bits` and `layout-offset-in-bits`, including packed bitfields such as USB flags. Exported functions carry `elf-symbol-id`, binding, source filepath, line, parameter type IDs, and return type IDs.

Dependencies are represented as source file paths inside the ABI model: Linux kernel headers such as `include/linux/usb.h`, `include/uapi/linux/usb/ch9.h`, `include/linux/usb/hcd.h`, `include/linux/uio_driver.h`, `include/net/failover.h`, `include/linux/usb/phy.h`, and CDC headers. Many dependencies are indirect through opaque or externally defined `type-id-*` references.

Integration role: this is ABI/binary-tooling test input. Libabigail can compare it against another ABI XML or apply suppression rules over named symbols, declarations, layouts, and type changes. The high-value ABI anchors are exported symbol declarations, enum values, struct sizes, member offsets, callback signatures, and global variables.

Risks and study notes:

- Do not treat `type-id-*` numbers as stable semantic names; they are cross-references inside this generated XML.
- The chunk is incomplete at both boundaries, so unresolved type IDs and partially shown declarations are expected.
- Bitfield offsets can appear out of ordinary source order because they describe packed ABI layout.
- Any manual edits to sizes, offsets, enum values, function signatures, or `elf-symbol-id`s would directly change the ABI facts under test.
- For studying changes, compare by `abi-instr path`, then by exported symbol or concrete struct/enum name rather than by raw type ID.
