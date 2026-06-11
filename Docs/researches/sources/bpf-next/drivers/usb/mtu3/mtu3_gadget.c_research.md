# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_gadget.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_gadget.c`
- Purpose: USB gadget/UDC implementation for non-ep0 endpoints, request lifecycle, endpoint enable/disable, queue/dequeue, stalls, wakeup, pullup, and gadget-driver binding.
- Important symbols: `mtu3_req_complete`, `nuke`, `mtu3_ep_enable/disable`, `mtu3_gadget_queue`, `mtu3_gadget_ep_set_halt`, `mtu3_gadget_ops`, and state helpers like `stop_activity` and `mtu3_state_reset`.
- Dependencies/integration: integrates with gadget core (`usb_add_gadget_udc`, `usb_gadget_map_request`, `usb_gadget_giveback_request`), QMU transfer helpers, runtime PM, and controller start/stop routines.
- Risks/study notes: callbacks intentionally drop and reacquire `mtu->lock` around gadget giveback and driver callbacks; request lengths are capped by GPD hardware limits; queue/dequeue paths depend on QMU state and may return `-EAGAIN`/`-ESHUTDOWN`; disconnect/reset behavior is split between logical gadget state and hardware softconnect state.
