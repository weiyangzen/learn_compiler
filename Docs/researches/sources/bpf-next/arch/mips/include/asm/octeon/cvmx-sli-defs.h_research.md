# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sli-defs.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sli-defs.h`
Purpose: selected SLI/PCIe-side register layouts and one model-dependent address helper. Important symbols: `CVMX_SLI_PCIE_MSI_RCV_FUNC()` switches on Octeon family/pass; unions define control words like `cvmx_sli_ctl_portx`, `cvmx_sli_mem_access_ctl`, `cvmx_sli_s2m_portx_ctl`, and `cvmx_sli_mem_access_subidx`.

Dependencies/integration: uses `uapi/asm/bitfield.h`’s `__BITFIELD_FIELD` and model helpers such as `cvmx_get_octeon_family()` / `OCTEON_IS_MODEL()`. Risks/study notes: address selection differs for CN78XX pass1 versus later parts, and `subidx` has a CN68XX-specific base-address width change.
