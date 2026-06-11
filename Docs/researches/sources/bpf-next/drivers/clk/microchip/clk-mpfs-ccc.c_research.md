# Research: sources/bpf-next/drivers/clk/microchip/clk-mpfs-ccc.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/microchip/clk-mpfs-ccc.c`
- Purpose/integration: Driver for the PolarFire SoC Clock Conditioning Circuitry (`microchip,mpfs-ccc`), registering two CCC PLLs and four post-divided outputs per PLL as a clock provider using `devm_of_clk_add_hw_provider()`.
- Important details/risks: PLLs are modeled with custom recalc/get_parent ops over relaxed MMIO reads, while outputs are standard `clk_divider` instances protected by `mpfs_ccc_lock`. `mpfs_ccc_register_outputs()` packs output clocks into `hw_data.hws` using ID arithmetic (`id - 2`); the comment already warns that sparse IDs or future DLL additions could break this assumption, making ID layout the key study risk.
