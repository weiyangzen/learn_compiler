# Research: sources/bpf-next/arch/mips/include/asm/sn/klkernvars.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/klkernvars.h`
- Purpose: minimal description of per-node kernel variable placement metadata.
- Important symbols: `KV_MAGIC`, field offsets for assembly, and `kern_vars_t` carrying RO/RW NASIDs and base addresses.
- Integration: used with mapped-kernel support and low-memory discovery of replicated kernel segments.
- Risks/study notes: small, layout-sensitive firmware/kernel contract; no helper macros beyond offsets and magic.
