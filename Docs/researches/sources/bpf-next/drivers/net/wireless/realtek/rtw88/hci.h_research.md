# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/hci.h

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/hci.h`
- Purpose: abstracts PCI/USB/SDIO host-controller operations and provides inline register/helper wrappers used across the driver.
- Core interface: `struct rtw_hci_ops` covers TX enqueue/kickoff, queue flushing, setup/start/stop, power-save transitions, interface config, firmware page/data writes, and raw register I/O.
- Inline helpers: `rtw_hci_*` wrappers dispatch into ops; `rtw_read*` / `rtw_write*` and `*_set` / `*_clr` / `*_mask` provide common register manipulation; `rtw_read_rf` / `rtw_write_rf` route RF access through chip ops and assert `rtwdev->mutex` is held.
- Dependencies: assumes `rtwdev->hci.ops`, `rtwdev->chip->ops`, and `rtwdev->hw` are initialized; used pervasively by `efuse.c`, `fw.c`, `mac.c`, and debug code.
- Integration role: this is the lowest common software I/O layer above bus-specific implementations.
- Risks: most wrappers do no NULL checking except a few optional ops; register-mask helpers assume nonzero masks and alignment (`rtw_write32_mask()` warns on unaligned addresses).
- Study notes: understanding these helpers is necessary to distinguish bus-level I/O (`hci.ops`) from chip-level RF semantics (`chip->ops`).
