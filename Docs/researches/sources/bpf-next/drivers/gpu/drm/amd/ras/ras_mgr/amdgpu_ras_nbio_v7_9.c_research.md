# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`
Purpose: NBIO backend registering RAS-related interrupts for NBIO v7.9 hardware.

Important symbols/configuration:
- Dummy irq set/process functions exist for `ras_controller_irq` and `ras_err_event_athub_irq`; comments explain hardware BIF-ring bugs mean the handlers should never fire.
- `nbio_v7_9_init_ras_controller_interrupt()` and `nbio_v7_9_init_ras_err_event_athub_interrupt()` register source IDs with `amdgpu_irq_add_id`.
- `amdgpu_ras_nbio_sys_func_v7_9` exports the backend.

Dependencies:
- Uses NBIO offset/mask/source-id headers and AMDGPU IRQ registration APIs.

Integration role:
- Provides rascore with interrupt-registration hooks for this NBIO IP.

Risks:
- The code knowingly registers interrupts whose process callbacks are effectively placeholders due to hardware bugs.
- No explicit unregister path is visible here.

Study notes:
- “set irq state” in rascore terms is actually “init and register source” here.
