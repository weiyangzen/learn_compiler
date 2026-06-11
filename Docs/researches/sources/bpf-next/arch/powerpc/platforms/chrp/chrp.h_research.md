# Research: sources/bpf-next/arch/powerpc/platforms/chrp/chrp.h

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/chrp.h`
Purpose: small declaration header for CHRP platform-local helpers.

Important symbols/configuration: RTC/NVRAM init APIs and `chrp_find_bridges()`.

Dependencies: implicit `struct rtc_time` declarations from included consumers.

Integration role: ties `setup.c`, `time.c`, `nvram.c`, and `pci.c` together without exporting more than needed.

Risks: minimal; header only.

Study notes: use it to identify the platform init surface.
