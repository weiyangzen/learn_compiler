# Research: sources/bpf-next/tools/usb/usbip/src/usbip_network.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip_network.c`
**Purpose:** common network/protocol transport helpers for usbip client and daemon. **Important symbols:** globals `usbip_port`/`usbip_port_string`, endian packers, `usbip_net_send/recv`, op-common pack/unpack, TCP socket option helpers, `usbip_net_tcp_connect()`. **Dependencies/integration:** defines the userspace side of the usbip wire framing used by `usbip` and `usbipd`. **Risks/study notes:** `usbip_net_xmit()` does not retry on `EINTR`; `usbip_setup_port_number()` validates but leaves previous values in place on parse errors; `usbip_net_tcp_connect()` incorrectly tests `getaddrinfo()` with `ret < 0`, which can miss normal positive error returns.
