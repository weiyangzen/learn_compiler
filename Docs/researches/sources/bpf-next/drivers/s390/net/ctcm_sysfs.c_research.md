# Research: sources/bpf-next/drivers/s390/net/ctcm_sysfs.c

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ctcm_sysfs.c`
- Purpose: provides sysfs attributes for runtime inspection and limited configuration of CTCM devices.
- Important symbols: `ctcm_buffer_show()/ctcm_buffer_write()` expose `buffer`; `ctcm_proto_show()/ctcm_proto_store()` expose `protocol`; `ctcm_type_show()` reports detected channel type; `stats_show()/stats_write()` print or reset profiling counters; `ctcm_attr_groups[]` is the exported attribute group used by the device type in `ctcm_main.c`.
- Configuration behavior: buffer writes validate against `CTCM_BUFSIZE_LIMIT` and minimum MTU framing requirements, propagate the new size into both channels, and mark both with `CHANNEL_FLAGS_BUFSIZE_CHANGED`; protocol writes accept only a subset of `CTCM_PROTO_*` values and simply store into `priv->protocol`.
- Dependencies: uses `ctcm_main.h` structures and helper macros; assumes `priv->channel[CTCM_READ/WRITE]` and the netdevice are already present for buffer/stat access.
- Integration role: this is the operator-facing management surface for the driver, attached via `ctcm_devtype.groups` and the global `ctcm_attr_groups`.
- Risks: `protocol` can be changed by sysfs but this file shows no coordination with already-initialized channels/FSMs, so changing it on a live device may be unsafe unless other code constrains usage; stats output goes to kernel log via `printk` rather than returning detailed text through sysfs, which is unusual; `priv->channel[WRITE]` uses bare `WRITE`, relying on an external macro definition.
- Study notes: buffer resizing is lazy; actual transfer buffers are reallocated later when `ctcm_checkalloc_buffer()` notices `CHANNEL_FLAGS_BUFSIZE_CHANGED`.
