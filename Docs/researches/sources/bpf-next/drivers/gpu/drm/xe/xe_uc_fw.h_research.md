# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_uc_fw.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_uc_fw.h`
- Purpose: public firmware helper API plus a large set of inline status/type/query utilities.
- Important symbols: `xe_uc_fw_init`, `xe_uc_fw_copy_rsa`, `xe_uc_fw_upload`, `xe_uc_fw_check_version_requirements`, `xe_uc_fw_print`, `xe_uc_fw_rsa_offset()`, status transition helper `xe_uc_fw_change_status()`, status/type stringifiers, state predicates (`is_supported`, `is_available`, `is_loadable`, `is_loaded`, `is_running`, `is_overridden`, `is_in_error_state`), and `xe_uc_fw_get_upload_size()`.
- Dependencies/integration: depends on ABI and type headers; this is the common utility layer used by GuC/HuC/GSC loaders and diagnostics.
- Risks/study notes: state checks are ordinal comparisons over `enum xe_uc_fw_status`, so enum ordering is part of the API contract. `__xe_uc_fw_status()` warns if queried before hardware/blob availability was established.
