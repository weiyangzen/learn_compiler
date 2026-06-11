# Research: sources/bpf-next/drivers/usb/gadget/usbstring.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/gadget/usbstring.c`
- Purpose: helper routines for gadget string descriptors and USB language-ID validation.
- Important symbols/config: `usb_gadget_get_string()` builds UTF16-LE string descriptors from a `usb_gadget_strings` table; `usb_validate_langid()` enforces nonzero primary/sub-language ranges.
- Dependencies/integration: used by gadget EP0 string-descriptor handling; relies on `utf8s_to_utf16s()`, `USB_DT_STRING`, `USB_MAX_STRING_LEN`, and exports both helpers with `EXPORT_SYMBOL_GPL`.
- Risks: callers must provide a sufficiently large, 16-bit aligned buffer; unknown string IDs return `-EINVAL` and should lead to stall logic in callers.
- Study notes: descriptor `id == 0` is the language descriptor fast path; all other IDs are linear-searched in `table->strings`.
