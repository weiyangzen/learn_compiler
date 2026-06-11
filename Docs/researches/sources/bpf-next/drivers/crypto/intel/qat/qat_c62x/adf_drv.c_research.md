# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_drv.c`
c62x PF probe/remove path, structurally the same as c3xxx with one notable difference: BAR storage index starts at 1 when a fuse flag is set, reflecting alternative hardware BAR presentation. It allocates node-local objects, registers with devmgr, reads fuse/strap config, enables PCI and DMA, requests regions, maps BARs, saves state, initializes debugfs, and starts the device. Dependencies are c62x hw data and generic QAT PF services. Risks: the conditional BAR index offset is subtle and easy to break during refactors; cleanup remains manual and multi-stage.
