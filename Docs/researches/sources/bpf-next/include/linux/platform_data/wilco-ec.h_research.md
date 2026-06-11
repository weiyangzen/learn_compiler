# Research: sources/bpf-next/include/linux/platform_data/wilco-ec.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/wilco-ec.h`
Purpose: substantial shared API for ChromeOS Wilco EC mailbox/property/sysfs/LED support. Key symbols: EC mailbox sizes/flags, `struct wilco_ec_device`, packed request/response structs, message/property enums and structs, and many helper prototypes. Depends on mutexes/resources/platform devices. Integration role is the common contract between the Wilco EC core and its subdrivers, including a mailbox message ABI. Risks/study: packed layouts and buffer-size constants are protocol-critical; the header also defines child platform devices owned by the core.
