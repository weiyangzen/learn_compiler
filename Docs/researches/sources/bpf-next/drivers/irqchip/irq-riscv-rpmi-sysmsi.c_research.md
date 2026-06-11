# Research: sources/bpf-next/drivers/irqchip/irq-riscv-rpmi-sysmsi.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-rpmi-sysmsi.c`
- Purpose: RPMI-backed system-MSI controller for RISC-V, exposing firmware-managed system MSIs as a Linux MSI irqdomain.
- Important symbols: mailbox request/response structs for `GET_ATTRIBUTES`, `SET_MSI_STATE`, and `SET_MSI_TARGET`; `rpmi_sysmsi_irq_mask/unmask()` toggle firmware enable state around parent masking; `rpmi_sysmsi_write_msg()` forwards Linux MSI target updates to firmware; `rpmi_sysmsi_probe()` derives IRQ count and optional ACPI GSI base.
- Dependencies/config: RPMI mailbox transport, MSI domain template helpers, OF or ACPI platform device enumeration, optional IMSIC MSI domain discovery for ACPI.
- Integration role: acts as a firmware-mediated bridge from Linux MSI consumers to a system-MSI service rather than directly programming interrupt-controller registers.
- Risks: transport failures during mask/unmask/write only warn, so software/hardware state can diverge; zero MSI messages are ignored rather than actively unrouted; ACPI path may update GSI ranges dynamically if firmware count differs.
- Study notes: this file is a good example of irqdomain creation where the real hardware programming boundary is mailbox RPC, not MMIO.
