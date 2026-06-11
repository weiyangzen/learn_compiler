# Research: sources/bpf-next/drivers/media/mc/Makefile

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mc/Makefile`
Build glue for the media-controller core object list, always building `mc-device.o`, `mc-devnode.o`, `mc-entity.o`, `mc-request.o`, and conditionally `mc-dev-allocator.o` when USB is enabled. Integration role is linking the MC core into `mc.o` under `CONFIG_MEDIA_SUPPORT`; risk is mainly object selection drift if config dependencies change. Study note: `mc-dev-allocator.o` exists only for USB-capable builds.
