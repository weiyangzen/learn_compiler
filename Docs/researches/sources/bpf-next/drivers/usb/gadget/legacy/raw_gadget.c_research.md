# Research: sources/bpf-next/drivers/usb/gadget/legacy/raw_gadget.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/raw_gadget.c`
- Purpose: exposes a low-level misc-device API (`/dev/raw-gadget`) for userspace-controlled gadget emulation, including EP0 control handling, endpoint enable/disable, endpoint I/O, and bus event delivery.
- Important symbols/config: `struct raw_dev` owns driver registration state, EP0 flags, event queue, and endpoint table; `struct raw_ep` wraps endpoint state/request; `raw_event_queue` is a semaphore-backed FIFO; IOCTL handlers implement the UAPI from `uapi/linux/usb/raw_gadget.h`.
- Dependencies/integration: bridges miscdevice/file-ioctl interfaces to `usb_gadget_driver` callbacks (`gadget_bind/setup/disconnect/...`) and `usb_ep_*` primitives; `raw_ioctl_init()` builds a unique gadget driver name using `ida_alloc()`, then `raw_ioctl_run()` registers it against a chosen UDC.
- Risks: userspace controls descriptors and endpoint operations almost directly, so validation is essential but intentionally narrow; many operations transition device state under spinlock and then block or queue work outside it, so race analysis matters; queue overflow forces device failure state.
- Study notes: trace state machine `STATE_DEV_OPENED` -> `INITIALIZED` -> `REGISTERING` -> `RUNNING`; EP0 flow is `gadget_setup()` queues `USB_RAW_EVENT_CONTROL`, then userspace answers via `USB_RAW_IOCTL_EP0_{READ,WRITE,STALL}`.
