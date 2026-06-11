# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.h

Source group: `group-001441-e2c6525b7ab9`
Grouped report: `Docs/researches/groups/group-001441-e2c6525b7ab9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.h`
- Purpose: public interface for the DCN2.1 resource backend.
- Important symbols/config: `TO_DCN21_RES_POOL()` cast helper and extern declarations for mutable DML model globals `dcn2_1_ip` and `dcn2_1_soc`.
- API surface: exposes `dcn21_create_resource_pool()` and the specialized `dcn21_fast_validate_bw()` entry point with the extra `allow_self_refresh_only` switch.
- Integration role: this is the point where callers can opt into the DCN2.1-specific validation behavior instead of generic DCN20 validation.
- Dependencies: only `core_types.h`; DML types appear through function signatures.
- Risks/study notes: exposing `dcn2_1_ip`/`dcn2_1_soc` as extern mutable objects means runtime code can patch global bandwidth state, so changes are process-global rather than pool-local.
