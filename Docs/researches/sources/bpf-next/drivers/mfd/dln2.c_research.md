# Research: sources/bpf-next/drivers/mfd/dln2.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/dln2.c`
- Purpose: USB MFD core for the Diolan DLN-2 adapter, providing a request/response transport plus event dispatch to GPIO/I2C/SPI/ADC child drivers.
- Important symbols/config: DLN2 packet header/response structs; per-module receive-slot machinery (`dln2_mod_rx_slots`) keyed by `handle` and `echo`; `dln2_transfer()` is the exported synchronous request API; `dln2_devs[]` defines four hotplug MFD children.
- Dependencies/integration: uses bulk USB URBs for RX, bulk messages for TX, ACPI match data per child, and callback registration via `dln2_register_event_cb()` for asynchronous events on handle `DLN2_HANDLE_EVENT`.
- Risks: `dln2_rx()` invokes event callbacks while holding `event_cb_lock`, so callbacks must not sleep and can elongate interrupt-like processing; transport completion depends on matching `handle` and `echo`, so malformed firmware traffic can strand waiters until timeout.
- Study notes: normal responses are held by not resubmitting the matching RX URB until the waiter consumes it; disconnect/suspend first flips `disconnect`, completes waiters, waits for in-flight transfers, then kills URBs.
