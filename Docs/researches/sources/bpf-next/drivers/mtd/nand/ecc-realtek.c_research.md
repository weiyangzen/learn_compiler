# Research: sources/bpf-next/drivers/mtd/nand/ecc-realtek.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/ecc-realtek.c`
- Purpose: Realtek RTL93xx hardware ECC engine exposed as an external on-host NAND ECC engine.
- Important symbols/config: the driver hardcodes two BCH modes (`RTL_ECC_BCH6`, `RTL_ECC_BCH12`) but `rtl_ecc_check_support()` currently only accepts user config `algo=bch`, `strength=6`, `placement=oob`, `step_size=512`, page size `2048`, and OOB size `>=64`. Custom OOB layout reserves BBM bytes inside the first 6-byte free chunk. The engine exchanges a fixed DMA buffer containing 512-byte data plus free/parity bytes.
- Dependencies/integration: platform MMIO via regmap and a preallocated noncoherent DMA buffer. Registered through `nand_ecc_register_on_host_hw_engine()`.
- Risks: support is intentionally narrow; many geometries and even BCH12 are compiled in conceptually but rejected by the runtime capability check. The engine uses active polling rather than interrupts, which is simpler but can affect latency/CPU cost.
- Study notes: decode fallback to `nand_check_erased_ecc_chunk()` is important because erased blocks can look like ECC failures even though they are valid empty data.
