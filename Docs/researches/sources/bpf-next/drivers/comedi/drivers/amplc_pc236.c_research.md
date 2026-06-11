# Research: sources/bpf-next/drivers/comedi/drivers/amplc_pc236.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_pc236.c`
- Very small ISA front-end for the Amplicon PC36AT. It allocates `pc236_private`, claims the legacy I/O region, and hands off to `amplc_pc236_common_attach()` with the requested IRQ.
- Integration role is only board naming and legacy attach glue; all real 8255 and interrupt-subdevice behavior lives in the common helper. Study note: this file matters mostly as the ISA counterpart to the shared `pc236` framework.
