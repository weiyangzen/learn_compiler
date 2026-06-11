# Research: sources/bpf-next/drivers/net/mdio/mdio-bitbang.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-bitbang.c`
Purpose: Generic software MDIO implementation over caller-provided pin operations, supporting clause 22 and clause 45.

Important symbols/config: Timing constants `MDIO_DELAY`, `MDIO_READ_DELAY`; command encoders `mdiobb_cmd` and `mdiobb_cmd_addr`; exported helpers `mdiobb_read/write_c22/c45`; allocator `alloc_mdio_bitbang()`.

Dependencies/integration: Consumed by GPIO-based and other custom bitbang buses through `mdiobb_ctrl`/`mdiobb_ops`. It allocates a normal `mii_bus` and pins module ownership through `__module_get/put`.

Risks/study notes: Turnaround handling respects `phy_ignore_ta_mask`, which is important for broken PHYs. Timing is hard-coded with nanodelays; portability depends on callers providing sane GPIO ops. This is the core abstraction behind `mdio-gpio.c`.
