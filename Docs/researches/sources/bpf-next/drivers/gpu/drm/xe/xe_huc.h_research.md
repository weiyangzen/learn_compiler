# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_huc.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_huc.h`
- Purpose: exported HuC API and auth-type enum.
- Important symbols/configuration: `enum xe_huc_auth_types` with GuC vs GSC auth; init/upload/auth/sanitize/print functions.
- Dependencies/integration: used by GT/uC bring-up and debug paths.
- Study notes: small header; implementation complexity is in `xe_huc.c`.
