# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ptp.h

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ptp.h`
Purpose: public prototypes for shared PTP helpers.

Important symbols/configuration:
- Declares PPS event handling, cyclecounter reset, full PTP init/reset/suspend/stop lifecycle, RX timestamp extraction, and hwtstamp get/set entry points.

Dependencies:
- Consumed by shared datapath/control code that needs to initialize or invoke PTP behavior.

Integration role:
- Narrow API boundary from the common PTP implementation into the rest of the driver stack.

Risks:
- Behavioral assumptions, especially around device running state and timestamp mode persistence, are in `wx_ptp.c`, not visible from the header.

Study notes:
- Small surface area; most PTP complexity is intentionally hidden in the implementation.
