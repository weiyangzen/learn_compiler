# Research: sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-test.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-test.c`
- Purpose: generic EPF test driver exposing a command register block so a host can trigger IRQ, read, write, copy, doorbell, and BAR subrange mapping tests against endpoint functionality.
- Important symbols/config: `struct pci_epf_test_reg` is the on-wire register ABI; command bits are `COMMAND_*`, result bits are `STATUS_*`, feature bits are `CAP_*`, and DMA selection uses `FLAG_USE_DMA`; configfs lets users override `bar0_size..bar5_size` before binding.
- Dependencies/integration: uses EPC memory mapping helpers (`pci_epc_mem_map()/unmap()`), BAR programming, MSI/MSI-X/INTx raise paths, DMAEngine for optional transfers, and the MSI doorbell helper library from `pci-ep-msi.c`; event callbacks (`epc_init`, `epc_deinit`, `link_up`, `link_down`) drive start/stop behavior.
- Risks/study notes: `pci_epf_test_cmd_handler()` treats `reg->command` as a single exact value even though commands are defined as bit flags, so multi-bit command combinations are unsupported; throughput logging measures only the last chunk’s timing while printing total bytes, which can skew reported rates for segmented mappings; doorbell enable temporarily repoints an inbound BAR and relies on a later `pci_epc_set_bar()` restore rather than `clear_bar()`.
