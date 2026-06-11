# Research: sources/bpf-next/arch/powerpc/platforms/83xx/mpc837x_rdb.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/mpc837x_rdb.c`
Purpose: board support for MPC837x RDB/WLAN boards, especially USB setup and SD pin muxing on RDB hardware. Important symbols: `mpc837x_rdb_sd_cfg()` remuxing USBB/SPI pins to SD via SICR registers, `mpc837x_rdb_setup_arch()`, compatibility list `board[]`, and machine definition. Dependencies are generic 83xx setup, 837x USB config, IMMR mapping, and IPIC/PCI helpers. Integration role: adds one board-specific mux rewrite after common arch bring-up to support SD wiring differences from MDS boards. Risks/study notes: the SD reconfiguration assumes those pins are unused by USB on RDB boards; that assumption is encoded directly in comments and register writes.
