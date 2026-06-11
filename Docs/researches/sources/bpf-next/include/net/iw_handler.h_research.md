# Research: sources/bpf-next/include/net/iw_handler.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/iw_handler.h`
Wireless Extensions kernel-only driver API: generic handler typedef, handler tables (`iw_handler_def`), ioctl metadata (`iw_ioctl_description`), spy support, event streaming helpers, and compatibility adjustments for 32/64-bit layouts. It depends on legacy `linux/wireless.h` and netdevice types, integrating classic WEXT driver callbacks with the wireless core wrapper in `net/core/wireless.c`. Risks are mostly legacy-interface related: compat-mode event sizing, private ioctl exposure, and the old WEXT request model; study the handler-array indexing contract and the event-stream helper lengths before touching drivers that still use WEXT.
