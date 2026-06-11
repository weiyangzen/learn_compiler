# Research: sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/spmobj-attributes.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/spmobj-attributes.c`
- Purpose: Secure Platform Management (SPM) sysfs support for key provisioning, auth tokens, and status reporting.
- Important symbols/config: security-buffer helpers `hp_calculate_security_buffer()` / `hp_populate_security_buffer()`; WMI query types `HPWMI_SECUREPLATFORM_*`; sysfs files for `signing_key`, `endorsement_key`, `auth_token`, `status`, `key_mechanism`, `is_enabled`.
- Dependencies/integration: shares the generic WMI transport; `auth_token` is consumed by `hp_set_attribute()` when present; status queries populate `bioscfg_drv.spm_data`.
- Risks/study notes: status output is JSON-like text manually formatted into sysfs, not structured ABI; `auth_token_store()`/key stores keep user payloads verbatim and rely on later cleanup; `status_show()` prints raw modulus bytes as decimal strings, not base64 despite the comment.
