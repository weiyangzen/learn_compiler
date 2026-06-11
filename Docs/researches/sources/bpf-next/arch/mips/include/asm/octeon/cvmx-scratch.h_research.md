# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-scratch.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-scratch.h`
Purpose: inline accessors for the per-core local scratchpad window. Important symbols: `CVMX_SCRATCH_BASE` and `cvmx_scratch_read{8,16,32,64}` / `cvmx_scratch_write{8,16,32,64}`.

Dependencies/integration: depends on `CASTPTR`; POW async APIs use this scratch space for IOBDMA responses. Risks/study notes: comments and function names show a small documentation mismatch (`write16` comment says 32-bit, `write32` comment says 16-bit); all addresses are byte addresses and callers must enforce alignment/ownership.
