# Research: sources/bpf-next/net/ncsi/Makefile

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/Makefile`
- Purpose: object list for the NCSI subsystem.
- Important symbols/configuration: `obj-$(CONFIG_NET_NCSI) += ncsi-cmd.o ncsi-rsp.o ncsi-aen.o ncsi-manage.o ncsi-netlink.o`.
- Dependencies/config: entire directory is built only under `CONFIG_NET_NCSI`.
- Integration role: shows the subsystem split: command transmitter, response parser, async event handler, device/channel manager, and generic netlink interface.
- Risks: no explicit ordering issues are visible here, but the absence of separate packet/header sources means ABI structs live in headers and are shared broadly.
- Study notes: useful as a map of the NCSI implementation surface before reading individual files.
