# Research: sources/bpf-next/arch/loongarch/mm/Makefile

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/Makefile`
- Purpose: build manifest for LoongArch MM implementation files.
- Important configuration: always builds init/cache/TLB/fault/page-table/ioremap/pageattr pieces; `CONFIG_HIGHMEM`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_KASAN` gate extra support; `KASAN_SANITIZE_kasan_init.o := n` disables compiler sanitization for early KASAN setup.
- Integration: ties the architecture MM implementation into the generic kernel MM build.
- Risks/study notes: early-boot and self-hosting memory code often needs sanitizer/instrumentation exceptions like the KASAN file here.
