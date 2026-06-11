# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmd_parser.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmd_parser.c`
- Purpose: validates submitted command streams against a whitelist/blacklist model, especially around sensitive register state writes and relocations.
- Important symbols/configuration: `etnaviv_validate_init()` seeds `etnaviv_states` bitmap from `etnaviv_sensitive_states`; `etnaviv_cmd_validate_one()` walks FE commands; `etnaviv_validate_load_state()` checks `LOAD_STATE` ranges against relocation coverage.
- Dependencies: FE opcode/field macros from `cmdstream.xml.h`, userspace relocation metadata `drm_etnaviv_gem_submit_reloc`, GPU device logging.
- Integration role: security boundary between userspace-submitted command streams and privileged hardware programming.
- Risks: unsupported opcodes are rejected, but accepted opcode lengths come from a small static table plus special cases, so new hardware commands require parser updates. Relocation handling is subtle: relocations are only expected for sensitive states.
- Study notes: the validation model is “allowed only if sensitive writes are backed by reloc records”; non-sensitive relocations just warn once.
