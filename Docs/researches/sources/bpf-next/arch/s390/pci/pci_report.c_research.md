# Research: sources/bpf-next/arch/s390/pci/pci_report.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_report.c`
Builds and sends human-readable PCI status reports to firmware via SCLP Write Event Data. Key symbols are `zpci_report_status()`, local debug dump formatting (`debug_log_view`), and the packed report payload/header structs; dependencies include `sclp_pci_report()`, the debug buffer infrastructure, and PCI device/driver state. Integration role is operator/platform reporting for events like recovery; risks are bounded report-buffer construction, optional absence of `pdev`, and differing behavior on protected virtualization hosts (`-ENODATA`). Study note: it appends a textual dump of `pci_debug_msg_id` into the firmware report.
