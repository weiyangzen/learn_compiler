# Research: sources/bpf-next/net/rfkill/Makefile

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rfkill/Makefile`
- Purpose: build composition for RFKill.
- Important symbols/configuration: `rfkill-y += core.o`; conditional `input.o` on `CONFIG_RFKILL_INPUT`; `obj-$(CONFIG_RFKILL) += rfkill.o`; separate `rfkill-gpio.o` module/object on `CONFIG_RFKILL_GPIO`.
- Dependencies: mirrors Kconfig feature toggles exactly.
- Integration role: creates the aggregated `rfkill` object and optional GPIO driver.
- Risks: none beyond standard Kbuild coupling.
- Study notes: `rfkill-gpio` can be built independently of `rfkill` being built-in vs module, as long as config permits.
