# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/mipi-i3c-hci-pci.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/mipi-i3c-hci-pci.c`
- Purpose: PCI glue layer that exposes one PCI function as one or more platform/MFD HCI instances, with Intel-specific private initialization and PM coordination.
- Important symbols/config: `struct mipi_i3c_hci_pci_info` describes instance layout; Intel private block offsets (`INTEL_PRIV_OFFSET`, reset/LTR regs); device tables for several Intel SoCs.
- Core logic: probe enables PCI, maps BAR0, allocates one IRQ vector, runs Intel init, then creates child MFD cells whose `platform_data` points each child at a subrange of the shared MMIO mapping. Runtime/system PM can suspend/resume operational child instances explicitly with `i3c_hci_rpm_suspend/resume`.
- Intel integration: `intel_i3c_init()` sets 64-bit DMA mask, resets the controller, exposes PM QoS latency tolerance via LTR registers, and publishes debugfs snapshots of active/idle LTR.
- Risks/study notes: child-instance operational state is inferred by reading `HC_CONTROL_BUS_ENABLE` from each child’s `base_regs`; PM rollback logic resumes/suspends only instances already processed; multi-instance bookkeeping assumes at most `INST_MAX == 2`.
