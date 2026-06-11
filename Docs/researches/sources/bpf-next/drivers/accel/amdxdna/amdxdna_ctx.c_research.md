# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_ctx.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ctx.c`
- Purpose: generic XDNA context and command-submission layer shared under the per-device ops table.
- Key symbols/config: `amdxdna_fence`, `amdxdna_hwctx_walk()`, command BO parsers (`amdxdna_cmd_get_payload()`, `amdxdna_cmd_get_cu_idx()`), hwctx lifecycle ioctls, `amdxdna_cmd_submit()`, and `amdxdna_drm_submit_cmd_ioctl()`.
- Dependencies/integration: delegates actual hardware behavior to `dev_info->ops` for hwctx init/config/fini and command submission; uses GEM helpers for BO lookup/pinning and runtime PM wrappers around queued jobs.
- Risks/study notes: `amdxdna_cmd_get_payload()` trusts BO layout after header checks only; hwctx destruction waits on SRCU but not explicit scheduler drain here; BO pinning sets `abo->pinned = true` in submit path and relies on later cleanup/unpin correctness.
