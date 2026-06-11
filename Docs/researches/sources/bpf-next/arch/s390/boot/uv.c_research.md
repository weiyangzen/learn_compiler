# Research: sources/bpf-next/arch/s390/boot/uv.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/uv.c`
- Purpose: early Ultravisor/protected-virtualization discovery and sanitization.
- Important symbols: preserved bootdata `prot_virt_guest`, `prot_virt_host`, `uv_info`; `uv_query_info()` issues `UVC_CMD_QUI`, copies capability fields into `uv_info`, and marks guest mode if shared-access calls exist; `adjust_to_uv_max()` caps address limits by `uv_info.max_sec_stor_addr`; `sanitize_prot_virt_host()` disables host mode unless all prerequisites hold.
- Dependencies/integration: used by `startup.c` when choosing address-space limits and feature policy; relies on facility 158, `uv_call()`, `oldmem_data`, IPL dump state, and KVM config.
- Risks/study notes: query accepts `UVC_RC_MORE_DATA` and ignores unknown extra payload, so consumers only see the subset copied here.
