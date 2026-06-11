# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_debugfs.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_debugfs.c`
- **Purpose:** Adds A5xx-specific debugfs views for CP state and a privileged manual reset path.
- **Important symbols/config:** `pfp_print()`, `me_print()`, `meq_print()`, and `roq_print()` dump indexed hardware state; `a5xx_debugfs_list[]` wires them into DRM debugfs; `reset_set()` tears down cached firmware/BO state, marks `needs_hw_init`, and forces `recover()`.
- **Dependencies/integration:** Uses DRM debugfs helpers, runtime PM, GEM pin/unpin APIs, and internal `a5xx_gpu` firmware BO fields.
- **Risks/study notes:** The reset path intentionally bypasses strong quiescing and acknowledges that resetting an active GPU is destructive; it requires `CAP_SYS_ADMIN` but still mutates live runtime state, so it is strictly a debug/repair hook.
