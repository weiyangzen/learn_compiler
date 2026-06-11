# Research: sources/bpf-next/drivers/dma/idxd/Makefile

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/Makefile`
Build composition for the Intel IDXD subsystem. It sets a default symbol namespace (`IDXD`) and splits the feature set into the main `idxd.o` aggregate, bus support, and compatibility glue, with optional `perfmon.o`. Integration role is important because many internal symbols are exported namespace-qualified across multiple subdrivers (`idxd`, `dmaengine`, `user`, compat). Risk is low; the main note is that core behavior is spread across many compilation units.
