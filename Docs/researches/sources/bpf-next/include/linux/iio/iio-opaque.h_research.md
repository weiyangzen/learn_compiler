# Research: sources/bpf-next/include/linux/iio/iio-opaque.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/iio-opaque.h`
Purpose: exposes the IIO core’s private wrapper around `struct iio_dev`.  
Important symbols: `struct iio_dev_opaque` embeds the public `iio_dev` and adds internal mode/state locks, event/buffer bookkeeping, sysfs groups, chrdev, timestamp clock, debugfs state, and bounce-buffer storage; `to_iio_dev_opaque()` unwraps from public to private.  
Dependencies/integration: tightly coupled to the IIO core implementation, not normal drivers; it relies on many core types like buffers, event interfaces, ioctl handlers, and debugfs.  
Risks/study notes: field comments are valuable for understanding core behavior boundaries; this is effectively internal ABI, so changes here ripple across IIO core internals and debug/buffer/event subsystems.
