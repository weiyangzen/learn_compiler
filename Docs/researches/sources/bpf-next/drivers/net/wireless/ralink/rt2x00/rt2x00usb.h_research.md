# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00usb.h

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00usb.h`
- Purpose: public USB transport header defining vendor request constants, inline register/eeprom helpers, USB queue-entry private structs, and exported transport APIs.
- Important symbols: request/timeout constants (`REGISTER_TIMEOUT`, `CSR_CACHE_SIZE`, `USB_*` enums), synchronous wrappers such as `rt2x00usb_register_read/write()` and `rt2x00usb_vendor_request_sw()`, async read prototype, `struct queue_entry_priv_usb`, and `struct queue_entry_priv_usb_bcn` for beacon guardian support.
- Dependencies: `linux/usb.h` and rt2x00 core types.
- Integration role: this header is the API surface used by USB chip drivers and the generic queue/core code to perform register I/O and manage per-entry URBs.
- Risks: the comments explicitly require buffers passed to raw `rt2x00usb_vendor_request()` to be `kmalloc`-allocated; the buffered helpers exist to avoid that trap. Locking requirements matter: `rt2x00usb_vendor_req_buff_lock()` must only be called while `csr_mutex` is held.
- Study notes: the inline helpers encode the transport model: USB “register access” is really vendor control messaging, not MMIO, so latency, retry, and buffer ownership rules differ sharply from `rt2x00mmio.h`.
