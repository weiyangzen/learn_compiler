# Research: sources/bpf-next/sound/soc/pxa/mmp-sspa.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/pxa/mmp-sspa.c`
Purpose: CPU DAI and PCM support for Marvell MMP SSPA audio ports. Important symbols: `struct sspa_priv` caches tx/rx bases, DMA descriptors, clocks, and latched format state; DAI ops program clocking, format, sample geometry, and trigger sequencing, with the hardware quirk that RX must be enabled even for playback; component ops provide custom `mmap`, runtime open/close register programming, and PM runtime integration. Dependencies: `mmp-sspa.h` register macros, DMAengine PCM, clock framework, runtime PM, and ASoC component/DAI infrastructure. Integration role: standalone platform driver for `"marvell,mmp-sspa"` or legacy non-DT probing, registering both PCM and DAI in one module. Risks/study notes: behavior diverges between OF and non-OF paths, including clock management and IO mapping; playback/capture asymmetry and RX-always-on sequencing are hardware-specific pitfalls.
