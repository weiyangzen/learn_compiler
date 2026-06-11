# Research: sources/bpf-next/drivers/usb/core/otg_productlist.h

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/otg_productlist.h`
- Purpose: static “targeted peripheral list” used by OTG / embedded-host logic to decide whether a device is supported.
- Important symbols: `productlist_table[]` and `is_targeted()`.
- Configuration: the list is compile-time gated by options like `CONFIG_USB_PRINTER`, `CONFIG_USB_NET_CDCETHER`, and `CONFIG_USB_TEST`.
- Dependencies/integration: uses USB ID matching fields directly instead of `usb_match_id()` because interface caches are not yet ready at the point this check runs.
- Risks: header comment is explicit that products should customize this list. The matcher is intentionally narrow and logs unsupported devices with `dev_err`; default policy may be wrong for a real product.
- Study notes: two special cases override the table: HNP test device is always rejected, OTG PET device is always accepted.
