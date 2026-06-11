# Research: sources/bpf-next/arch/mips/sgi-ip27/Kconfig

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/Kconfig`
- Purpose: configuration surface for SGI IP27 node-addressing mode and mapped/replicated kernel text.
- Key symbols/configuration: choice between `SGI_SN_M_MODE` and `SGI_SN_N_MODE`; `MAPPED_KERNEL`; `REPLICATE_KTEXT` selecting `MAPPED_KERNEL`.
- Dependencies/integration: these options are consumed by IP27 init/memory/replication code, especially mode validation and kernel text replication.
- Risks/study notes: M/N mode is a build-time contract with hardware configuration; the runtime code later panics if the kernel was built for the wrong mode.
