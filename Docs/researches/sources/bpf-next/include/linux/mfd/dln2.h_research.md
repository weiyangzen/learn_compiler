# Research: sources/bpf-next/include/linux/mfd/dln2.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/dln2.h`
Purpose: public command/event interface for DLN2 USB multi-function devices. Important symbols: command composer `DLN2_CMD(cmd, id)`, minimal `struct dln2_platform_data` with sub-driver handle and port, callback type `dln2_event_cb_t`, registration APIs for event callbacks, and synchronous transfer API plus `dln2_transfer_rx/tx()` inline wrappers. Dependencies/integration: child platform drivers use `struct platform_device *` plus these helpers to talk through the parent DLN2 transport. Risks/study notes: callback documentation explicitly says events arrive in interrupt context and payload lifetime is only during the callback, so consumers must copy data immediately. The API uses mutable `ibuf_len` as in/out state, so callers must initialize it correctly to avoid truncation bugs.
