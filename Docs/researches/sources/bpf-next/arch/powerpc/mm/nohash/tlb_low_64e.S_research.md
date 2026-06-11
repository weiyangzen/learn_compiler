# Research: sources/bpf-next/arch/powerpc/mm/nohash/tlb_low_64e.S

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb_low_64e.S`
Large Book3E 64-bit TLB miss handler assembly for bolted-linear and e6500 HW-tablewalk modes. The bolted handlers (`data_tlb_miss_bolted`, `instruction_tlb_miss_bolted`) do manual multi-level page walks and synthesize MAS entries; the e6500 handlers manage indirect TLB1 entries with optional SMT locking and erratum workarounds; helper paths handle virtual page table misses and linear-map misses.

Dependencies include PACA layout, exception frame offsets, MAS SPR semantics, KVM hooks, KUAP checks, and globals like `linear_map_top`. Integration role is performance-critical runtime MMU fault handling after `tlb_64e.c` configures global mode and exception patches. Risks are obvious: highly stateful register/MAS manipulation, nested-fault sensitivity, hardware errata sections, and separate control flow for hugepages versus base pages.
