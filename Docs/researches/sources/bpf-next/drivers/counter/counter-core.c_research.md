# Research: sources/bpf-next/drivers/counter/counter-core.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/counter-core.c`
Purpose: core lifecycle and registration code for `struct counter_device`, including allocation, release, sysfs hookup, char-device hookup, and bus/major registration. Key pieces are `counter_alloc()/counter_put()`, `counter_add()/counter_unregister()`, `devm_counter_alloc()/devm_counter_add()`, `counter_priv()`, the `counter_bus_type`, and `counter_device_release()`. Dependencies include `ida` for IDs, `cdev_device_add()`, the sysfs/chrdev helpers, and the embedded `struct device` lifetime model. Integration role: all Counter drivers consume this API and typically only fill `counter->ops`, `signals`, `counts`, and `ext` before calling add/register helpers. Risks/study notes: unregister only nulls `counter->ops` and wakes waiters, so char-device readers rely on that contract; the private-data allocation helper preserves DMA-safe alignment.
