# Research: sources/bpf-next/drivers/xen/features.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/features.c`
Purpose: populate the guest-visible Xen feature bitmap and enforce a few minimum PV capabilities.

Important symbols/configuration:
- Global `u8 xen_features[]` stores `XENFEAT_NR_SUBMAPS * 32` bits and is exported.
- `xen_setup_features()` loops over `XENVER_get_features` submaps and marks each bit.
- `chk_required_feature()` panics if mandatory PV features are absent.

Dependencies:
- Hypercall `HYPERVISOR_xen_version(XENVER_get_features, ...)`.
- Xen mode helpers like `xen_pv_domain()` and feature-test macro `xen_feature()`.

Integration role:
- Feeds the rest of the Xen subsystem with cached feature availability.
- Early boot validation for PV guests.

Risks:
- Missing required PV features causes `panic()`, so this is a hard compatibility gate.
- Partial submap fetch stops at first failure; later bits remain default-zero.

Study notes:
- Very small file; the main value is knowing `xen_features` is a cached bitmap, not an on-demand hypercall path.
