# Research: sources/bpf-next/tools/hv/hv_fcopy_uio_daemon.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/hv/hv_fcopy_uio_daemon.c`
- Implements host-to-guest Hyper-V file copy over a UIO-mapped VMBus channel. It discovers the fcopy device/channel in sysfs, maps the ring buffer, negotiates IC versions, then processes `START_FILE_COPY`, `WRITE_TO_FILE`, and `COMPLETE_FCOPY` messages.
- Important symbols: `get_ring_buffer_size()`, `hv_fcopy_create_file()`, `vmbus_prep_negotiate_resp()`, `hv_fcopy_send_data()`, `fcopy_pkt_process()`, and `vmbus_uio_map()/rte_vmbus_chan_recv_raw()/rte_vmbus_chan_send()`. Dependencies are `linux/hyperv.h`, `vmbus_bufring.h`, `/sys/bus/vmbus/devices/...`, and `/dev/uio*`.
- Risks/study notes: `wcstoutf8()` is lossy and only preserves ASCII, replacing non-ASCII UTF-16 code units with `'X'`. Path handling mutates `path_name` in place during directory creation and assumes host-provided strings fit `W_MAX_PATH`.
