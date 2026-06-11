# Research: sources/bpf-next/drivers/nvdimm/security.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/security.c`
- Purpose: NVDIMM passphrase/security orchestration around kernel keyrings and DIMM security ops.
- Important symbols/config: module param `key_revalidate`, helpers for key lookup/payload extraction, exported `nvdimm_security_unlock()`, overwrite polling via `nvdimm_security_overwrite_query()`, and `nvdimm_security_store()` command parser (`freeze`, `disable`, `update`, `erase`, `overwrite`, master variants).
- Dependencies/integration: depends on DIMM-specific `sec.ops`, encrypted keys, bus reconfiguration lock, delayed work for overwrite progress, and sysfs notification nodes.
- Risks/study notes: operations freeze on invalid/missing keys or bad security state; overwrite is asynchronous and pins the device until query completion. The zero-key fallback is used when no base key is supplied, which is intentional behavior to match disabled/default-password flows.
