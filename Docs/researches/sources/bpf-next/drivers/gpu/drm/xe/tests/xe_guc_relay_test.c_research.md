# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_relay_test.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_relay_test.c`
- Purpose: unit tests for SR-IOV GuC relay message validation, transaction building, and loopback behavior for PF and VF paths.
- Important symbols: `relay_test_init()`, `xe_guc_relay_process_guc2pf/vf`, `xe_guc_relay_send_to_vf/pf`, loopback stubs for `xe_guc_ct_send_recv`, test payload/message constants.
- Dependencies: fake PF device, SR-IOV init, static stubs, GuC HXG field definitions from included codebase.
- Integration role: validates framing, length/origin/type checks, relay transaction IDs, VFID propagation, and debug testloop opcodes.
- Risks: tightly coupled to the GuC relay wire format; field-layout changes will break many tests. Some coverage depends on `CONFIG_DRM_XE_DEBUG_SRIOV`.
- Study notes: useful split is “reject malformed transport” vs “successful transaction/loopback behavior”.
