# Research: sources/bpf-next/include/linux/bcm47xx_nvram.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcm47xx_nvram.h`
- Purpose: Broadcom BCM47xx NVRAM access API with config-gated stubs.
- Important symbols: init-from-I/O-memory or raw memory routines, getenv lookup, GPIO-pin lookup, full-contents extraction and release helper.
- Dependencies: errno/types/vmalloc.
- Integration role: platform code and board-support drivers use it to obtain persisted board/configuration parameters from BCM47xx NVRAM.
- Risks: when `CONFIG_BCM47XX_NVRAM` is off, the API mostly degrades to `-ENOTSUPP` or `NULL`, so callers must handle that path. Ownership of full contents is explicit: release with `bcm47xx_nvram_release_contents()` which `vfree`s.
- Study notes: this is an interface header only; the notable design choice is the stubbed-out compatibility surface rather than `#ifdef` at call sites.
