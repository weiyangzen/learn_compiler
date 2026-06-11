# Research: sources/bpf-next/drivers/pinctrl/nuvoton/Makefile

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/Makefile`
- Build glue for Nuvoton pinctrl drivers. Each config symbol maps directly to one object: `pinctrl-wpcm450.o`, `pinctrl-npcm7xx.o`, `pinctrl-npcm8xx.o`, `pinctrl-ma35.o`, and `pinctrl-ma35d1.o`.
- The MA35 split is important: `CONFIG_PINCTRL_MA35` builds the common core, while `CONFIG_PINCTRL_MA35D1` builds the SoC-specific frontend. Kconfig ensures the shared object is selected when the MA35D1 driver is enabled.
- Integration role is standard kbuild composition; there is no generated code or conditional subdir logic here.
- Risk is mainly configuration coupling: if Kconfig selection changed, it would be easy to build only the common MA35 object or only the frontend incorrectly. In the current file, that dependency is delegated to Kconfig rather than enforced here.
