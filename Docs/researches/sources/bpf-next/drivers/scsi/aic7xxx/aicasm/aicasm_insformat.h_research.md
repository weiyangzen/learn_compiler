# Research: sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_insformat.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_insformat.h`
- Purpose: binary layout definitions for sequencer instruction encodings plus opcode constants.
- Important symbols/config: `struct ins_format1..6`, `union ins_formats`, `struct instruction`, opcode constants like `AIC_OP_*`, 16-bit/far-branch opcode encodings, endian-dependent bitfield layout.
- Dependencies/integration: used by parser/emitter to construct 32-bit sequencer instructions and by `aicasm.c` for byte output.
- Risks/study notes: bitfields are compiler/endian sensitive; the header explicitly branches on `__LITTLE_ENDIAN`, so generated code correctness depends on host compiler honoring these layouts consistently.
