# Research: sources/bpf-next/drivers/usb/mon/mon_bin.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mon/mon_bin.c`
- Purpose: binary usbmon userspace ABI, including ring-buffer capture, character device, mmap support, and ioctl-based fetch/flush/stat operations.
- Important symbols: `struct mon_bin_hdr` is the user-visible per-event header; `struct mon_reader_bin` owns a per-open ring buffer and reader hooks; `mon_bin_event` serializes URB submit/complete/error data; `MON_IOCX_GET`, `MON_IOCX_MFETCH`, `MON_IOCG_STATS`, and compat variants define the control ABI.
- Dependencies/integration: hooks into monitor core through `mon_reader` callbacks, exposes `/dev` nodes via `class_register`/`cdev_add`, and depends on USB URB internals, scatterlists, wait queues, `poll`, `mmap`, and compat pointer translation.
- Risks/study notes: heavy concurrency between producer callbacks and reader/ioctl/mmap consumers is managed with `b_lock` plus `fetch_lock`; ring buffer stores variable-size events with alignment and optional filler packets for contiguous mmap consumers; captured data may be truncated, flagged unavailable (`'D'`, `'Z'`, etc.), or dropped under pressure (`cnt_lost`); correctness depends on careful header/data size accounting and wrap handling.
