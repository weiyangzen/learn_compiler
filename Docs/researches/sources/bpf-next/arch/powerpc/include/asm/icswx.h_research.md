# Research: sources/bpf-next/arch/powerpc/include/asm/icswx.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/icswx.h`
- Purpose: data structures and inline instruction wrapper for the PowerPC ICSWX coprocessor request path.
- Important symbols: CCB/CSB/DDE/CRB field masks and alignments, packed/aligned structs `coprocessor_completion_block`, `coprocessor_status_block`, `data_descriptor_entry`, `nx_fault_stamp`, `coprocessor_request_block`, CCW field masks, result bits `ICSWX_*`, inline `icswx()`.
- Dependencies/integration: depends on opcode macro `PPC_ICSWX`; comments note shared structure use with VAS-NX.
- Risks/study notes: alignments are strict and ABI-like (`CRB_ALIGN` 256 despite struct aligned 128 comment path). `icswx()` asserts `sizeof(*crb) == 128`, so structure drift is guarded.
