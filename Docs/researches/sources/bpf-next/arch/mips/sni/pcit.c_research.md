# Research: sources/bpf-next/arch/mips/sni/pcit.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/pcit.c`
- Purpose/integration: PCI Tower / CPlus board support: resource reservation, PCI controller, interrupt controller, and basic platform devices.
- Key symbols/deps: serial and CMOS devices, `pcit_pcspeaker_pdev`, `sni_pcit_controller`, `pcit_irq_type`, `pcit_hwint0()/hwint1()`, `sni_pcit_irq_init()`, `sni_pcit_cplus_irq_init()`, `sni_pcit_init()`, and device-init registration based on `sni_brd_type`.
- Study notes: CPlus and non-CPlus variants differ mainly in serial layout and CP0 interrupt routing.
