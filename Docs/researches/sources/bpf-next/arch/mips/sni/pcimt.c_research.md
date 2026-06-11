# Research: sources/bpf-next/arch/mips/sni/pcimt.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/pcimt.c`
- Purpose/integration: RM300/RM200-Cxx PCI MiniTower/Desktop support: board detection, second-level cache handling, PCI resources/controller, interrupt controller, and basic devices.
- Key symbols/deps: `sni_pcimt_sc_init()`, `sni_pcimt_detect()`, platform devices for serial8250 and `rtc_cmos`, resource reservations, `sni_controller` under `CONFIG_PCI`, `pcimt_irq_type`, `pcimt_hwint1()/hwint3()`, `sni_pcimt_irq_init()`, `sni_pcimt_init()`, and `snirm_pcimt_setup_devinit()`.
- Risks/study notes: comments document broken ASIC PCI interrupt acknowledge behavior, so ISA IRQs deliberately use `i8259_irq()` instead of hardware INT-ACK. `pcimt_hwint0()` is intentionally unimplemented and panics.
