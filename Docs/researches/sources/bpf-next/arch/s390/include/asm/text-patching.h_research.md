# Research: sources/bpf-next/arch/s390/include/asm/text-patching.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/text-patching.h`
Very small text-patching support header: `sync_core()` serializes with `bcr_serialize()`, and external `text_poke_sync*()` hooks are declared. Its role is instruction-stream coherence around live patching or alternatives.
