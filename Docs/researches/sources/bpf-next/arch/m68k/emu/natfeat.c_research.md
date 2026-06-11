# Research: sources/bpf-next/arch/m68k/emu/natfeat.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/emu/natfeat.c`
Core ARAnyM Native Features interface. It provides trap-based assembly entry points `nf_get_id_phys`/`nf_call`, safe wrapper `nf_get_id()` that copies names out of vmalloc memory, `nfprint()`, power-off support via `NF_SHUTDOWN`, and `nf_init()` which probes `NF_VERSION`/`NF_NAME` then registers `nf_poweroff`. Integration is the shared substrate used by `nfblock`, `nfcon`, and `nfeth`; risks are raw physical-address calling conventions and tight dependence on emulator-provided feature IDs.
