# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-sg2042.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-sg2042.c`
- Purpose: Sophgo SG2042 host-mode Cadence wrapper with custom root/child config access rules.
- Important symbols: `sg2042_pcie_root_ops`, `sg2042_pcie_child_ops`, `sg2042_pcie_probe()`, suspend/resume PM ops, and the DT match entry `"sophgo,sg2042-pcie-host"`.
- Dependencies/integration: uses generic Cadence host setup but overrides `bridge->ops` and `bridge->child_ops` so root-bus accesses go through 32-bit-only helpers while downstream devices use normal byte/word/dword accessors.
- Risks/study notes: the split root-vs-child ops are the key hardware quirk. Probe also forces ASPM L0s/L1 quirks off through `rc->quirk_broken_aspm_l0s/l1`, so link capability exposure is intentionally reduced.
