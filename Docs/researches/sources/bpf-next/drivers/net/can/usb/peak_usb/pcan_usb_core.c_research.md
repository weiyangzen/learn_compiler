# Research: sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_core.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_core.c`
- **Purpose:** Common PEAK USB CAN framework: USB driver registration, candev lifecycle, URB management, shared timestamp reconstruction, shared ethtool/sysfs support, and adapter dispatch.
- **Important symbols/config:** `peak_usb_table`, sysfs attribute `peak_usb/can_channel_id`, timestamp helpers (`peak_usb_init_time_ref`, `peak_usb_set_ts_now`, `peak_usb_get_ts_time`), `peak_usb_ndo_start_xmit()`, `peak_usb_start()`, `peak_usb_create_dev()`, and module init/exit.
- **Key logic:** `peak_usb_create_dev()` allocates and wires a `candev` from a `peak_usb_adapter`; open/close paths allocate/submit/kill RX/TX URBs; TX path uses echo SKBs and anchored URBs; restart support can fall back to adapter-specific async restart commands.
- **Dependencies/integration:** Depends on `pcan_usb_core.h`’s adapter vtable and private structs; binds multiple product families (`pcan_usb`, `pcan_usb_pro`, `pcan_usb_fd`, `pcan_usb_pro_fd`, `pcan_usb_chip`, `pcan_usb_x6`) into one USB driver.
- **Risks:** Shared core assumes adapter callbacks are coherent; sibling-device chaining on one USB interface (`prev_siblings`/`next_siblings`) makes teardown/order correctness important; timestamp math handles wrap and long uptime explicitly, but it is nontrivial and easy to regress.
- **Study notes:** EEPROM ethtool ops are repurposed as “CAN channel ID” read/write, with endian normalization so userspace sees stable byte order across host architectures.
