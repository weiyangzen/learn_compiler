# Research: sources/bpf-next/sound/hda/controllers/intel.h

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/intel.h`
Purpose: private per-device state wrapper for the Intel PCI controller driver.

Important symbols/configuration:
- `struct hda_intel` embeds `struct azx` and adds deferred probe work, IRQ pending work, completion for probe synchronization, global card list linkage, vga_switcheroo flags, and `probe_retry`.

Dependencies:
- `hda_controller.h` for `struct azx`.

Integration role:
- Carries Intel-specific asynchronous/probe bookkeeping that generic `struct azx` does not include.

Risks:
- Multiple single-bit flags (`probe_continued`, `init_failed`, `freed`, etc.) encode lifecycle state; correctness depends on callers respecting transition order.

Study notes:
- Useful map for understanding `container_of(chip, struct hda_intel, chip)` sites in `intel.c`.
