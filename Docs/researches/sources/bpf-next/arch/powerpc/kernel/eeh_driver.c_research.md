# Research: sources/bpf-next/arch/powerpc/kernel/eeh_driver.c

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/eeh_driver.c`
- Purpose: main EEH recovery state machine for powerpc PCI devices and PE trees, including driver callbacks, reset sequencing, device removal, hotplug re-add, and permanent failure handling.
- Important symbols: result lattice helpers `eeh_result_priority()`/`pci_ers_merge_result()`; driver ref helpers `eeh_pcid_get()`/`eeh_pcid_put()`; reporting callbacks `eeh_report_error/mmio_enabled/reset/resume/failure`; orchestration in `eeh_reset_device()`, `eeh_handle_normal_event()`, `eeh_handle_special_event()`, and `eeh_pe_reset_and_recover()`.
- Configuration/dependencies: wired to PCI error recovery (`struct pci_driver::err_handler`), PCI hotplug, SR-IOV (`CONFIG_PCI_IOV`), EEH platform ops (`eeh_ops`), PE traversal helpers, and PCI rescan/remove locking.
- Integration role: bridges platform-level PE isolation/reset/unfreeze with Linux PCI driver recovery protocol, including IRQ quiescing, config save/restore, VF teardown/recreation, and user-visible hotplug events.
- Risks: recovery mixes long-lived global locking with sleeps (`ssleep(5)`) and hotplug churn; `eeh_enable_irq()` contains an explicit workaround for unbalanced IRQ state; device identity may change during callback processing (`edev->pdev != pdev` warning); behavior branches heavily on driver EEH-awareness and passed-through/VF PE types.
- Study notes: “actionable” means device exists, is not permanently failed/removed, and PE is not “passed”; PHB errors are forced toward reset; repeated freezes are rate-limited via `freeze_count`/timestamp and eventually permanently disable the PE.
