# Research: sources/bpf-next/drivers/firmware/ti_sci.c

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/ti_sci.c`
- Purpose: TI System Control Interface transport/ops driver. It binds a mailbox-backed firmware endpoint into a `struct ti_sci_handle`, exposes device/clock/PM/resource/IRQ/RM/processor operations, and publishes handle lookup helpers for other drivers.
- Important symbols: `ti_sci_xfer`/`ti_sci_xfers_info` implement a preallocated request pool with semaphore + bitmap + spinlock; `ti_sci_info` is the live instance; `ti_sci_get_one_xfer()`, `ti_sci_do_xfer()`, `ti_sci_put_one_xfer()` are the core request lifecycle; `ti_sci_setup_ops()` populates all function tables in `handle.ops`.
- Dependencies/integration: depends on mailbox (`mbox_send_message`, RX callback), DT matching (`ti,k2g-sci`, `ti,am654-sci`), PM/suspend hooks, restart/sys-off handlers, and protocol layouts from `ti_sci.h` plus external public interfaces from `linux/soc/ti/ti_sci_protocol.h`. `ti_sci_probe()` initializes channels, queries firmware revision/capabilities, registers PM/reboot hooks, adds the instance to the global `ti_sci_list`, and populates child platform devices.
- Risks/study notes: protocol correctness relies on firmware echoing a sane 8-bit `hdr->seq`; RX fast-path trusts that sequence enough to index the preallocated array after only a bitmap check. Many command helpers reuse one shared buffer for TX/RX, so request/response struct casts are ABI-sensitive. Suspend behavior is capability-gated (`fw_caps`) and has special no-response handling for Partial-IO plus atomic polling in noirq contexts. Resource helpers at the end are local allocators over firmware-assigned ranges, not dynamic firmware allocation.
