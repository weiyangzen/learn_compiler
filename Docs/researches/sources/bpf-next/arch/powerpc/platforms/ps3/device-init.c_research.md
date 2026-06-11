# Research: sources/bpf-next/arch/powerpc/platforms/ps3/device-init.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/device-init.c`
Purpose: PS3 device discovery/registration layer that reads the repository, instantiates system-bus devices, and runs a background probe thread for storage notifications. Key symbols are the `ps3_setup_*_device()` family, `ps3_register_devices()`, `ps3_probe_thread()`, and the notification-device mini-protocol.

Dependencies/integration: depends on LV1 storage/event calls, repository accessors, PS3 system-bus registration, DMA/MMIO region helpers, and reboot notifier shutdown of the probe thread. Risks include large init-time surface area, many alloc/register failure paths, asynchronous probe ordering, and reliance on firmware repository consistency across device classes.
