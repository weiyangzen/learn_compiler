# Research: sources/bpf-next/drivers/usb/gadget/function/f_eem.c

Source group: `group-003414-944ec911fc6f`
Grouped report: `Docs/researches/groups/group-003414-944ec911fc6f_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_eem.c`
- Purpose: CDC EEM Ethernet emulation function driver, also built on `gether`, but with EEM-specific framing/unframing instead of ECM control notifications and altsettings.
- Important symbols: `struct f_eem` stores `gether` plus one interface ID. Descriptor sets are simpler: one interface and two bulk endpoints for FS/HS/SS. `eem_wrap()` prepends EEM headers, sentinel CRC, and optional zero-length EEM packet markers before transmit. `eem_unwrap()` parses possibly multiple EEM packets from one USB transfer, handles command packets like echo, validates CRC/sentinel, and emits individual Ethernet skbs. `eem_set_alt()` activates the data path on alt 0 only.
- Dependencies/configuration: depends on `u_ether.h`, `u_ether_configfs.h`, `u_eem.h`, `crc32`, and `gether_*`. Configfs/network option plumbing again comes from `USB_ETHERNET_CONFIGFS_ITEM*` macros and `f_eem_opts`.
- Integration role: integrates as a single-interface composite function with two bulk endpoints. It delegates network transport to `gether` but overrides framing via `port.wrap`, `port.unwrap`, and `port.header_len`.
- Risks: `eem_unwrap()` is the densest parser in this subset. It mixes command handling, dynamic request allocation for echo responses, CRC checks, and multi-packet skb splitting; malformed input can trigger many early exits. The implementation intentionally ignores several command types. Activation assumes altsetting 0 only, unlike ECM.
- Study notes: compare `eem_wrap()`/`eem_unwrap()` to ECM’s simpler raw Ethernet-over-bulk model; EEM pushes more protocol logic into this function instead of using sideband control/notify endpoints.
