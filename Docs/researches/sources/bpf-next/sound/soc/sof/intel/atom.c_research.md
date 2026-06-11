# Research: sources/bpf-next/sound/soc/sof/intel/atom.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/atom.c`
- Purpose: reusable Atom-era DSP transport/control implementation shared by Baytrail/Cherrytrail/Merrifield-style drivers.
- Important symbols: exported IRQ path (`atom_irq_handler`, `atom_irq_thread`), IPC send/data-window helpers, reset/run helpers, debug dump path `atom_dump`, machine selection `atom_machine_select`, DAI table `atom_dai`, and machine-parameter helper `atom_set_mach_params`.
- Dependencies: uses mailbox IO and DSP register helpers from the core SOF layer, Atom register/macros from `shim.h` and `atom.h`, ACPI machine matching, and Intel BYT-CR quirk detection from `soc-intel-quirks.h`.
- Integration role: encapsulates the low-level Atom doorbell protocol and common machine-driver wiring so platform wrappers like `byt.c` only provide descriptors/debug maps/probe policy.
- Risks/study notes: reply and notification handling depends on careful DONE/BUSY masking/unmasking; topology filename rewriting for BYT-CR assumes `.tplg` extension and only swaps SSP suffix; `atom_dai` exposes six SSP DAIs even though specific platforms may advertise fewer via `num_drv`.
