# Research: sources/bpf-next/drivers/usb/usbip/vudc_sysfs.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/usb/usbip/vudc_sysfs.c`
Sysfs/control-plane glue for a `vudc`: exports binary `dev_desc`, writable `usbip_sockfd`, and readable `usbip_status`, plus `get_gadget_descs()` to fetch and cache a device descriptor through the gadget driver's `setup()` callback. The `usbip_sockfd_store()` path is the main integration point: it binds a TCP socket, creates `v_rx_loop`/`v_tx_loop` kthreads, updates `usbip_device` state, and starts the transfer timer. Study the lock choreography carefully: it mixes `sysfs_lock`, `udc->lock`, `ud.lock`, socket lifetime rules, and an assumption that ep0’s request queue is in a known state when descriptor caching happens.
