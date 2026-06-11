# Research: sources/bpf-next/drivers/edac/igen6_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/igen6_edac.c`
- Purpose: Intel client-SoC In-Band ECC driver for Elkhart/Ice/Tiger/Alder/Raptor/Meteor/etc., with address decode logic for hashed interleave and asynchronous error-log draining.
- Key symbols: `struct res_config` abstracts per-generation availability checks, MMIO bases, ECC log address masks, and error-address translation callbacks; `struct igen6_imc` caches decoded geometry; `ecclog_*` functions implement lockless NMI/MCE capture with `gen_pool`, `llist`, `irq_work`, and a worker.
- Dependencies/integration: depends on PCI MCHBAR MMIO, EDAC core, NMI or MCE notifier registration, GHES owner arbitration, and optional debugfs injection in `CONFIG_EDAC_DEBUG`; registers one or more MCs and uses polling only on selected quirks.
- Risks/study notes: failure path `fail4` unconditionally calls `unregister_nmi_handler()` even when the active path used MCE decoding; address decode is multi-stage (`system` -> `memory slice` -> `IMC` -> `channel` -> `sub-channel`) and needs the hash registers to be read consistently; `ERRCMD`/`ERRSTS` bit definitions overlap, so typo-level mistakes can be hard to spot.
