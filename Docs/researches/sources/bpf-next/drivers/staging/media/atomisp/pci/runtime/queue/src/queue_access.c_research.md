# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/queue/src/queue_access.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/queue/src/queue_access.c`
- Low-level backend for reading/writing remote queue descriptors and elements in SP or host memory.
- It switches on `rdesc->location`: SP access uses `sp_dmem_load/store[_uint8]`, host access uses `hmm_load/store`, and ISP access is explicitly unsupported. The descriptor loader contains a workaround returning `-EDOM` if a read SP queue size comes back as zero.
- Study note: this file is hardware/memory-transport glue, not queue policy; address types are raw numeric offsets/pointers, so alignment and lifetime come from callers.
