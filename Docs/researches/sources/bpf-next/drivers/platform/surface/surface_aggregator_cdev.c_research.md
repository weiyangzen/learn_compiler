# Research: sources/bpf-next/drivers/platform/surface/surface_aggregator_cdev.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_aggregator_cdev.c`
Provides the debug/development misc device `/dev/surface/aggregator`, allowing userspace to issue synchronous SSAM requests, enable/disable events, register observer notifiers, and read queued events via a per-open FIFO with poll/fasync support. Important symbols are `struct ssam_cdev`, `struct ssam_cdev_client`, `SSAM_CDEV_*` ioctls, notifier translation into `struct ssam_cdev_event`, and shutdown coordination through `SSAM_CDEV_DEVICE_SHUTDOWN_BIT`. Integration depends on the SSAM controller core and event-notifier APIs; study risks include lifetime/shutdown races across open file handles and a suspicious `ssam_cdev_notifier_unregister_all()` loop that unregisters by `i + 1` rather than by stored target category.
