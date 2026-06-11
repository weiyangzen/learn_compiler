# Research: sources/bpf-next/drivers/net/ethernet/amd/au1000_eth.h

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/au1000_eth.h`
Purpose/integration: Defines the Au1x00 MAC register structs, MMIO TX/RX descriptor register layouts, fixed buffer counts/sizes, buffer-descriptor pool objects, and `au1000_private`. `au1000_eth.c` uses it as the full software-visible hardware contract.
Risks/study notes: The design hard-codes small descriptor counts and `MAX_BUF_SIZE 2048`, so feature scope is intentionally limited to the on-chip MAC model shown here. Study this header together with the `.c` file to understand why “descriptors” are not memory-resident rings but MMIO register banks.
