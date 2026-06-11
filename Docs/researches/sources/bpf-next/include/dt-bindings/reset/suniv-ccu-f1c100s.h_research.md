# Research: sources/bpf-next/include/dt-bindings/reset/suniv-ccu-f1c100s.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/suniv-ccu-f1c100s.h`
Reset IDs for the Allwinner F1C100S CCU. The header enumerates bus and functional resets for USB, storage, media, display, codec, IR, RSB, I2C, and UART, and is consumed as DT ABI rather than implementation logic. Study note: this SoC mixes older multimedia blocks (`DE_BE`, `DE_FE`, `DEINTERLACE`, `TVE`) into one flat reset namespace.
