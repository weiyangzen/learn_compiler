# Research: sources/bpf-next/drivers/s390/char/zcore.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/zcore.c`
- Purpose: dump-time helper exposing HSA-backed memory/register access and re-IPL control for s390 dump kernels through debugfs.
- Important symbols/config: `memcpy_hsa_iter()` / `memcpy_hsa_kernel()` for HSA access, `zcore_reipl_init()` to recover and checksum the IPL parameter block, debugfs files `zcore/reipl` and `zcore/hsa`, and panic/reboot notifiers that release HSA.
- Dependencies/integration/risks/study notes: depends on SCLP SDIAS, dump IPL state, `diag308`, `os_info`, and lowcore/HSA layouts; this code only activates in dump environments and bails if `oldmem` is already active. Risks are immediate reboot side effects from writing `reipl`, shared single-page HSA staging via a global mutex, and careful checksum/address validation across HSA vs real memory.
