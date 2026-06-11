# Research: sources/bpf-next/drivers/scsi/pcmcia/Makefile

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/Makefile`
- **Purpose:** Build rules for PCMCIA SCSI drivers.
- **Important symbols/config:** `ccflags-y := -I $(srctree)/drivers/scsi` pulls parent-driver headers into scope; object selections are keyed off the Kconfig symbols above.
- **Dependencies/integration:** `aha152x_cs` is a multi-object module (`aha152x_stub.o` + `aha152x_core.o`), `qlogic_cs` is also split, while `fdomain_cs`, `nsp_cs`, and `sym53c500_cs` are single compilation units.
- **Risks:** The extra include path shows that some PCMCIA stubs directly reuse generic SCSI core source from the parent directory; changes there can affect module builds indirectly.
- **Study notes:** This file is the quickest way to see which wrappers are thin front-ends versus standalone driver implementations.
