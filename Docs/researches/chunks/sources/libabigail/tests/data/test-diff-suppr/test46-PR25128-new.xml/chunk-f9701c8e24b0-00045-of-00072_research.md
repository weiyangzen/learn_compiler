## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABIXML test corpus for libabigail diff/suppression testing. This chunk records ABI metadata for Linux kernel networking, UIO, and USB translation units: struct layouts, enum values, typedefs, pointer/function types, exported function declarations, and global variables.

**Important symbols/configuration:** Visible `abi-instr` units include `ppp_generic.c`, `pppox.c`, `slhc.c`, `usbnet.c`, `net_failover.c`, `uio.c`, `drivers/usb/common/common.c`, `debug.c`, `core/usb.c`, `core/hub.c`, and start of `core/hcd.c`. Key exported APIs include PPP channel/compressor registration, SLHC compression functions, `usbnet_*` helpers, `net_failover_create/destroy`, UIO registration/notification, USB state/string helpers, endpoint/interface lookup, USB device refcount helpers, hub reset/LPM helpers, and HCD structs.

**Dependencies:** The ABI records depend heavily on Linux kernel header layouts from paths such as `include/linux/usb.h`, `include/linux/usb/usbnet.h`, `include/linux/usb/hcd.h`, `include/linux/uio_driver.h`, `include/net/slhc_vj.h`, and UAPI headers like `include/uapi/linux/usb/ch9.h`, `ip.h`, `tcp.h`, and `ppp_defs.h`. Many `type-id-*` references point outside the visible chunk.

**Integration role:** As a `*-new.xml` file under `tests/data/test-diff-suppr`, this likely serves as one side of an ABI comparison fixture. The visible data gives libabigail exact ABI surfaces to compare: symbol names, ELF symbol IDs, source locations, parameter/return types, enum values, struct sizes, member offsets, pointer widths, and callback signatures.

**Risks:** This is generated ABI data, so manual edits are brittle. Incorrect `type-id` rewrites, member offsets, bitfield positions, or struct sizes could invalidate tests. Several arrays use `infinite` length and several structs are declaration-only, so consumers must preserve those semantics. Since the chunk is partial, some types and earlier/later declarations cannot be resolved here.

**Study notes:** Read this as ABI schema, not source implementation. Focus on exported function declarations and public struct layouts when understanding what a diff test can observe. Callback-heavy structs such as `driver_info`, `usb_driver`, `hc_driver`, `uio_info`, and PPP compressor/channel structures are especially ABI-sensitive because small signature or offset changes affect downstream modules.
