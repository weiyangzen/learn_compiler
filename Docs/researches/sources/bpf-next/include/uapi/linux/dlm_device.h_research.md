# Research: sources/bpf-next/include/uapi/linux/dlm_device.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/dlm_device.h`
Purpose: char-device ABI for issuing DLM operations directly rather than through a library. Important symbols: version constants, `DLM_USER_LVB_LEN`, request structs `dlm_lock_params`, `dlm_lspace_params`, `dlm_purge_params`, wrapper `dlm_write_request`, result structs `dlm_device_version` and `dlm_lock_result`, command constants `DLM_USER_*`, and lockspace flags `DLM_USER_LSFLG_*`. Dependencies/integration: builds on `linux/dlm.h`; write requests carry user callback pointers and `dlm_lksb` pointers, while reads return completion metadata for the library/runtime to dispatch. Risks/study notes: this ABI is pointer-heavy and explicitly library-oriented, so 32/64-bit compatibility (`is64bit`) matters; flexible-array names and optional LVB offsets require careful sizing and bounds handling.
