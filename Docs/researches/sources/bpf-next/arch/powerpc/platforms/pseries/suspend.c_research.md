# Research: sources/bpf-next/arch/powerpc/platforms/pseries/suspend.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/suspend.c`
- Purpose: exposes partition hibernation/suspend-to-memory control for LPARs through a `power/hibernate` sysfs node and suspend ops.
- Key symbols/config: userspace writes a stream ID, `pseries_suspend_begin()` polls `H_VASI_STATE` until the partition is in `H_VASI_SUSPENDING`, then `pm_suspend(PM_SUSPEND_MEM)` triggers `rtas_ibm_suspend_me()` through `pseries_suspend_enter()`. Read side reports that the kernel handles DT updates after resume.
- Dependencies/integration/risk: depends on `FW_FEATURE_LPAR`, the power subsystem registration helpers, RTAS suspend call, and `post_mobility_fixup()`. Study point: the user ABI is privileged and string-to-hex parsed, with simple 1-second retry polling on `-EAGAIN`.
