# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pagefault.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pagefault.c`
Purpose: translates a GuC G2H page-fault descriptor into the generic Xe page-fault layer format and provides the GuC-specific ack path back to firmware. Important symbols: `guc_ack_fault()` building `XE_GUC_ACTION_PAGE_FAULT_RES_DESC`, `guc_pagefault_ops`, and `xe_guc_pagefault_handler()` parsing `struct xe_guc_pagefault_desc` fields into `struct xe_pagefault`. Dependencies/integration: GuC CT send path, bitfields from `xe_guc_fwif.h`, and the common `xe_pagefault_handler()` consumer. Risks/study notes: the code explicitly relies on enum/value alignment between GuC and `xe_pagefault_types.h` for access/fault semantics; the comment marks this as an implementation shortcut that would need remapping if the generic layer changes.
