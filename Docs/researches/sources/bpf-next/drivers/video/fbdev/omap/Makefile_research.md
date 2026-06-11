# Research: sources/bpf-next/drivers/video/fbdev/omap/Makefile

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/Makefile`
- Purpose: Kbuild wiring for the OMAP1 framebuffer subsystem.
- Important symbols/config: `obj-$(CONFIG_FB_OMAP) += omapfb.o`; unconditional built-in helper under enabled config `obj-y += lcd_dma.o`; core object list `omapfb_main.o lcdc.o`; optional external controller `sossi.o`, `hwa742.o`; board/panel objects `lcd_ams_delta.o`, `lcd_palmte.o`, `lcd_mipid.o`.
- Dependencies: Kconfig symbols decide inclusion; the comment “must be built-in” for `lcd_dma.o` is operationally important.
- Integration role: shows the OMAP driver is split into main driver, LCD controller, DMA support, optional external bus/controller support, and board/panel-specific LCD glue.
- Risks: mixed use of `obj-y` and compound `*-yy`/`*-y$(CONFIG...)` patterns makes built-in behavior non-obvious; `lcd_dma.o` being forced built-in means module/built-in combinations need attention when reasoning about link composition.
- Study notes: `omapfb-objs := $(objs-yy)` means the `omapfb.o` composite contains only the `objs-yy` set, while panel objects are added separately via `obj-$(CONFIG_FB_OMAP) += $(lcds-yy)`.
