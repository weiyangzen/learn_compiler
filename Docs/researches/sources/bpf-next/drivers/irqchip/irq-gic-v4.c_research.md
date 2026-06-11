# Research: sources/bpf-next/drivers/irqchip/irq-gic-v4.c

Source group: `group-002058-7f1992ad4d19`
Grouped report: `Docs/researches/groups/group-002058-7f1992ad4d19_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v4.c`
Purpose: thin GICv4/v4.1 virtualization shim that exposes vPE/vLPI operations through generic Linux IRQ abstractions instead of directly exporting ITS internals to the hypervisor.

Important symbols/configuration:
- Global hooks: `gic_domain`, `vpe_domain_ops`, `sgi_domain_ops`.
- Capability checks: `gic_cpuif_has_vsgi()`, `has_v4_1()`, `has_v4_1_sgi()`.
- VM/vPE allocation: `its_alloc_vcpu_irqs()`, `its_alloc_vcpu_sgis()`, `its_free_vcpu_irqs()`.
- Runtime control plane: `its_make_vpe_resident()`, `its_make_vpe_non_resident()`, `its_commit_vpe()`, `its_invall_vpe()`, `its_map_vlpi()`, `its_unmap_vlpi()`, `its_prop_update_vlpi()`, `its_prop_update_vsgi()`.
- Initialization handoff: `its_init_v4()` stores domain ops supplied by the ITS driver.

Dependencies/integration:
- Depends on IRQ domains/chips created by `irq-gic-v3-its.c`; almost every operation becomes `irq_set_vcpu_affinity()` with a driver-private `its_cmd_info`.
- Uses `current`/`task_pid_nr()` only to generate unique fwnodes for per-vPE SGI domains.

Risks:
- This file is intentionally an API multiplexing layer; semantic overloading of `irq_set_vcpu_affinity()` is powerful but opaque.
- Error paths mostly collapse to `-ENOMEM`/warns, so debugging often requires understanding the downstream ITS implementation.
- v4.1 SGI allocation is conditional on both hardware capability and installed `sgi_domain_ops`; partial v4.1 support can exist without VSGI.

Study notes:
- The top comment is accurate: this file mostly defines the software contract between KVM-like callers and the ITS irqchip backend.
- Read it as an ABI adapter, not as the place where interrupts are actually programmed.
