# Research: sources/bpf-next/drivers/scsi/fdomain_isa.c

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fdomain_isa.c`
- Purpose: ISA front-end and probe logic for Future Domain adapters. It supports BIOS-signature discovery, fixed-port probing, and explicit module-parameter configuration for up to four boards.
- Important symbols/configuration: module params `io[]`, `irq[]`, `scsi_id[]`; BIOS address table `addresses[]`, port list `ports[]`, IRQ decode table `irqs[]`, BIOS signature table `signatures[]`; probe hooks `fdomain_isa_match()` and `fdomain_isa_param_match()`.
- Dependencies/integration: acquires ISA I/O regions, optionally ioremaps BIOS ROM space to identify cards and derive base addresses, then delegates actual host creation to `fdomain_create()`. Registered through `struct isa_driver fdomain_isa_driver`.
- Probe notes: the default path first scans known BIOS addresses, then known I/O ports. If a BIOS signature is found without an embedded I/O base, `saved_sig` persists the discovered BIOS profile for later port probing so the adapter’s default SCSI ID can still be inferred.
- Risks/study notes: discovery depends on hard-coded ROM signatures and legacy jumper/register decoding. `saved_sig` is global probe state, so multi-board or unusual probe ordering deserves caution. Error handling is straightforward region-based cleanup, but this code assumes the core driver is the authoritative hardware validator.
