# Research: sources/bpf-next/drivers/platform/x86/amilo-rfkill.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/amilo-rfkill.c`
- Purpose: rfkill support for a few old Fujitsu-Siemens Amilo boards via DMI matching and vendor-specific keyboard-controller or port I/O sequences.
- Important symbols: per-model rfkill ops `amilo_a1655_rfkill_ops` and `amilo_m7440_rfkill_ops`; DMI table `amilo_rfkill_id_table`; module init registering both a platform driver and a synthetic platform device.
- Dependencies: DMI matching, rfkill core, i8042 for A1655, direct port I/O (`outb`/`inb`) for M7440.
- Integration role: very small compatibility shim. Once the synthetic platform device probes, it allocates one WLAN rfkill instance wired to the right low-level control routine for the detected board.
- Risks: entirely model-string based; direct hardware commands have no abstraction or retry logic beyond a readback check on M7440; all state is global (`amilo_rfkill_pdev`, `amilo_rfkill_dev`), so the code assumes exactly one supported machine instance.
- Study notes: the driver does not attempt state discovery on load; it only implements `set_block`.
