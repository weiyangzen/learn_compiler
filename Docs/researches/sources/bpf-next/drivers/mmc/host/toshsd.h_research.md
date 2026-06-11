# Research: sources/bpf-next/drivers/mmc/host/toshsd.h

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/toshsd.h`
- Purpose: hardware register/bit definition header for the Toshiba PCI SD host controller plus `struct toshsd_host`.
- Important symbols/config: PCI config offsets (`SD_PCICFG_*`), MMIO register map (`SD_CMD`, `SD_CARDSTATUS`, `SD_DATAPORT`, etc.), command encoding bits, interrupt/status/error bits, `HCLK=33MHz`, and `IRQ_DONT_CARE_BITS`.
- Dependencies/integration: included by `toshsd.c`; the host struct stores current request/command/data, `sg_mapping_iter`, MMIO base, PCI device, and spinlock state used by the driver’s PIO/IRQ flow.
- Risks/study notes: this file encodes controller behavior assumptions that directly drive the software state machine, notably fixed PCI clock derivation, active-low write-protect/card-detect interpretation, and command/response format constants reused verbatim in request setup.
