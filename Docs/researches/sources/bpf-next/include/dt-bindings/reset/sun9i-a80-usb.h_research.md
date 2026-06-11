# Research: sources/bpf-next/include/dt-bindings/reset/sun9i-a80-usb.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun9i-a80-usb.h`
A80 USB reset-binding header defining host-controller and PHY/HSIC reset IDs (`RST_USB*_HCI`, `RST_USB*_PHY`, `RST_USB*_HSIC`). It is self-contained and clearly partitions controller resets from PHY-side resets, which is important for USB driver integration. Risk is misbinding HCI vs PHY lines in DTS, since the numbering is compact but semantically split.
