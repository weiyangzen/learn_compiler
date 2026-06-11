# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pexp-defs.h

Source group: `group-000780-0acb72838e68`
Grouped report: `Docs/researches/groups/group-000780-0acb72838e68_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pexp-defs.h`
- Purpose: pure register-address catalog for the broader PCIe/NPEI/SLI complex, including DMA engines, MSI routing, packet input/output paths, debug state, and window control.
- Important symbols: large `CVMX_PEXP_NPEI_*` and `CVMX_PEXP_SLI_*` macro families cover queue state, packet engines, MSI receive/enable maps, DMA doorbells/counts, and memory-window programming.
- Dependencies/integration: depends on `CVMX_ADD_IO_SEG`; unlike the other headers, it provides addresses only, so typed bitfields must live elsewhere or be handled manually by callers.
- Risks/study notes: some formulas use masked offsets and non-obvious address arithmetic such as `... + ((offset) & 31) * 16 - 16*12`; NPEI and SLI expose parallel register families, so code must select the correct namespace rather than assuming one universal PCIe backend.
