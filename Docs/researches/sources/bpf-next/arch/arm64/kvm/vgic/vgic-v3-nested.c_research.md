# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-v3-nested.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v3-nested.c`

- Purpose: nested virtualization support for GICv3 when an L1 guest exposes a virtual EL2 to L2. It shadows L1’s virtual GIC state, maps it onto host LRs, and forwards maintenance-interrupt state.
- Important symbols/config:
  - `struct shadow_if` stores per-CPU shadow `vgic_v3_cpu_if` state plus `lr_map` to map guest LR indices to packed host LR slots.
  - `vgic_state_is_nested()` gates the whole path based on nested context and `HCR_EL2.{IMO,FMO}`.
  - Shadow-state flows: `vgic_v3_create_shadow_state()`, `vgic_v3_load_nested()`, `vgic_v3_sync_nested()`, `vgic_v3_put_nested()`.
  - Maintenance interrupt synthesis uses `struct mi_state`, `vgic_compute_mi_state()`, `vgic_v3_get_{eisr,elrsr,misr}()`, and `vgic_v3_nested_update_mi()`.
- Dependencies/integration:
  - Integrates with normal v3 load/put in `vgic-v3.c`; nested path replaces the standard one.
  - Uses sysreg helpers (`__vcpu_sys_reg`, `write_sysreg_s`, `__gic_v3_get_lr`) and ordinary v3 deactivation for emulated HW-LR teardown.
- Risks:
  - This code relies on a shadow-copy model because L1’s EL2-visible registers may live in VNCR memory; stale or delayed visibility is explicitly acknowledged.
  - LR remapping for HW interrupts is subtle: guest pINTID is translated to host HW IRQ, then reverse-synced on exit.
  - Per-CPU shadow state implies CPU-local correctness assumptions.
- Study notes:
  - This file is specialized and easiest to understand after the non-nested v3 LR path in `vgic-v3.c`.
  - Focus first on the three phases: load shadow, run L2, sync back + inject MI to L1.
