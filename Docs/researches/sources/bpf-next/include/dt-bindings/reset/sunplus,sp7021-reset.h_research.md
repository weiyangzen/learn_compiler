# Research: sources/bpf-next/include/dt-bindings/reset/sunplus,sp7021-reset.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sunplus,sp7021-reset.h`
Large flat reset namespace for Sunplus SP7021. Important symbols are the many `RST_*` indices spanning system fabric, DDR, serial/IP blocks, display, security, and networking; this is purely binding ABI, but the breadth implies a matching reset controller with many domains. Risk/study note: names like `RST_PERI0/1`, `RST_RBUS_L00`, and `RST_AXI_GLOBAL` are SoC-internal and require cross-checking against hardware docs when mapping DTS usage.
