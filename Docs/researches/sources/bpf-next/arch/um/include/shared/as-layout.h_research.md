# Research: sources/bpf-next/arch/um/include/shared/as-layout.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/as-layout.h`
- Purpose: shared address-space layout contract between kernel and UML host-side code.
- Important symbols: stub section addresses/sizes, globals like `physmem_size`, `high_physmem`, `uml_physmem`, `uml_reserved`, `stub_start`, and exported entry/setup functions.
- Dependencies/integration: used by memory setup, linker scripts, VFIO/vhost-user DMA mapping, and syscall stub management.
- Risks/study notes: these globals are part of the core UML memory ABI; many subsystems assume the reserved/binary-backed prefix semantics described elsewhere.
