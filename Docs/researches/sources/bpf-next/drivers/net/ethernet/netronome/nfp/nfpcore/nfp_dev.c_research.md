# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_dev.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_dev.c`
- Purpose: static device-info table for supported NFP PF/VF variants.
- Important symbols/configuration: `nfp_dev_info[]` entries define DMA mask, queue-controller geometry, chip name string, PCIe explicit-BAR CSR offsets, explicit data offsets, and QC area size for NFP3800 and NFP6000 families.
- Dependencies/integration: consumed by PCIe setup and likely other NIC initialization code to parameterize chip-family differences.
- Risks/study notes: these constants are hardware ABI; wrong offsets would redirect BAR programming or explicit access to the wrong region.
