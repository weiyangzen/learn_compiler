# Research: sources/binutils-gdb/sim/cris/cpuv10.h

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cris/cpuv10.h`
Purpose: generated CRIS v10 CPU-family definition header, describing hardware state layout, virtual-register macros, semantic argument buffers, and instruction-field extraction macros. Important content includes `CRISV10F_CPU_DATA`, the `GET_H_*`/`SET_H_*` macros for PC/registers/status bits, the special handling of SR 5/13 packing condition/mode bits, the prohibition on ordinary GPR access to architectural PC via `GET_H_GR_PC`/`SET_H_GR_PC`, `union sem_fields`, and the large family of `EXTRACT_IFMT_*` macros that decode instruction formats. Dependencies are `cgen-engine.h`, runtime fetch macros like `GETIMEMUSI`, and other generated CGEN descriptors (`IDESC`, `IADDR`, semantic unions). Integration role: this is the core ABI contract for CRIS v10 decode/execution; main risks are macro opacity, generated code size/complexity, and semantic sharp edges around PC-as-register and status-register aliasing.
