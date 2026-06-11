# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0.c`
Purpose: major PSP backend for v13/v14-compatible generations, adding broad bootloader component loading, memory training, USB-PD, SPI ROM update/dump, RAS capability queries, reload heuristics, and no-ring register programming.

Important symbols/configuration: `psp_v13_0_init_microcode()` switches among `sos` and `toc` boot flows by MP0 version; `psp_v13_0_wait_for_bootloader_steady_state()` adds VMBX-ready sequencing for newer sub-IPs; `psp_v13_0_bootloader_load_component()` is the common loader for KDB/SPL/sys/soc/intf/dbg/ras/spdm drivers. Additional hooks include `psp_v13_0_exec_spi_cmd()`, `psp_v13_0_update_spirom()`, `psp_v13_0_get_ras_capability()`, `psp_v13_0_is_aux_sos_load_required()`, and `psp_v13_0_is_reload_needed()`.

Dependencies/integration: integrates with `amdgpu_ras`, VRAM access helpers, SR-IOV checks, and firmware metadata stored in `psp_context`. It is the most feature-complete `psp_funcs` table in this subset.

Risks/study notes: behavior varies heavily by IP sub-version, often inline in conditionals rather than table-driven data, so new revisions are easy to miss. SPI and bootloader code assumes exact mailbox semantics; any register/protocol mismatch would fail late with only timeout/status breadcrumbs.
