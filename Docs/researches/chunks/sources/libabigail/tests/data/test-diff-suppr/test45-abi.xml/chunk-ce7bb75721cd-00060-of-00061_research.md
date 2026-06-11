## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is generated libabigail ABI XML test data, not hand-written implementation. It records exported ELF symbols, C declarations, type layouts, member offsets, function signatures, and compilation-unit-like `abi-instr` entries for an AArch64 Linux kernel/module ABI corpus.

Important configuration and ABI metadata visible here:
- `abi-instr version='1.0'`, `address-size='64'`, mostly `language='LANG_C89'`.
- A new `abi-corpus path='sdhci-pltfm.ko' architecture='elf-arm-aarch64'` begins near the end.
- Symbol entries capture ELF binding/visibility/definition state, e.g. `sdhci_pltfm_*` functions and `sdhci_pltfm_pmops`.
- Type identity is by `type-id-*`; declarations depend heavily on references defined elsewhere in the same XML.

Major visible symbol groups:
- `net/mac80211/*`: exported wireless helpers for key iteration, queues, interface iteration, RSSI, TDLS, WoWLAN, P2P NoA parsing, channel contexts, and MLME notifications.
- `net/tipc/socket.c`: TIPC socket diagnostics plus detailed `tipc_sock`, `tipc_media`, `sockaddr_tipc`, and related UAPI/internal layouts.
- `net/rfkill/core.c`: RF kill public API, `rfkill_type` enum, `rfkill_ops`, allocation/register/state/polling helpers.
- `net/vmw_vsock/*`: VSOCK core, address helpers, tap delivery, virtio transport packet/buffer/notification APIs, and transport vtable layout.
- `lib/*`: common kernel utility ABI for argv/cmdline parsing, crypto primitives, cpumask/nodemask, IDR/IDA, radix tree, xarray, kobject/uevent, string/vsprintf, rbtree, timerqueue, siphash, etc.
- `drivers/mmc/host/sdhci-pltfm.c`: module ABI starts with exported SDHCI platform functions and large `sdhci_host` layout.

Dependencies are encoded structurally rather than through includes: many declarations point to Linux kernel headers such as `include/net/mac80211.h`, `include/uapi/linux/tipc.h`, `include/net/af_vsock.h`, `include/linux/xarray.h`, and `drivers/mmc/host/sdhci.h`. Consumers must resolve cross-file `type-id` references across the whole XML corpus.

Integration role: this file is likely used by libabigail ABI-diff suppression tests. The chunk provides realistic kernel ABI surface area, including global ELF functions/variables and layout-sensitive structs/unions/enums, so suppression logic can be tested against complex generated corpus data.

Risks and study notes:
- The chunk is a partial XML view; it is not independently well-formed and many `type-id` definitions are outside the excerpt.
- Small layout changes, enum additions, function parameter changes, or symbol visibility changes are test-significant.
- Treat this as fixture data: manual edits are risky unless updating expected ABI behavior intentionally.
- Watch anonymous structs/unions, callback function pointer types, variadic functions, and UAPI structs, since these are common ABI-diff edge cases.
