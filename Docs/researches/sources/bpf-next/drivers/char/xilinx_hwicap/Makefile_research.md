# Research: sources/bpf-next/drivers/char/xilinx_hwicap/Makefile

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xilinx_hwicap/Makefile`
- Purpose: builds the Xilinx HWICAP module as a composite object `xilinx_hwicap_m.o`.
- Important symbols/config: enabled by `CONFIG_XILINX_HWICAP`; object list is `xilinx_hwicap.o fifo_icap.o buffer_icap.o`.
- Dependencies/integration: the top-level driver selects one of the two transport backends at runtime, but both backend objects are always linked into the module.
