# Research: sources/bpf-next/drivers/char/hw_random/Makefile

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/Makefile`
- Purpose: Build manifest wiring `CONFIG_HW_RANDOM*` symbols to object files.
- Important symbols/configuration: `rng-core-y := core.o`; most drivers are single-object; exceptions include `n2-rng-y := n2-drv.o n2-asm.o` and `CONFIG_HW_RANDOM_CAVIUM` building both PF and VF objects.
- Dependencies: Kbuild object composition and the Kconfig symbols from the sibling `Kconfig`.
- Integration role: Converts configuration choices into actual linked modules/built-ins.
- Risks: Multi-object mappings imply cross-file ABI coupling (`n2-*`, Cavium PF/VF); module names differ from file basenames in some cases (`mpfs-rng.o`, `jh7110-trng.o`).
- Study notes: This is the quickest inventory of which source files participate in the RNG subsystem and which ones are composite.
