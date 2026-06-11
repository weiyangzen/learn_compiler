# Research: sources/bpf-next/drivers/bluetooth/btrtl.h

Source group: `group-001074-5708da9d71c6`
Grouped report: `Docs/researches/groups/group-001074-5708da9d71c6_research.md`

## `sources/bpf-next/drivers/bluetooth/btrtl.h`
- Purpose: Shared Realtek Bluetooth declarations for transport drivers and `btrtl.c`.
- Important symbols/config:
  - Transport/firmware constants: `RTL_FRAG_LEN`, logging macros, vendor event/patch/config header structs, `rtl_vendor_cmd`, `rtl_iovec`, and Realtek dump/flag state.
  - `struct btrealtek_data`: per-HCI private transport-side storage containing flag bitmap plus `rtl_dump_info` for coredumps.
  - Flag helpers: `btrealtek_set_flag()`, `btrealtek_get_flag()`, `btrealtek_test_flag()`.
  - Public API under `CONFIG_BT_RTL`: init/free/download/quirk/shutdown/UART-setting helpers plus `btrtl_set_driver_name()`.
  - Stubbed inline fallbacks when `CONFIG_BT_RTL` is off return `-EOPNOTSUPP`/`-ENOENT`.
- Dependencies/integration:
  - Expects inclusion inside Bluetooth drivers with access to `struct hci_dev`, `list_head`, bitmap ops, and HCI private data.
  - `btusb.c` uses the exported API and allocates `sizeof(struct btrealtek_data)` as HCI private storage for Realtek devices.
- Risks:
  - Binary layout matters: many structs are `__packed` and correspond to on-wire/on-firmware formats.
  - API behavior changes at compile time with `CONFIG_BT_RTL`; callers must tolerate stubbed no-op/error implementations.
- Study notes:
  - This header defines the ABI contract between transport drivers and the shared Realtek firmware loader.
  - The private flag `REALTEK_ALT6_CONTINUOUS_TX_CHIP` feeds directly into USB SCO altsetting behavior in `btusb.c`.
