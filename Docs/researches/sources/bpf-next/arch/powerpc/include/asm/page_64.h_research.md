# Research: sources/bpf-next/arch/powerpc/include/asm/page_64.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/page_64.h`
- Purpose: PPC64 page constants, segment-ID helpers, and optimized page clearing.
- Important symbols/config: fixed `HW_PAGE_SHIFT=12`, `PAGE_FACTOR`, segment constants (`SID_SHIFT`, `GET_ESID`, 1T variants), `clear_page()` implementation, and stack/data default VMA flags.
- Dependencies/integration: used by PPC64 memory-management, firmware-facing 4K-page concepts, and segment-based MMU code.
- Risks/study notes: Linux page size may be 64K while hardware/shared interfaces remain 4K; code reading this header must distinguish software and hardware page notions.
