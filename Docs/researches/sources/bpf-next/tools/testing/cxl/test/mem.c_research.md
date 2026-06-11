# Research: sources/bpf-next/tools/testing/cxl/test/mem.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/test/mem.c`
- Purpose: mock CXL mem/rcd device driver implementing mailbox commands, event logs, security state, poison injection, firmware upload, and sysfs controls.
- Important symbols: `struct cxl_mockmem_data`, command-effect table `mock_cel`, mailbox dispatcher `cxl_mock_mbox_send()`, event log helpers, security command handlers, poison list handlers, firmware helpers, `cxl_mock_mem_probe()`.
- Dependencies: large swath of CXL mailbox/state APIs, crypto SHA256, delayed work, platform-driver framework, feature discovery helpers, poison/event/fw/security subsystems.
- Integration role: emulates device behavior beneath real CXL core code so userspace and kernel paths can exercise mailbox-driven functionality.
- Risks: global poison list is shared across devices and limited by fixed maxima; many command handlers encode spec interpretations in comments where spec behavior is ambiguous; async probe deliberately widens race windows.
- Study notes: this file is the behavioral heart of CXL mem emulation. The mailbox dispatcher shows exactly which opcodes are supported and how mock state backs each one.
