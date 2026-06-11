# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/bus.h

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/bus.h`
- **Purpose:** Declares the bus-neutral device wrapper and bus-detection helpers.
- **Important symbols/config:** `enum b43_bus_type`, `struct b43_bus_dev`, bus function-pointer table, cached board/chip/core metadata, and helpers `b43_bus_host_is_pcmcia()`, `b43_bus_host_is_pci()`, `b43_bus_host_is_sdio()`.
- **Integration role:** This is the type boundary between core driver logic and BCMA/SSB transport specifics.
- **Dependencies:** Expects BCMA/SSB types to be visible when corresponding configs are enabled.
- **Risks:** Because the union stores either `bcma_device *` or `ssb_device *`, correct `bus_type` tagging is essential; several later quirks branch on these helpers.
- **Study notes:** Pair with `bus.c`; the header shows what information is normalized for the rest of the driver.
