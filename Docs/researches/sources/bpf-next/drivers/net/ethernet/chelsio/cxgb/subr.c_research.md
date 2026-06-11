# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/subr.c

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/subr.c`
- Purpose: T1 shared hardware support layer for TPI register access, MDIO access through Elmer0, board identification, VPD/EEPROM reads, link bring-up, interrupt routing, and module initialization/teardown.
- Important symbols/configuration: `t1_wait_op_done()` is the generic poll-with-timeout primitive; `__t1_tpi_read/write` and locked wrappers serialize TPI accesses with `adapter->tpi_lock`; `mi1_mdio_ops` vs `mi1_mdio_ext_ops` split clause 22 and clause 45 style MDIO access; `t1_board[]` is the board capability table; `t1_pci_tbl[]` maps PCI IDs to board table indices.
- Dependencies: `common.h`, `elmer0.h`, `regs.h`, `gmac.h`, `cphy.h`, `sge.h`, `tp.h`, `espi.h`; uses PCI config space, MMIO, per-port `mac`/`phy` ops, and board-specific register constants.
- Integration role: this is the glue that connects low-level hardware blocks into a coherent adapter instance. `t1_init_sw_modules()` constructs SGE/ESPI/TP, resets board-side MAC/PHY, instantiates per-port MAC/PHY objects, loads MAC addresses, initializes link config, and clears interrupts. `t1_interrupts_enable/disable/clear()` coordinate all sub-blocks.
- Risks: many flows assume synchronous MMIO side effects and fixed delays (`udelay`, `msleep`); TPI/MDIO helpers often ignore return values from lower-level operations after issuing them; board-specific switch logic is compile-time gated and easy to regress if board tables and interrupt cases diverge.
- Study notes: `t1_link_start()` is the key policy function for requested/autonegotiated link settings; `asic_slow_intr()` shows the split between fast IRQ masking/ack and deferred threaded handling for external interrupts; VPD MAC assignment increments only the last byte from `mac_base_address`, so multi-port assumptions are minimal and explicit.
