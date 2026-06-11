# Research: sources/bpf-next/arch/mips/pci/ops-lantiq.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-lantiq.c`
- Purpose: Lantiq PCI config-space accessors over a mapped EBU/config window.
- Key symbols/config: `ltq_pci_config_access()` validates only root-bus devices in a narrow devfn range, serializes through `ebu_lock`, byte-swaps accesses, and explicitly cleans a possible master-abort by writing back status through the SoC’s own config function.
- Dependencies/integration: depends on `ltq_pci_mapped_cfg`, `ebu_lock`, and low-level `ltq_r32/ltq_w32` helpers plus `"pci-lantiq.h"`.
- Risks/study notes: endian-swapping is built in; using the wrong access pattern elsewhere would misread config space. Access policy is restrictive: no secondary-bus support is visible here.
