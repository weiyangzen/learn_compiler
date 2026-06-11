# Research: sources/bpf-next/arch/s390/kernel/crash_dump.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/crash_dump.c`
- Core s390 kdump/vmcore implementation: saves CPU register state into `struct save_area`, copies old memory from either kdump remap or HSA, remaps oldmem for `/proc/vmcore`, and constructs the ELF core header/notes dynamically.
- Key symbols include `copy_oldmem_*`, `remap_oldmem_pfn_range*`, `save_area_*`, `elfcorehdr_alloc()`, note builders, and old-kernel vmcoreinfo retrieval from lowcore or OS info. Dependencies span memblock, ELF, lowcore offsets, SCLP/HSA, OS info, and FPU/vector save formats; risks are concentrated in pointer arithmetic, old/new address-space translation, and the dual kdump vs zfcp/nvme dump paths.
