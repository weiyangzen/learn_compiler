# Research: sources/bpf-next/drivers/usb/gadget/u_os_desc.h

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/u_os_desc.h`
- Purpose: inline helpers for constructing Microsoft OS extended property descriptors in raw byte buffers.
- Important symbols/config: offset constants such as `USB_EXT_PROP_DW_SIZE`, type enums like `USB_EXT_PROP_UNICODE`/`_BINARY`, pointer helpers, and write helpers `usb_ext_prop_put_size/type/name/binary/unicode`.
- Dependencies/integration: uses unaligned little-endian stores and UTF-8 to UTF-16 conversion via `utf8s_to_utf16s()`; intended as shared utility for descriptor-building code elsewhere.
- Risks: callers must size buffers and pass correct `pnl`/`data_len`; helpers do not bounds-check and operate on raw offsets; Unicode helpers append terminating UTF-16 NULs based on caller-supplied lengths.
- Study notes: this is layout glue, not policy; map the constant offsets to the Microsoft OS descriptor binary format before using it.
