# Research: sources/bpf-next/drivers/net/ethernet/socionext/netsec.c

Source group: `group-002651-d283b964690e`
Grouped report: `Docs/researches/groups/group-002651-d283b964690e_research.md`

## `sources/bpf-next/drivers/net/ethernet/socionext/netsec.c`
- Purpose: platform Ethernet driver for Socionext NETSEC on Synquacer-class hardware. It combines MDIO/GMAC control, descriptor DMA, NAPI RX/TX, page-pool-backed buffers, XDP, runtime PM, firmware/EEPROM microcode loading, and OF/ACPI probing.
- Important symbols/configuration: `struct netsec_priv` is the central state; `struct netsec_desc_ring` and `struct netsec_de` define software and hardware descriptor rings; `netsec_reset_hardware()` loads microcode from EEPROM-mapped memory and programs descriptor bases; `netsec_start_gmac()` / `netsec_stop_gmac()` control GMAC state; `netsec_process_rx()` and `netsec_clean_tx_dring()` are the NAPI data path; `netsec_xdp_*` functions add XDP pass/drop/redirect/tx support; `netsec_et_set_coalesce()` directly programs RX/TX interrupt moderation registers.
- Dependencies: platform bus, OF/ACPI/property APIs, PHYLIB and MDIO, page_pool, XDP/BPF, NAPI/GRO, runtime PM, clocks, DMA mapping, and checksum helpers. Build-time dependency on `PAGE_POOL` in Kconfig matches actual usage.
- Integration role: this is a modern SoC NIC driver, unlike the older SMSC files. It bridges firmware-described hardware resources, microengine command buffers stored in EEPROM-mapped memory, Linux PHY management, and fast-path page_pool/XDP packet handling.
- Risks: open/close and XDP setup stop and restart the device, so feature toggles are disruptive. Hardware reset depends on external microcode regions being present and readable from EEPROM-described addresses. TX cleanup updates `tx_packets` by cleaned descriptor count, which matches the driver’s one-descriptor-per-packet assumption. RX replenishment allocates replacement buffers before handing packets up; allocation pressure can stall progress. ACPI and OF probe paths diverge materially in PHY setup.
- Study notes: read in this order: register/descriptor definitions, MDIO/GMAC helpers, ring setup/reset, RX/TX NAPI path, XDP path, then OF/ACPI probe. The most distinctive parts are microcode loading and the RX page_pool/XDP integration.
