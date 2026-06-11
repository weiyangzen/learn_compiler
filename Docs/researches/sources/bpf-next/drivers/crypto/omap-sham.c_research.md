# Research: sources/bpf-next/drivers/crypto/omap-sham.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/omap-sham.c`
- Purpose: large OMAP SHA/MD5/HMAC driver supporting OMAP2/4/5 variants, DMA or CPU feed paths, partial-state import/export, and crypto-engine request handling.
- Important symbols/configuration: extensive register/mode definitions, device/context flags (`FLAGS_FINAL`, `FLAGS_DMA_ACTIVE`, `FLAGS_HMAC`, mode bits shifted by `FLAGS_MODE_SHIFT`), per-SoC `omap_sham_pdata` function tables, and algorithm arrays for SHA1/MD5, SHA224/256, SHA384/512 plus HMAC forms.
- Main flow: `omap_sham_init()` selects algorithm mode and HMAC setup, `omap_sham_prepare_request()` stages buffered bytes and aligned SGs, `omap_sham_update_req()` chooses CPU vs DMA, interrupts/workqueue drive completion, and `omap_sham_finish_req()` either re-enqueues huge requests or finalizes digest/HMAC.
- Dependencies: crypto engine ahash API, shash fallback providers, DMAengine, PM runtime, DT/IRQ/resource handling, sysfs attributes for `fallback` and `queue_len`.
- Integration role: asynchronous ahash provider with software fallback for small/final/HMAC-limited cases and variant-specific register programming through pdata callbacks.
- Risks/study notes: very stateful code path with many flag transitions; huge-request handling re-enqueues the same request and must preserve digest state correctly; HMAC behavior differs based on `FLAGS_AUTO_XOR`, so SoC capability materially changes software/hardware division.
