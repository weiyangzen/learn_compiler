# Research: sources/bpf-next/include/uapi/linux/if_x25.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_x25.h`
- Purpose: X.25 device interface message-type constants.
- Important symbols: `X25_IFACE_DATA`, `X25_IFACE_CONNECT`, `X25_IFACE_DISCONNECT`, `X25_IFACE_PARAMS`.
- Dependencies/integration: includes `linux/types.h`, though no structs use it here.
- Risks: very small ABI surface; semantics rely on external X.25 documentation/implementation.
- Study notes: protocol-specific framing marker values, not socket options.
