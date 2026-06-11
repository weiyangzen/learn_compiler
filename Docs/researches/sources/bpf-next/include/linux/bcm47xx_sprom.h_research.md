# Research: sources/bpf-next/include/linux/bcm47xx_sprom.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcm47xx_sprom.h`
- Purpose: BCM47xx SPROM helper API with optional fallback registration.
- Important symbols: `bcm47xx_fill_sprom()` populates an `ssb_sprom`; `bcm47xx_sprom_register_fallbacks()` installs fallback handlers; config-disabled stubs no-op or return `-ENOTSUPP`.
- Dependencies: Broadcom SSB SPROM type is forward-declared.
- Integration role: board/platform code can synthesize SPROM data for devices when direct hardware SPROM access is absent or incomplete.
- Risks: because the stub path silently does nothing for `fill_sprom`, consumers must know whether they require actual population or are tolerant of empty defaults.
- Study notes: the `prefix` and `fallback` arguments suggest NVRAM-derived or board-specific keyed population, but behavior is not visible here.
