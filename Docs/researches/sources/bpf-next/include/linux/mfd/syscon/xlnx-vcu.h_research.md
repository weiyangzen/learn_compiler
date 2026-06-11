# Research: sources/bpf-next/include/linux/mfd/syscon/xlnx-vcu.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/syscon/xlnx-vcu.h`
Simple register offset list for the Xilinx VCU syscon block, covering encoder/decoder enable, color depth/range, frame sizes, clocking, status, and gasket init. It is an address map header for VCU control drivers. Risk is typo-level only (`VCU_ECODER_ENABLE` spelling); consumers rely on exact offsets.
