# Research: sources/bpf-next/drivers/gpu/host1x/job.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/job.c`
Implements host1x job construction and memory preparation: alloc/free, gather/wait recording, pinning reloc targets and gathers, optional gather-copy firewall validation, relocation patching, unpinning, and debug dumping. Important symbols are `host1x_job_alloc`, `host1x_job_pin/unpin`, `copy_gathers()`, `validate()`, and `do_relocs()`; dependencies include BO pin/mmap helpers, DMA/IOMMU APIs, syncpoints, and channel/job structures. Integration role: prepares a safe, DMA-addressable command stream before `channel_hw.c` emits gathers. Risks/study notes: firewall mode changes the trust model substantially, validation only understands a subset of opcodes, and multi-chunk mappings are rejected to preserve contiguous-address assumptions.
