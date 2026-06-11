# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000_pcie.h

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000_pcie.h`
- Purpose: public declaration for the PCIe-backed CPP constructor.
- Important symbols/configuration: `nfp_cpp_from_nfp6000_pcie(struct pci_dev *pdev, const struct nfp_dev_info *dev_info)`.
- Dependencies/integration: includes `nfp_cpp.h`; callers must also provide `struct pci_dev` and `struct nfp_dev_info`.
- Risks/study notes: minimal ABI surface; all semantics live in `nfp6000_pcie.c`.
