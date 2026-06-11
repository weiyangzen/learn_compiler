# Research: sources/bpf-next/arch/nios2/Kconfig

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/Kconfig`
- Purpose/integration: main Nios II architecture Kconfig, defining core selects, MMU/boot/cmdline options, and advanced region-base overrides.
- Key symbols/deps: base `NIOS2` selects many generic facilities, fixed `NR_CPUS=1`, `NIOS2_ALIGNMENT_TRAP`, boot command-line controls (`CMDLINE_*`, `NIOS2_PASS_CMDLINE`, `NIOS2_CMDLINE_IGNORE_DTB`), link offset `NIOS2_BOOT_LINK_OFFSET`, and optional custom virtual-region bases.
- Study notes: this arch is explicitly non-SMP here. Region-base knobs shape the virtual mapping model used by low-level headers and boot code.
