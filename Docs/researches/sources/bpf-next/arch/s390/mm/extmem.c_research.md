# Research: sources/bpf-next/arch/s390/mm/extmem.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/extmem.c`
- Purpose: z/VM DCSS/external-memory segment management: query type, load/unload, switch shared mode, save, and user-facing warnings.
- Important symbols: `struct dcss_segment` tracks loaded segments, resource reservations, refcount, VM type, and multipart ranges. Core flows are `query_segment_type()`, `__segment_load()`, `segment_modify_shared()`, `segment_unload()`, and `segment_save()`.
- Dependencies/config: heavily tied to VM-only execution via `machine_is_vm()`, diagnose `0x64`, `vmem_add_mapping()/vmem_remove_mapping()`, `iomem_resource`, `cpcmd()`, and s390 EBCDIC helpers.
- Integration role: bridges z/VM segment operations into Linux memory/resource management, ensuring loaded DCSS ranges are represented in the kernel virtual map and iomem tree.
- Risks: resource/mapping rollback paths are complex and worth auditing. `segment_modify_shared()` frees the segment entirely on some reload failures, so callers must tolerate disappearance. Overlap checks are coarse (`>> 20`) and intentionally page-megabyte based.
- Study notes: multipart segments are only accepted if contiguous and all pieces are EW/EN. Purge on unload is forced onto CPU 0 as a firmware/workaround requirement.
