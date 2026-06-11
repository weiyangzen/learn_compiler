# Research: sources/bpf-next/drivers/pinctrl/intel/Makefile

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/Makefile`
- Purpose: Build wiring from Kconfig symbols to Intel pinctrl object files.
- Important symbols/config: `obj-$(CONFIG_PINCTRL_INTEL) += pinctrl-intel.o` builds the shared core; each platform symbol adds its corresponding SoC file, e.g. `pinctrl-alderlake.o`, `pinctrl-broxton.o`, `pinctrl-cannonlake.o`.
- Dependencies/integration: directly mirrors `Kconfig`; Tangier/Merrifield/Moorefield objects appear here even though their config source is delegated to `Kconfig.tng`.
- Risks/study notes: this file is the authoritative link graph for the Intel subset shown here; mismatches between `Kconfig` and `Makefile` would manifest as unresolved platform symbols or dead config options.
