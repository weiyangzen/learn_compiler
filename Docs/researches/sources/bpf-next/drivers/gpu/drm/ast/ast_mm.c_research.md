# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_mm.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_mm.c`
- Purpose: discovers usable VRAM size and maps framebuffer memory with write-combining.
- Important symbols: `ast_get_vram_size()` reads indexed registers `0xaa` and `0x99`; `ast_mm_init()` reserves WC memtype, maps BAR0, and stores `vram`, `vram_base`, `vram_size`.
- Dependencies/integration: used early by every generation-specific device-create path before mode setup; later plane code uses the mapped VRAM directly.
- Risks/study notes: reserved-video-memory subtraction is based on scratch bits, so cursor/firmware buffer consumers depend on this being correct. The memtype reservation is best-effort and non-fatal, so performance may vary by platform.
