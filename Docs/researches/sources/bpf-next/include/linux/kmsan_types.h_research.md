# Research: sources/bpf-next/include/linux/kmsan_types.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kmsan_types.h`
- Purpose: minimal type definitions inserted into existing kernel structures for KMSAN context tracking.
- Important symbols/config: hard-coded TLS buffer sizes (`KMSAN_RETVAL_SIZE`, `KMSAN_PARAM_SIZE`) are used to define `struct kmsan_context_state`, then undefined. `struct kmsan_ctx` adds runtime/depth bookkeeping around that state.
- Integration role: this is a pure type/layout header, likely included where task or context structs embed KMSAN bookkeeping.
- Risks/study notes: the sizes are described as originating from LLVM’s MSan pass, so they are effectively toolchain-coupled. Because this is layout-only, any size drift would have wide structural consequences.
