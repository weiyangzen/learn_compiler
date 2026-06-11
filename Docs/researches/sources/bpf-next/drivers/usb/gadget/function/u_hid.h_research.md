# Research: sources/bpf-next/drivers/usb/gadget/function/u_hid.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_hid.h`
- Purpose: option/state definition for HID gadget functions plus legacy setup hooks.
- Key symbols: `struct f_hid_opts` includes HID subclass/protocol, optional OUT endpoint disable, report descriptor pointer/length, polling interval, refcount, and lock. `ghid_setup()` / `ghid_cleanup()` are exported lifecycle hooks.
- Dependencies: USB composite framework.
- Integration role: callers configure HID report descriptor bytes and endpoint interval through this struct before function instantiation/binding.
- Risks: raw `report_desc` ownership is tracked with `report_desc_alloc`; mismatched allocation policy would leak or double free elsewhere. `interval_user_set` suggests descriptor defaults vs user override must be handled carefully by users.
- Study notes: this header distinguishes configuration-only fields from runtime resource ownership with explicit booleans.
