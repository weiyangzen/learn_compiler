# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.c

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.c`
- Purpose: DCN4.2 HUBBUB implementation. It blends DCN35/401 pieces but restores full A/B/C/D watermark-bank programming and simplifies some behaviors for the new hardware.
- Important symbols/configuration: `DCN42_CRB_SEGMENT_SIZE_KB = 64`; local `hubbub42_program_*_watermarks()` update all four `dcn4x` banks for urgency, stutter, pstate, usr, and Z8; `hubbub42_allow_self_refresh_control()` changes semantics by forcing `ALLOW_SELF_REFRESH_FORCE_ENABLE = !allow`; `hubbub42_program_watermarks()` handles stutter-for-WM-program sequencing, sets arbiter saturation/outstanding/QoS thresholds, and restores SDP control; `hubbub42_set_request_limit()` currently hard-codes `96`; `dcn42_program_arbiter()` intentionally skips the DCN401 pstate-stall-threshold write because firmware handles it.
- Dependencies: reuses DCN35 readback/refclk/DCHVM helpers and DCN401 CRB/segment helpers; keeps DCN3-era DCC helpers (`hubbub3_dcc_support_swizzle`, `hubbub3_get_dcc_compression_cap`) rather than DCN401 Addr3-specific ones.
- Integration role: acts as a hybrid generation: DCN4-style segment/arbiter plumbing plus DCN3.x-style DCC path and DCN35-style watermark read/init.
- Risks/study notes: the hard-coded request limit is an obvious placeholder/tuning risk. Because `allow_self_refresh_control` semantics differ from `hubbub1_allow_self_refresh_control`, callers must use the vtable correctly. This file also shows “401 delta” comments, so studying diffs against DCN401 is the fastest way to understand intended hardware changes.
