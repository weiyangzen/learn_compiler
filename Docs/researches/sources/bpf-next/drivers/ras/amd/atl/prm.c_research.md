# Research: sources/bpf-next/drivers/ras/amd/atl/prm.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/prm.c`
- Purpose: minimal PRM plumbing for normalized-address to system-address translation via ACPI Platform Runtime Mechanism handlers.
- Important symbols: packed `struct norm_to_sys_param_buf` matches the firmware ABI; `prm_umc_norm_to_sys_addr()` fills it and calls `acpi_call_prm_handler(norm_to_sys_guid, &p_buf)`.
- Dependencies: `internal.h` for `norm_to_sys_guid`; `<linux/prmt.h>` for PRM support; kernel ACPI PRM runtime.
- Integration role: `umc.c` tries this path first in `convert_umc_mca_addr_to_sys_addr()`, and `system.c` can force PRM-only mode on newer platforms.
- Risks: return type is `unsigned long`, but failures return negative errno values encoded in the same type; callers must use `IS_ERR_VALUE()`. The out-buffer pointer is a live kernel pointer passed to firmware-facing infrastructure, so ABI layout must remain exact.
- Study notes: this file is intentionally tiny because the policy decision of when PRM is required lives in `system.c`, not here.
