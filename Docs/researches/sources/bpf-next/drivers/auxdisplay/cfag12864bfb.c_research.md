# Research: sources/bpf-next/drivers/auxdisplay/cfag12864bfb.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/cfag12864bfb.c`
Purpose: exposes the CFAG12864B shared bitmap as a Linux framebuffer device. Key configuration is the fixed/variable fb metadata (`1bpp`, `FB_VISUAL_MONO10`, geometry from `CFAG12864B_*`) and `fb_mmap()` mapping the underlying page with `vm_map_pages_zero()`.

Dependencies/integration: hard depends on `cfag12864b` being initialized and successfully enabled, then self-registers as a synthetic platform driver/device pair. Risks/study notes: `cfag12864b_enable()` is used as an ownership gate, so only one refresher client is intended; probe returns `-EINVAL` by default on many failures, which can hide the specific cause.
