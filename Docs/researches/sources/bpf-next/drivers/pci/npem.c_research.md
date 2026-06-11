# Research: sources/bpf-next/drivers/pci/npem.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/npem.c`
- Purpose: Native PCIe Enclosure Management / ACPI `_DSM` LED driver for enclosure indications. It discovers supported indications, chooses backend (`_DSM` preferred over direct NPEM config-space access), registers one LED class device per supported indication, and serializes get/set operations.
- Important symbols/config: `struct npem_ops` abstracts backend behavior; `npem_indications` vs `dsm_indications` differ because `_DSM` supports a smaller bit set; active indication cache is lazily initialized to accommodate delayed IPMI OpRegion availability on some platforms.
- Dependencies/integration/risk: depends on ACPI `_DSM`, PCIe NPEM capability registers, LED classdev, mutex/polling helpers. Risks include backend-specific semantic differences, command-completion polling assumptions, and deliberate masking of unsupported bits while still trying to clear stale externally-set indications.
