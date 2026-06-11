# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-udc.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-udc.c`
Purpose: USB gadget/device-controller driver for ISP1761/1763, implementing endpoint management, control-transfer state machine, request queuing, and interrupt handling.

Important symbols/configuration:
- `struct isp1760_request` wraps `usb_request` with queue linkage and last packet size.
- Endpoint bank selection is central: `isp1760_udc_select_ep()` programs the banked EPINDEX/EPDIR view.
- Control-transfer state machine:
  - `ISP1760_CTRL_SETUP`
  - `ISP1760_CTRL_DATA_IN`
  - `ISP1760_CTRL_DATA_OUT`
  - `ISP1760_CTRL_STATUS`
- Core data paths:
  - OUT receive: `isp1760_udc_receive()`
  - IN transmit: `isp1760_udc_transmit()`
  - completion via `isp1760_ep_rx_ready()` / `isp1760_ep_tx_complete()`
- Standard request handling is partially local in `isp1760_ep0_setup_standard()` (`GET_STATUS`, endpoint halt, `SET_ADDRESS`, `SET_CONFIGURATION`), with the rest delegated to the gadget driver.
- `isp1760_udc_irq()` handles VBUS, bus reset, endpoint RX/TX, setup, resume, suspend, and HS detect.

Dependencies/integration:
- Uses core reg helpers, gadget framework (`usb_add_gadget_udc`, `usb_gadget_ops`, `usb_ep_ops`), timers, and shared IRQ registration.
- Registered from `isp1760_register()` through `isp1760_udc_register()`.

Risks:
- FIFO access is sensitive: code is careful to avoid reading/writing too many trailing bytes.
- Several TODOs remain around DMA, synchronization with IRQ handlers, remote wakeup/test mode, and endpoint reset details.
- Control endpoint behavior depends on correct `ep0_state` transitions; errors here will break enumeration.

Study notes:
- Follow the lifecycle: `isp1760_udc_register()` -> gadget driver `udc_start()` -> `isp1760_udc_init_hw()` -> IRQ-driven endpoint engine.
- The local control-request handling is intentionally minimal; gadget drivers still own most setup requests.
