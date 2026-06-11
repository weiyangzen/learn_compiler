# Research: sources/bpf-next/arch/arc/include/asm/vermagic.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/vermagic.h`
Hardcodes `MODULE_ARCH_VERMAGIC` to `"ARC700"`. Risk: that looks potentially too narrow for ARCv2 builds in this same tree subset, so module-version tagging should be cross-checked.
