# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/aspm.h

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/aspm.h`
Purpose: public interface for the HFI1 ASPM subsystem.

Important symbols/configuration:
- `enum aspm_mode` defines the three runtime policies.
- Exports lifecycle/control functions: `aspm_init()`, `aspm_exit()`, `aspm_disable_all()`, `aspm_enable_all()`, `aspm_hw_disable_l1()`.
- Inline fast path `aspm_ctx_disable()` skips work unless `rcd->aspm_intr_supported` is true.

Dependencies:
- Includes `hfi.h`; callers operate on `struct hfi1_devdata` and `struct hfi1_ctxtdata`.

Integration role:
- Gives the rest of the HFI1 driver a low-overhead hook for per-interrupt ASPM suppression and simple init/teardown entry points.

Risks:
- The inline wrapper hides the fact that context fields must already be initialized consistently by `aspm_init()`.
- The interface exposes both policy-level and hardware-level disable operations; callers must pick the right one to avoid bypassing refcounted dynamic logic.

Study notes:
- Pair this with `aspm.c` to see which functions are safe for generic call sites (`aspm_ctx_disable()`) versus subsystem initialization.
- The fast-path inline shows the subsystem was designed to minimize interrupt overhead.
