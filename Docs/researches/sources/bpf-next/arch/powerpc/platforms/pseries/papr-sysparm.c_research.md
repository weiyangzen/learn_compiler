# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-sysparm.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-sysparm.c`
- Purpose: exposes PAPR system-parameter get/set support via in-kernel helpers `papr_sysparm_get()` / `papr_sysparm_set()` and a misc device `/dev/papr-sysparm` with `PAPR_SYSPARM_IOC_GET` / `PAPR_SYSPARM_IOC_SET`.
- Key symbols/config: `struct papr_sysparm_buf` length is stored big-endian; `papr_sysparm_buf_can_submit()` rejects oversize payloads before RTAS; `papr_sysparm_buf_clamp_length()` sanitizes firmware-returned lengths before copying back to callers.
- Dependencies/integration/risk: depends on RTAS tokens, `rtas_work_area_alloc()`, and uaccess helpers; init only registers if `RTAS_FN_IBM_GET_SYSTEM_PARAMETER` exists. User ABI is `struct papr_sysparm_io_block`; notable behavior is that GET copies a full `PAPR_SYSPARM_MAX_OUTPUT` buffer back to userspace regardless of returned length, and RTAS status codes are translated to Linux errno.
