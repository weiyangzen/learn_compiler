# Research: sources/bpf-next/include/dt-bindings/reset/sun8i-v3s-ccu.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun8i-v3s-ccu.h`
DT reset-binding ABI for Allwinner V3s CCU. It defines sparse numeric reset IDs (`RST_USB_PHY0`, `RST_MBUS`, `RST_BUS_*`) used by DT consumers and the CCU/reset driver; the explicit “not available on V3s” note for `RST_BUS_I2S0` matters because these numbers are stable ABI and must not be renumbered. Risk/study note: the trailing include-guard comment names `SUN8I_H3_H_`, which looks like copy/paste noise but not a functional problem.
