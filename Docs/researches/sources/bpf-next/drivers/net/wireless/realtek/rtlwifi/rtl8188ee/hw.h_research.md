# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.h

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.h`
- Purpose: public prototypes for the RTL8188EE hardware-control implementation.
- Important symbols/configuration: entry points for init/shutdown, interrupt handling, network type/QoS, beacon setup, register accessors, rate-table updates, security key programming, BT coexist hooks, and firmware clock-off timer callback.
- Dependencies: included by chip registration/glue code outside this subset and by other local modules.
- Integration role: defines the chip-specific surface exported from `hw.c` to the rest of rtlwifi.
- Risks: header naming is stale (`RTL92CE_HW_H__`), which signals copy-forward maintenance and can make grep-based navigation noisier.
- Study notes: small but useful as an index of the hardware responsibilities implemented in `hw.c`.
