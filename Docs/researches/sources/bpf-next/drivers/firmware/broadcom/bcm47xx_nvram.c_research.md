# Research: sources/bpf-next/drivers/firmware/broadcom/bcm47xx_nvram.c

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/broadcom/bcm47xx_nvram.c`
- Purpose: early and late access layer for Broadcom router flash NVRAM, exposing key/value lookup, GPIO alias lookup, and raw-content export.
- Important symbols: `struct nvram_header`, global buffer/state `nvram_buf` and `nvram_len`, discovery path `bcm47xx_nvram_find_and_copy()`, initializers `bcm47xx_nvram_init_from_iomem()` / `bcm47xx_nvram_init_from_mem()`, and exported readers `bcm47xx_nvram_getenv()`, `bcm47xx_nvram_gpio_pin()`, `bcm47xx_nvram_get_contents()`.
- Dependencies/integration: uses raw I/O mapping for early boot and optionally MTD partition `"nvram"` later; other Broadcom code, especially SPROM fallback logic, consumes the exported APIs.
- Risks/study notes: this is a global singleton with no locking or reset path; validity checks rely on magic and length but not CRC; flash scanning is heuristic (end-of-flash sizes plus 4 KB/1 KB fallbacks); copies are truncated to `NVRAM_SPACE`, so oversized images are partially preserved with warning only.
