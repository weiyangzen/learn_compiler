# Research: sources/bpf-next/drivers/media/pci/intel/ivsc/Makefile

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ivsc/Makefile`
- Purpose: ties `CONFIG_INTEL_VSC` to two loadable modules.
- Key symbols/config: `ivsc-csi.o` is built from `mei_csi.o`; `ivsc-ace.o` is built from `mei_ace.o`.
- Dependencies/integration/risks: module split matches the Kconfig help text and the runtime ownership/routing split in code; no extra objects are linked, so all behavior lives in the two MEI client sources.
