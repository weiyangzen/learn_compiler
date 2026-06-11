# Research: sources/bpf-next/include/linux/ppp_channel.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/ppp_channel.h`
Defines the interface between generic PPP core and a transport channel. Key types are `ppp_channel_ops` and `ppp_channel`, plus kernel-side registration, input/output, and path-filling helpers. Dependencies include skbuff, poll, and network namespaces; integration is with serial, tunnel, or other media-specific PPP transports. Study notes: channel implementations must manage lifetime so no callbacks race with `ppp_unregister_channel()`, and the `direct_xmit`/`hdrlen`/`mtu` fields are part of the transport contract, not just metadata.
