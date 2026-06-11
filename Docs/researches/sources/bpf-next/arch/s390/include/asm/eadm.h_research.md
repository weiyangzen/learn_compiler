# Research: sources/bpf-next/arch/s390/include/asm/eadm.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/eadm.h`
Purpose/role: defines EADM/SCM hardware blocks (`arqb`, `arsb`, `msb`, `aidaw`, `aob`) plus the Linux-facing `scm_device` / `scm_driver` API. It also declares `eadm_start_aob()` and `scm_irq_handler()`.

Dependencies/integration: ties block/storage operations to DMA64-based hardware descriptors and Linux device/blk status handling. Risks/study notes: all command/status blocks are packed and aligned to hardware requirements, and the `aob` packs a large fixed `msb` array into a page-aligned request object.
