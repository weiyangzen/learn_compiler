# Research: sources/bpf-next/include/linux/iio/hw-consumer.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/hw-consumer.h`
Purpose: declares the in-kernel “hardware consumer” API for IIO producers.  
Important symbols: opaque `struct iio_hw_consumer` plus alloc/free, devm alloc, enable, and disable functions.  
Dependencies/integration: used by kernel consumers that need to activate sensor hardware via IIO without going through userspace-facing interfaces.  
Risks/study notes: the header is intentionally opaque, so lifetime and enable/disable sequencing must be learned from implementation or users; this file only exposes the minimal contract.
