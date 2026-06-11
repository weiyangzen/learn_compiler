# Research: sources/bpf-next/drivers/usb/musb/musb_gadget_ep0.c

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_gadget_ep0.c`
- Purpose: peripheral control-endpoint state machine for SETUP, DATA, and STATUS handling on ep0.
- Important symbols: `decode_ep0stage()` documents the ep0 stage enum; `service_tx_status_request()`, `service_in_request()`, and `service_zero_data_request()` handle standard requests locally; `musb_read_setup()` parses and primes state; `musb_g_ep0_irq()` is the central IRQ-driven control-transfer state machine; `musb_g_ep0_queue()` and `musb_g_ep0_halt()` implement ep0 ops.
- Dependencies: gadget core callbacks (`setup`, request giveback), `musb_g_giveback()`, endpoint register helpers from `musb_core.h`.
- Integration role: handles standard USB control protocol details locally, delegating unsupported/class/vendor requests to the bound gadget driver via `forward_to_driver()`.
- Risks: `ackpend` and `ep0_state` are tightly coupled; callbacks drop the lock and can alter queues/state; only one queued ep0 request is accepted; dequeue is unsupported; wrong handling of `SETUPEND`, `DATAEND`, or address/test-mode timing would violate USB control semantics.
- Study notes: the file explicitly models three transfer sequences: no-data, IN-data, and OUT-data; read `musb_g_ep0_irq()` alongside `musb_read_setup()` and `musb_g_ep0_queue()` to understand how those sequences converge.
