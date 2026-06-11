# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/dsa/dsa.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/dsa/dsa.c`
Purpose: VFIO selftests driver backend for Intel DSA devices, exposing a uniform memcpy/MSI interface through `vfio_pci_driver_ops`. Important symbols: `struct dsa_state` holds descriptors, completions, cached capabilities, and MSI buffers; `dsa_probe()` matches Intel DSA PCI IDs and rejects devices requiring interrupt-handle requests; `dsa_init()` resets/configures the device, work queue, group, enables MSI-X, and populates `max_memcpy_*`; `dsa_memcpy_*` build single or batched memmove descriptors and wait on completion records. Integration role: hardware-specific implementation behind generic VFIO driver tests. Risks/study notes: register programming is low-level and assumes a privileged work queue/group-0 configuration; errors are surfaced through `SWERR` decoding and hard `VFIO_FAIL`.
