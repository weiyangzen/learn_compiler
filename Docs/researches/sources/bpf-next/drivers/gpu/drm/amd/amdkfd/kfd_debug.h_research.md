# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debug.h

Source group: `group-001369-e7a37aec2839`
Grouped report: `Docs/researches/groups/group-001369-e7a37aec2839_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debug.h`
Purpose: declares the debug-event/debug-trap interface used by the rest of KFD and encodes several ASIC/firmware feature predicates inline.

Important symbols/configuration:
- Public debug entry points: trap enable/disable/activate/deactivate, event raise/query, interrupt ingestion, wave launch controls, watchpoint control, exception query, device snapshot, runtime exception forwarding.
- Inline capability helpers:
  - `kfd_dbg_is_per_vmid_supported`
  - `kfd_dbg_is_rlc_restore_supported`
  - `kfd_dbg_has_cwsr_workaround`
  - `kfd_dbg_has_gws_support`
  - `kfd_dbg_has_ttmps_always_setup`

Dependencies:
- Pulls in `kfd_priv.h` and depends on `KFD_GC_VERSION`, `IP_VERSION`, firmware version fields, MES version bits, and `struct kfd_node`/`kfd_process_device`.

Integration role:
- Centralizes hardware/firmware gating logic so callers in `kfd_chardev.c`, `kfd_debug.c`, and likely other KFD subsystems use consistent feature decisions.
- The inline predicates directly shape ABI behavior, especially around debug availability and workaround requirements.

Risks:
- These feature predicates are effectively policy tables keyed by IP version and firmware revisions; missing updates for new ASICs will silently misclassify support.
- Because they are inline, any semantic change propagates broadly and can alter debug behavior without touching call sites.

Study notes:
- Read this header before `kfd_debug.c`; it explains why many runtime branches exist.
- `kfd_dbg_has_gws_support` and `kfd_dbg_has_ttmps_always_setup` are especially important for understanding queue/GWS/debug interactions.
