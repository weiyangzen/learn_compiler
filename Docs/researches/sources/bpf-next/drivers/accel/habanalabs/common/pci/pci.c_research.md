# Research: sources/bpf-next/drivers/accel/habanalabs/common/pci/pci.c

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/pci/pci.c`
- Purpose: shared PCI transport layer for BAR mapping, ELBI register access, iATU programming, inbound/outbound region setup, and device-level PCI bring-up/teardown.
- Important symbols: `hl_pci_bars_map`, `hl_pci_elbi_read`, `hl_pci_iatu_write`, `hl_pci_set_inbound_region`, `hl_pci_set_outbound_region`, `hl_get_pci_memory_region`, `hl_pci_init`, `hl_pci_fini`.
- Dependencies/config: Linux PCI APIs, `hw_ip/pci/pci_general.h` register definitions, tracepoints, `asic_prop` DBI/iATU addresses and DMA mask, and `asic_funcs->{pci_bars_map,init_iatu}`.
- Integration role: this is the shared low-level PCI initialization path used before most device interaction; it sets DMA masks, maps BARs, and programs address translation windows.
- Risks: BAR handling assumes three 64-bit BARs at indices `0/2/4`. ELBI operations are polling loops with timeout and sleep; failures degrade to generic `-EIO`. `hl_pci_set_inbound_region()` and `hl_pci_set_outbound_region()` aggregate return codes with `rc |= ...`, which preserves failure but hides the first failing write. The aux DBI-window restore/write is intentionally best-effort under secure firmware.
- Study notes: if tracing data paths, ELBI read/write tracepoints are the visibility hooks; if debugging DMA addressing, `hl_get_pci_memory_region()` and iATU region setup are the first places to inspect.
