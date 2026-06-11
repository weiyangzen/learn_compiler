# Research: sources/bpf-next/include/linux/iio/iio.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/iio.h`
Purpose: primary kernel-internal IIO core API and data model.  
Important symbols: channel metadata (`struct iio_chan_spec`, `struct iio_scan_type`, `struct iio_event_spec`, `struct iio_chan_spec_ext_info`, `struct iio_enum`), device callback table (`struct iio_info`), buffer hooks (`struct iio_buffer_setup_ops`), device object (`struct iio_dev`), registration helpers, mode-claim helpers, mount-matrix helpers, timestamp/buffer declaration macros, ACPI helpers, and unit-conversion macros.  
Dependencies/integration: central nexus for IIO drivers, triggers, buffers, sysfs, event delivery, and clock/timestamp handling; includes `cleanup.h` to provide guard/ACQUIRE locking patterns.  
Risks/study notes: many invariants are documented only in comments, especially around operating modes, scan types, and direct-vs-buffer locking; misuse of `info_mask*`, `scan_index`, or `ext_scan_type` support can break sysfs ABI or buffer layout.
