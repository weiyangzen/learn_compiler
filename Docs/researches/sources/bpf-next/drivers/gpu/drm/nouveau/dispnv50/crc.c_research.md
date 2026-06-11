# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc.c`
- Purpose: generic CRC capture framework for heads under `CONFIG_DEBUG_FS`: source parsing, atomic state transitions, vblank-time data harvesting, notifier-context flipping, debugfs tuning, and memory/context allocation.
- Important symbols/config: `nv50_crc_sources[]`; `nv50_crc_atomic_*` helpers coordinate stop/init/release/start across atomic commits; `nv50_crc_set_source()` allocates two notifier contexts and commits source changes; `flip_threshold` is user-tunable via debugfs but capped by backend defaults. Dependencies span DRM atomic/vblank/debugfs, `core->func->crc`, connector/output typing, MMU/mem allocation, and hardcoded object handles from `handles.h`. Risk/study note: locking is subtle (`disp->mutex`, `crc->lock`, modeset locks, vblank work); comments document unavoidable one-frame loss during context flips.
