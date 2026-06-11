# Research: sources/bpf-next/drivers/pci/controller/pci-thunder-ecam.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-thunder-ecam.c`
Cavium Thunder ECAM quirk layer over generic ECAM, primarily emulating/fixing config space for Thunder pass-1/pass-2 devices and bridges. It overrides reads/writes to synthesize Enhanced Allocation capability content and protect fixed BARs.

Important symbols/configuration: `thunder_ecam_config_read()` is the main dispatcher, choosing generic reads vs emulation based on header type, revision, capability layout, and device IDs. `handle_ea_bar()` synthesizes EA entries from real BAR state. `thunder_ecam_p2_config_read()` fixes missing node bits in high EA base fields. Writes are filtered by `thunder_ecam_config_write()` to ignore BAR and SR-IOV BAR writes.

Dependencies/integration: plugs into generic `pci_ecam_map_bus` via `pci_thunder_ecam_ops` and optionally `pci_host_common_probe` for OF hosts. It also compiles under ACPI quirk contexts.

Risks: logic is heavily device-ID and pass-specific; wrong assumptions would produce fabricated capability chains or BAR semantics. BAR probing temporarily writes `0xffffffff` to live BARs during emulation. This layer deliberately diverges from hardware-visible config space, so debugging requires remembering which fields are synthetic.

Study notes: the key idea is “ECAM plus fixups”, not a standalone host driver. Focus on the EA capability synthesis and why BARs are forced to zero: hardware uses fixed addresses that Linux must not resize or relocate.
