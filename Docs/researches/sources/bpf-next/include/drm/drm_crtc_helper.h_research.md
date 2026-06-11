# Research: sources/bpf-next/include/drm/drm_crtc_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_crtc_helper.h`
Declares mid-layer helper entry points for non-core CRTC operations: set-config, set-mode, atomic check, DPMS, resume/disable helpers, and simple “in use” predicates for CRTCs and encoders. It depends only on forward declarations plus KMS core types, reflecting that this is an integration shim rather than a state-definition header. Its role is to give drivers shared legacy/transition logic without redefining object layout. Risk is mostly semantic: these helpers sit on the boundary between legacy modesetting and atomic helpers, so misuse can hide policy in helper code rather than driver-specific checks.
