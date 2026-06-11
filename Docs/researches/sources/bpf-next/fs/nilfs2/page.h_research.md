# Research: sources/bpf-next/fs/nilfs2/page.h

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/page.h`
- Purpose: header for NILFS page/buffer extensions and exported helpers.
- Important symbols: extra buffer-head bits `BH_NILFS_Allocated`, `BH_NILFS_Node`, `BH_NILFS_Volatile`, `BH_NILFS_Checked`, `BH_NILFS_Redirected`; `BUFFER_FNS(...)` generates predicates/setters for several of them.
- Exposed API: declares dirty-page copy/restore/clear helpers, buffer grab/copy/forget helpers, and uncommitted-extent discovery.
- Dependencies: standard buffer-head infrastructure plus `nilfs.h`.
- Integration role: provides the shared contract used by segment construction, metadata shadowing, and recovery code.
- Risks/study notes: `NILFS_FOLIO_BUG` is intentionally fatal (`BUG()`), so callers use it only for invariants that indicate severe internal corruption.
