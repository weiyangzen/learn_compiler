# Research: sources/bpf-next/arch/mips/cavium-octeon/smp.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/smp.c`
- Purpose: Octeon SMP implementation, including CPU enumeration, secondary boot, mailbox/IPI handling, CIU3 mailbox-based IPIs for newer parts, and optional CPU hotplug support.
- Important symbols: `octeon_send_ipi_single`, `octeon_send_ipi_mask`, `mailbox_interrupt`, `octeon_boot_secondary`, `octeon_init_secondary`, `octeon_prepare_cpus`, `octeon_setup_smp`; hotplug helpers like `play_dead`, `octeon_update_boot_vector`.
- Dependencies/config: uses `cvmx_sysinfo` coremask data, CIU/CIU3 mailbox CSRs, `octeon_irq_setup_secondary`, and bootloader ABI from `octeon_boot.h`; hotplug paths depend on `CONFIG_HOTPLUG_CPU`.
- Integration role: registers `plat_smp_ops` chosen by `OCTEON_FEATURE_CIU3`, wiring generic Linux SMP services onto Octeon mailbox hardware and bootloader core-start protocol.
- Risks: secondary boot uses shared volatile globals for SP/GP/target core and waits with a fixed timeout; hotplug depends on bootloader support and fixed boot-vector memory; mailbox action bits must stay aligned with Linux SMP bit assignments.
- Study notes: older chips use a single mailbox IRQ with bit-decoded actions, while CIU3 systems allocate separate mailbox interrupts per function.
