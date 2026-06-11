# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/vfio_pci_driver.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/vfio_pci_driver.c`
Purpose: generic dispatcher for hardware-specific VFIO driver backends. Important symbols: x86-only `driver_ops[]` containing `dsa_ops` and `ioat_ops`, `vfio_pci_driver_probe()`, invariants enforced by `vfio_check_driver_op()`, and wrappers that guard init/remove/memcpy/send_msi state transitions. Integration role: gives common tests one uniform API while enforcing backend lifecycle and memcpy-in-progress rules. Risks/study notes: `probe()` chooses the last backend that returns success rather than breaking on first match, which is fine with disjoint PCI IDs but worth noticing.
