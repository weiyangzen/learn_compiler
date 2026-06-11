# Research: sources/bpf-next/drivers/mtd/chips/Makefile

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/mtd/chips/Makefile`
Purpose: build manifest for chip-level MTD drivers and probe helpers.

Important symbols/configuration: unconditional `chipreg.o` under `CONFIG_MTD`; `cfi_probe.o`, `cfi_util.o`, `gen_probe.o`, `jedec_probe.o` are split helper/probe layers; command-set implementations map to `CONFIG_MTD_CFI_STAA`, `CONFIG_MTD_CFI_AMDSTD`, `CONFIG_MTD_CFI_INTELEXT`; simple memory mappings are `map_ram.o`, `map_rom.o`, `map_absent.o`.

Dependencies: consumes the symbols declared in `drivers/mtd/chips/Kconfig`.

Integration role: this is the immediate build bridge from chip-driver Kconfig options to the command-set source files like `cfi_cmdset_0001.c` and `cfi_cmdset_0002.c`.

Risks: none beyond normal Kbuild coupling, but it shows that probe/generic infrastructure and command-set logic are intentionally separated.

Study notes: pair this with the top-level MTD Makefile to see that chip drivers are a subcomponent beneath the generic MTD core, not standalone modules.
