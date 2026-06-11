# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-udc.h

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-udc.h`
Purpose: private declarations for the ISP1761/1763 gadget controller.

Important symbols/configuration:
- `enum isp1760_ctrl_state` models EP0 setup/data/status phases.
- `struct isp1760_ep` tracks one logical endpoint: gadget `usb_ep`, queue, USB address, maxpacket, descriptor, and halt/wedge/rx state.
- `struct isp1760_udc` holds regmaps, gadget driver/device objects, spinlock, VBUS timer, 15 endpoint objects, EP0 state, connection flag, chip variant flag, and device status bits.

Dependencies/integration:
- Shared between `isp1760-core.c` and `isp1760-udc.c`.
- Provides no-op registration stubs when gadget support is disabled.

Risks:
- `ep[15]` and the endpoint-address encoding are tightly coupled to the hardware model used in `isp1760_udc_init_eps()`.
- Lock comment is important: the spinlock protects endpoint state and the banked EPINDEX register selection.

Study notes:
- This header is the minimal state model needed to read the UDC implementation coherently.
