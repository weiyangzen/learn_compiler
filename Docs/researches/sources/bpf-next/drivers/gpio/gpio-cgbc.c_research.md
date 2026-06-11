# Research: sources/bpf-next/drivers/gpio/gpio-cgbc.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-cgbc.c`
GPIO frontend for the Congatec Board Controller MFD, exposing 14 GPIOs through serialized controller commands rather than MMIO. Important pieces are `cgbc_gpio_cmd()`, split-bank command selection with `(offset > 7)`, and the mutex-protected read-modify-write helpers for value and direction. Integration depends on the parent `cgbc_device_data` and `cgbc_command()` transport; study note is that every get/set/direction operation is a transactional firmware round trip, so latency and failure handling matter more than with ordinary register GPIOs.
