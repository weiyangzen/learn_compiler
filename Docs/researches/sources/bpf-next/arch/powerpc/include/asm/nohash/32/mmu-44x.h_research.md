# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/32/mmu-44x.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/mmu-44x.h`
- Purpose: constants and context types for 44x/47x software-loaded TLB MMU.
- Important symbols/config: large sets of TLB field masks (`PPC44x_TLB_*`, `PPC47x_TLB*`), `mm_context_t`, early-debug TLB reservations, page-size selection macros, and patch-site externs.
- Dependencies/integration: tied to Kconfig page-size options and low-level TLB miss code via patch symbols; included through `asm/nohash/mmu.h`.
- Risks/study notes: this header is half architectural ABI and half build-time layout control; page-size branches define `mmu_virtual_psize`, so many later headers inherit behavior from these compile-time selections.
