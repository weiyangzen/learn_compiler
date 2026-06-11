# Research: sources/bpf-next/sound/pci/cs46xx/cs46xx_dsp_scb_types.h

Source group: `group-004241-e26350dfd8ab`
Grouped report: `Docs/researches/groups/group-004241-e26350dfd8ab_research.md`

## `sources/bpf-next/sound/pci/cs46xx/cs46xx_dsp_scb_types.h`
- Purpose: defines the host-side C layouts for DSP stream control blocks, parameter blocks, DMA requestors, and special-purpose task state used by the CS46xx SP OS. This is effectively an ABI description between the Linux driver and firmware running on the DSP.
- Important layout mechanism: `___DSP_DUAL_16BIT_ALLOC(a, b)` swaps adjacent `u16` field order by host endianness, so 32-bit DSP words keep the same high/low-halfword meaning on little- and big-endian CPUs.
- Key structs: `dsp_generic_scb` is the common SCB shape; `dsp_spos_control_block` and `dsp_task_tree_control_block`-related types represent scheduler state; many specialized SCBs (`dsp_codec_output_scb`, `dsp_src_task_scb`, `dsp_vari_decimate_scb`, `dsp_spdifiscb`, etc.) map specific firmware algorithms and fixed offsets.
- Dependencies/integration: included by higher-level SPOS metadata headers and used by static initializers in DSP setup code; offset constants in `dsp_spos.h` assume these layouts exactly.
- Risks: there are no compile-time size/offset assertions, so any packing/alignment change would silently break hardware interaction; comments explicitly warn about host/DSP concurrent modification and atomic dword-write constraints.
- Study notes: treat the comments as firmware ABI documentation, not ordinary C API docs; cross-check `SCBsubListPtr`, `SCBVolumeCtrl`, FIFO pointer fields, and the first 13/16 dword conventions against `dsp_spos.c` initializers.
