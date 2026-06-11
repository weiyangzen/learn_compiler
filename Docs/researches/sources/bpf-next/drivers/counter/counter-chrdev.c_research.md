# Research: sources/bpf-next/drivers/counter/counter-chrdev.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/counter-chrdev.c`
Purpose: implements the Counter char device ABI for event watches, `read()/poll()/ioctl()`, and event queuing to userspace. Important symbols are `counter_chrdev_read/poll/ioctl/open/release`, `counter_add_watch()`, `counter_enable_events()/counter_disable_events()`, `counter_get_data()`, and exported `counter_push_event()`. It depends on `struct counter_device`, driver `counter->ops` callbacks, `kfifo`, wait queues, mutex/spinlock pairs, and `array_index_nospec()` for bounds hardening. Integration role: this is the event path shared by Counter drivers; drivers validate/enable watches and call `counter_push_event()` from IRQ or process context. Risks/study notes: watch state spans two lists (`events_list` live, `next_events_list` staged) and multiple locks, so ordering and teardown semantics matter; event status is stored as negated read return code, and array extension IDs are flattened through `counter_get_ext()`.
