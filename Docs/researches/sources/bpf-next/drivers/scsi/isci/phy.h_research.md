# Research: sources/bpf-next/drivers/scsi/isci/phy.h

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/isci/phy.h`
- Purpose: PHY header defining `struct isci_phy`, PHY-specific protocol/property structs, timeout constants, the PHY state enum/table macro, and prototypes for PHY lifecycle/event/query functions.
- Important symbols/configuration: `SCIC_SDS_SIGNATURE_FIS_TIMEOUT` and `SCIC_SDS_SATA_LINK_TRAINING_TIMEOUT` configure SATA bring-up timing; `struct isci_phy` embeds the base state machine, owning port, protocol/linkrate, SATA timer, TL/LL register pointers, libsas `asd_sas_phy`, and received frame buffer; `enum sci_phy_states` formalizes the multi-stage SAS/SATA training path.
- Dependencies: includes libsas/SAS headers plus `isci.h` and local `sas.h`; most definitions are implemented in `phy.c` and used by controller/port/device code.
- Integration role: establishes the type and state contract for all PHY operations in the subsystem. `host.c` stores PHYs in `struct isci_host::phys`, `init.c` seeds libsas-visible fields through `isci_phy_init()`, and event handling relies on these definitions.
- Risks: `struct sci_phy_cap` and `struct sci_phy_proto` use packed bitfields, which are compiler/layout sensitive and tightly coupled to hardware register interpretation; the `PHY_STATES` macro trick is concise but makes the enum/string table relationship easy to break if edited carelessly.
- Study notes: start here before reading `phy.c`. The most useful anchors are `struct isci_phy`, `enum sci_phy_states`, and the comment blocks describing what each substate means.
