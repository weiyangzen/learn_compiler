# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_sriov_pf_service_kunit.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_sriov_pf_service_kunit.c`
- Purpose: fake-PF tests for VF/PF service version negotiation.
- Important symbols: `xe_sriov_pf_service_init()`, `pf_negotiate_version()`, and base/latest version assertions.
- Dependencies: fake PF device, SR-IOV init, handshake constants like `VF2PF_HANDSHAKE_MAJOR_ANY`.
- Integration role: validates negotiated ABI-version selection rules around “any”, older/newer minor, and previous/next major cases.
- Risks: tests assume version space is simple; code already has `FIXME` branches for multi-major-version cases.
- Study notes: useful as executable documentation for PF-side version fallback policy.
