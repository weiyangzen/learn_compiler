# Research: sources/bpf-next/include/uapi/xen/evtchn.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/xen/evtchn.h`
Purpose: ioctl ABI for `/dev/xen/evtchn`, covering bind/unbind/notify/restrict operations. Integration is event-channel device handling; risk is strong dependency on external Xen types like `domid_t` and on exact ioctl numbers/struct sizes.
