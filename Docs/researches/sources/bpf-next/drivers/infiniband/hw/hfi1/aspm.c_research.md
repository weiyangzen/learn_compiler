# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/aspm.c

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/aspm.c`
Purpose: PCIe ASPM L1 control for HFI1, including a dynamic mode that disables ASPM under frequent interrupt activity and re-enables it after quiescence.

Important symbols/configuration:
- Module parameter `aspm_mode` with modes `DISABLED`, `ENABLED`, `DYNAMIC`.
- Hardware capability checks and programming: `aspm_hw_l1_supported()`, `aspm_hw_set_l1_ent_latency()`, `aspm_hw_enable_l1()`, `aspm_hw_disable_l1()`.
- Refcount-like global disable tracking on `dd`: `aspm_disable_inc()` / `aspm_enable_dec()` operate under `dd->aspm_lock` and `dd->aspm_disabled_cnt`.
- Per-context dynamic logic: `__aspm_ctx_disable()` watches interrupt timing, disables ASPM on “close” interrupt pairs, and arms `aspm_ctx_timer_function()` to re-enable later.
- Global mode transitions: `aspm_disable_all()`, `aspm_enable_all()`, `aspm_init()`, `aspm_exit()`.

Dependencies:
- PCIe config space access and capability helpers.
- Driver-local device/context objects from `hfi.h`, including context lookup via `hfi1_rcd_get_by_index()`.

Integration role:
- Sits at the power/performance boundary: it adjusts link power management based on runtime interrupt behavior for verbs contexts, while letting PSM activity suppress that dynamic behavior.

Risks:
- Dynamic behavior is timing-sensitive and lock-sensitive; mismatches between per-context flags and the shared disable count would leave ASPM stuck on or off.
- The code assumes access to the upstream PCIe component for full L1 support; systems without it silently lose capability.
- `aspm_disable_all()` resets `aspm_disabled_cnt` after force-disabling ASPM, so correctness depends on no outstanding dynamic references remaining.

Study notes:
- The core policy is simple: frequent interrupts imply latency-sensitive traffic, so disable L1 temporarily.
- Distinguish hardware support/provisioning from runtime policy: support is checked once, but enable/disable decisions happen both globally and per-context.
