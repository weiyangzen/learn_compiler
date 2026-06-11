# Research: sources/bpf-next/drivers/mtd/nand/raw/denali_pci.c

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/denali_pci.c`
- Purpose: PCI frontend for Denali NAND controllers on Intel platforms, providing BAR mapping, fixed clock assumptions, one synthetic chip spanning all banks, and handoff to the shared Denali core.
- Important symbols/config:
  - PCI IDs distinguish `INTEL_CE4100` and `INTEL_MRST`.
  - Uses a single ECC capability table `denali_pci_ecc_caps` with 512-byte steps and strengths 8/15.
  - `denali_pci_probe()` allocates a `denali_controller`, initializes MMIO regions, calls `denali_init()`, then creates one `denali_chip` with `nsels = denali->nbanks`.
  - `dchip->chip.base.ecc.user_conf.flags |= NAND_ECC_MAXIMIZE_STRENGTH` asks the core to favor strongest supported ECC.
- Dependencies/integration:
  - Uses PCI enable/mastering/region management and the shared `denali_*` core APIs.
  - Frontend hardcodes clock rates (`50 MHz` core, `200 MHz` bus) instead of fetching clocks.
- Risks:
  - CE4100 BAR sizing looks suspicious: `mem_base` comes from BAR0 while `mem_len` is taken from BAR1, which is worth checking carefully.
  - All banks are folded into one logical chip object, so bank uniqueness and timing policy are delegated entirely to the core.
- Study notes: this is the simplest Denali frontend. Read it mainly to see how little the frontend must provide: MMIO bases, IRQ, clocks/caps, and a bank list.
