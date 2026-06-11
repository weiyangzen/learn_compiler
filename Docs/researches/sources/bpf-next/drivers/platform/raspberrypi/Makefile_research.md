# Research: sources/bpf-next/drivers/platform/raspberrypi/Makefile

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/Makefile`
- Purpose: Build rules for VCHIQ core and optional MMAL layer.
- Key symbols/config: `vchiq.o` is a composite of `vchiq_core`, `vchiq_arm`, `vchiq_bus`, `vchiq_debugfs`, plus `vchiq_dev` only if `CONFIG_VCHIQ_CDEV`; `vchiq-mmal/` is built under `CONFIG_BCM2835_VCHIQ_MMAL`.
- Integration role: shows the layering: core protocol, ARM/platform glue, bus, debugfs, optional userspace ABI, then MMAL service.
- Study notes: char-device support is cleanly separable from in-kernel VCHIQ consumers.
