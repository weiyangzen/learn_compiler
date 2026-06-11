# Research: sources/bpf-next/arch/powerpc/platforms/8xx/micropatch.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/micropatch.c`
- Purpose/role: installs Motorola-supplied CPM microcode patches selected by Kconfig, and adjusts CPM parameter RAM bases to match the patch.
- Key symbols/deps: `patch_params`, patch arrays `patch_2000/2f00/2e00`, `cpm_load_patch()`, per-config relocation of IIC/SPI/SMC parameter RAM.
- Risks/study notes: ABI-relevant low-level firmware data; the chosen Kconfig patch changes CPM internal layout and can affect drivers expecting default parameter RAM locations.
