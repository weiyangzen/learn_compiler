# Research: sources/bpf-next/drivers/net/can/c_can/c_can_main.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/c_can/c_can_main.c`
- Purpose: shared runtime implementation for Bosch C_CAN/D_CAN controllers: message-object management, TX/RX, NAPI polling, state/error handling, bittiming, open/close, and exported core helpers.
- Important symbols: register/control bit definitions, interface macros (`C_CAN_IFACE`), message-object helpers (`c_can_obj_update()`, `c_can_setup_tx_object()`, `c_can_setup_receive_object()`), TX path (`c_can_start_xmit()`), RX/NAPI path (`c_can_do_rx_poll()` / `c_can_poll()`), error handlers, and exported device helpers (`alloc_c_can_dev()`, `register_c_can_dev()`, PM helpers).
- Dependencies: CAN core, NAPI, bus-specific register access callbacks from `c_can_priv`, optional runtime PM and pinctrl, and RAMINIT hooks supplied by platform/PCI glue.
- Integration role: this is the family core. Platform and PCI files only provide resource setup and register access; all protocol-facing behavior lives here.
- Risks: behavior differs materially between C_CAN and D_CAN in several paths: register layout, TX queue semantics, software reset, NEWDAT clearing, cached transmit behavior, and power-management support. The code also relies on two interface registers (`IF_NAPI`, `IF_TX`) to avoid contention between RX polling and TX.
- Study notes: the message-object model is the key concept. RX uses the first half of objects as a pseudo-FIFO, TX uses the second half. Read the long comments around configuration, TX busy handling, and pending-bit adjustment carefully.
