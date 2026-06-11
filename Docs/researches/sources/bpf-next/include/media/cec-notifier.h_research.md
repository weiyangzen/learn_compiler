# Research: sources/bpf-next/include/media/cec-notifier.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/cec-notifier.h`
Purpose: notifier API linking HDMI/EDID physical-address changes to CEC adapters. Important symbols: register/unregister pairs for connector-based and adapter-based notifiers, `cec_notifier_set_phys_addr*`, `cec_notifier_parse_hdmi_phandle`, and helper `cec_notifier_phys_addr_invalidate`. Dependencies: conditional on `CONFIG_CEC_CORE` and `CONFIG_CEC_NOTIFIER`; uses `struct device`, `struct edid`, `struct cec_adapter`, and connector info from `media/cec.h`. Risks/study notes: disabled-config stubs intentionally return sentinel non-NULL pointers (`0xdeadfeed`) for “success”, so code must treat them opaquely and never dereference outside the real implementation path.
