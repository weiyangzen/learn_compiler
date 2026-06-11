# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/base.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/base.c`
Generic fault-subdevice core: allocates fault buffers, pins backing memory, installs notification events, and delegates init/fini/intr behavior to `struct nvkm_fault_func`. Important integration points are `nvkm_fault_oneinit_buffer()`, event hooks that toggle per-buffer interrupts, and user-object exposure via `nvkm_ufault_new`; risks are buffer pin failures and the assumption that backend `buffer.info/pin/init` callbacks fully describe the hardware.
