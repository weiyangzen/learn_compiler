# Research: sources/bpf-next/drivers/platform/x86/dell/Makefile

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/Makefile`
- Purpose: build graph for Dell platform/x86 objects.
- Important composition:
  - `alienware-wmi.o` is a composite object from `alienware-wmi-base.o` plus optional `legacy` and `wmax` pieces.
  - `dell-smbios.o` similarly composes `dell-smbios-base.o` with optional WMI and SMM backends.
  - `dell-wmi.o` composes `dell-wmi-base.o` plus optional privacy support.
  - `dell-wmi-sysman/` is a subdirectory build, unlike the flat `.o` targets.
- Integration role: mirrors the Kconfig split between frontends and transport backends; especially important for understanding symbol providers in `alienware-wmi.h` and `dell-smbios.h`.
- Risks:
  - Build-time feature slicing changes which stubbed helpers are active in headers.
  - `DELL_SMO8800` pulls in both `dell-smo8800.o` and `dell-lis3lv02d.o`, so freefall and accelerometer-instantiation behavior travel together.
- Study notes: useful for determining which source files can legally reference each other’s non-static symbols.
