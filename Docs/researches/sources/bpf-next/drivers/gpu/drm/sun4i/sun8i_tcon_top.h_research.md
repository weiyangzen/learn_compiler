# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_tcon_top.h

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_tcon_top.h`
Purpose: register map and shared state for the sun8i TCON TOP driver.

- Important symbols: register offsets/masks for port select and gate/source control, `CLK_NUM` fixed at 3, `struct sun8i_tcon_top` holding bus clock, reset, register base, onecell clock data, and spinlock.
- Dependencies: clk provider framework, reset API, spinlocks, MMIO types.
- Integration role: consumed by `sun8i_tcon_top.c` and potentially other sun4i DRM code through exported helper declarations and OF match table declaration.
- Risks/study notes: `CLK_NUM` stays 3 even when some clocks are absent, so callers rely on `ERR_PTR`/NULL handling rather than dynamic sizing; register field definitions are ABI-relevant because all routing helpers use them directly.
