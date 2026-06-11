# Research: sources/bpf-next/include/dt-bindings/reset/xlnx-versal-resets.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/xlnx-versal-resets.h`
Versal reset IDs encoded as opaque 32-bit values, not simple small integers. The value shape (`0xc...U`) suggests bitfield-packed reset metadata consumed by Xilinx firmware/PM APIs; symbols cover PMC/PS/PL reset hierarchy, debug, CPM, PCIe, and AIE. Risk is high for manual edits because these constants likely embed multiple semantics, so they should be treated as firmware ABI tokens, not renumberable enums.
