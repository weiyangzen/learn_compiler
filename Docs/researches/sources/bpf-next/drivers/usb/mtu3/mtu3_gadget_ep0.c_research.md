# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_gadget_ep0.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_gadget_ep0.c`
- Purpose: endpoint 0 state machine for control transfers, standard request handling, setup/data/status phases, stalls, and USB test mode handling.
- Important symbols: `enum mtu3_g_ep0_state` usage via `decode_ep0_state`, `ep0_handle_setup`, `ep0_tx_state`, `ep0_rx_state`, `ep0_get_status`, `ep0_handle_feature`, and `mtu3_ep0_isr`; `mtu3_test_packet` supports HS test mode.
- Dependencies/integration: delegates non-core requests to gadget driver `setup`, uses PIO FIFO access helpers, depends on gadget core request objects and controller register semantics for EP0CSR bits.
- Risks/study notes: ep0 logic is timing- and state-sensitive; delayed status is tracked explicitly via `mtu->delayed_status`; several paths special-case zero-length control transfers, wedged/stalled states, and test-mode entry; ISR both parses SETUP and completes queued control requests.
