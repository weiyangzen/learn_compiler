# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_dmah.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_dmah.c`
- Purpose: standard object type for DMA handle (`ib_dmah`) allocation/free with optional CPU affinity and TPH metadata.
- Important symbols: `uverbs_free_dmah()` calls `ops.dealloc_dmah` and removes restrack state; `UVERBS_METHOD_DMAH_ALLOC` parses optional `CPU_ID`, enum `TPH_MEM_TYPE`, and `PH`, validates them, then calls `ops.alloc_dmah`; `uverbs_dmah_mem_type[]` is the enum spec backing `UVERBS_ATTR_ENUM_IN`.
- Dependencies/config: requires device ops `alloc_dmah` and `dealloc_dmah`; uses `cpumask_test_cpu()` against `current->cpus_ptr`; restrack is enabled for the object.
- Integration role: provides an optional handle that can be attached to MR registration to carry DMA placement/hinting metadata.
- Risks: optional field semantics are encoded through `valid_fields`; bad enum/spec mismatches or future extension mistakes could break ABI discovery. CPU permission is checked against current affinity mask, not broader policy.
- Study notes: this is another newer object. The enum attr shows how ioctl UAPI encodes feature-selection without inline numeric payload.
