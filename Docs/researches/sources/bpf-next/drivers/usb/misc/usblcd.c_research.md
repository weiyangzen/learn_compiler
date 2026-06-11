# Research: sources/bpf-next/drivers/usb/misc/usblcd.c

Source group: `group-003444-eb5d045544b5`
Grouped report: `Docs/researches/groups/group-003444-eb5d045544b5_research.md`

## `sources/bpf-next/drivers/usb/misc/usblcd.c`
- Purpose: character-device USB driver for USB LCD units, supporting blocking bulk reads, async bulk writes, and two simple ioctls for hardware/driver version strings.
- Important symbols: `struct usb_lcd` stores endpoint addresses, bulk-in buffer, `kref`, write throttling semaphore `limit_sem`, anchored submitted URBs, `io_rwsem`, and disconnect state. File ops are `lcd_read`, `lcd_write`, `lcd_ioctl`, `lcd_open`, `lcd_release`.
- Data path: reads use synchronous `usb_bulk_msg()` into a shared input buffer; writes allocate a per-write coherent buffer and URB, anchor it, submit asynchronously, and free resources in `lcd_write_bulk_callback()`. `USB_LCD_CONCURRENT_WRITES` limits outstanding writes to 5.
- Userspace ABI: minor-based device node from `usb_class_driver` (`lcd%d`). `IOCTL_GET_HARD_VERSION` formats `bcdDevice`; `IOCTL_GET_DRV_VERSION` returns a fixed driver string.
- Dependencies/integration: standard USB class-driver pattern with autosuspend references in open/release, anchored URB teardown in suspend/disconnect, and endpoint discovery through `usb_find_common_endpoints()`.
- Risks: `lcd_write()` returns `count` even for async completion errors after submission; the input buffer is shared per device, so reads are serialized only by the file-level caller and `io_rwsem`; vendor matching is broad (`vendor` only) but probe hard-rejects unsupported product IDs.
- Study notes: this is a classic older-style USB char driver. The semaphore + anchor + rwsem combination is the key lifetime/concurrency pattern to understand.
