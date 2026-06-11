# Research: sources/bpf-next/tools/testing/selftests/pci_endpoint/pci_endpoint_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pci_endpoint/pci_endpoint_test.c`
Purpose: kselftest-harness coverage for the PCI endpoint test device node, validating BAR behavior, IRQ types, data transfer, and doorbells through ioctl ABI `pcitest.h`. Important symbols: `pci_ep_ioctl` macro normalizing `ioctl` failures to `-errno`, fixtures `pci_ep_bar`, `pci_ep_basic`, `pci_ep_data_transfer`, `pcie_ep_doorbell`, and test size set `test_size[]`. Dependencies/integration: hardcodes `/dev/pci-endpoint-test.0`, uses `PCITEST_*` ioctls and IRQ type enums from kernel UAPI, and relies on harness skip/pass assertions to map device capability gaps to skips instead of failures. Risks/study notes: tests are device- and platform-dependent; looping through all MSI/MSI-X vectors can be slow, and capability-related errno distinctions (`-ENODATA`, `-ENOBUFS`, `-EOPNOTSUPP`, `-ENOSPC`) are part of the expected contract.
